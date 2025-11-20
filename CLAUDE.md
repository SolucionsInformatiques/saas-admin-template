# CLAUDE.md - SaaS Admin Template

This document provides AI assistants with comprehensive guidance for working with this codebase.

## Project Overview

**SaaS Admin Template** is a full-stack admin dashboard for managing customers and subscriptions, built to run on Cloudflare's infrastructure.

- **Tech Stack**: Astro 5.7.4, React 19, Shadcn UI, Cloudflare Workers, D1 Database
- **Architecture**: Server-Side Rendered (SSR) with REST API
- **Purpose**: Production-ready template for SaaS admin panels

## Quick Reference

```
src/
├── components/
│   ├── admin/          # Business logic components (tables, forms)
│   └── ui/             # Shadcn UI primitives (buttons, inputs, etc.)
├── lib/
│   ├── services/       # Business logic layer (customer.ts, subscription.ts)
│   ├── api.ts          # API client + authentication utilities
│   └── utils.ts        # Utility functions (cn, etc.)
├── pages/
│   ├── admin/          # Admin UI pages (/admin/customers, etc.)
│   ├── api/            # REST API endpoints (/api/customers, etc.)
│   └── index.astro     # Landing page
├── workflows/
│   └── customer_workflow.ts  # Cloudflare Workflow for background jobs
└── styles/
    └── globals.css     # Tailwind + theme variables
```

## Architecture

### Layered Design

```
UI Layer (.astro pages + React components)
    ↓
API Layer (API routes with token auth)
    ↓
Service Layer (Business logic in services/)
    ↓
Data Layer (D1 database via SQL queries)
```

### Key Patterns

1. **Service Layer Pattern**: Each entity has a service class (`CustomerService`, `SubscriptionService`, etc.)
2. **Repository-like SQL**: Queries defined as constants, processing functions for transformation
3. **Island Architecture**: Astro SSR with selective React hydration (`client:only="react"`)
4. **Validation**: Zod schemas for both API validation and form validation

## Development Setup

### First Time Setup

```bash
# 1. Install dependencies
npm install

# 2. Create local environment file
touch .dev.vars
echo "API_TOKEN=dev_token_123" > .dev.vars

# 3. Create D1 database
npx wrangler d1 create admin-db
# Copy the database_id from output and update wrangler.jsonc

# 4. Run database migrations
npm run db:migrate

# 5. Start dev server
npm run dev
```

### Development Commands

```bash
npm run dev              # Build + start dev server
npm run build            # Build for production
npm run check            # Validate build (dry-run deploy)
npm run db:migrate       # Apply migrations locally
npm run db:migrate:remote # Apply migrations to production
npm run deploy           # Deploy to Cloudflare Workers
```

## Database Schema

### Entity Relationships

```
customers (1) ←──→ (N) customer_subscriptions (N) ←──→ (1) subscriptions
                                                              ↓
                                                        (N) subscription_features (N)
                                                              ↓
                                                        (1) features
```

### Key Tables

- **customers**: `id`, `name`, `email`, `notes`, timestamps
- **subscriptions**: `id`, `name`, `description`, `price`, timestamps
- **customer_subscriptions**: Links customers to subscriptions with `status`, `subscription_starts`, `subscription_ends`
- **features**: Unique features that can be attached to subscriptions
- **subscription_features**: Junction table for subscriptions ↔ features

### Migration Files

Located in `/migrations/`:
- `0001_create_customers.sql`
- `0002_create_subscriptions.sql`
- `0003_create_user_subscriptions.sql`

## API Endpoints

### Authentication

All API endpoints require token authentication via headers:
- `Authorization: Bearer <token>`
- `Authorization: Token <token>`
- `x-api-token: <token>`

Token validation uses timing-safe comparison in `src/lib/api.ts:validateApiTokenResponse()`

### Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/customers` | List all customers with subscriptions |
| POST | `/api/customers` | Create customer |
| GET | `/api/customers/:id` | Get customer details |
| POST | `/api/customers/:id/workflow` | Trigger customer workflow |
| GET | `/api/subscriptions` | List subscriptions with features |
| POST | `/api/subscriptions` | Create subscription |
| GET | `/api/subscriptions/:id` | Get subscription details |
| GET | `/api/customer_subscriptions` | List customer-subscription links |
| POST | `/api/customer_subscriptions` | Link customer to subscription |

### API Implementation Pattern

All API routes follow this structure:

```typescript
export async function GET({ request, locals }: APIContext) {
  // 1. Extract environment
  const { API_TOKEN, DB } = locals.runtime.env;

  // 2. Validate auth
  const invalidTokenResponse = await validateApiTokenResponse(request, API_TOKEN);
  if (invalidTokenResponse) return invalidTokenResponse;

  // 3. Initialize service
  const service = new ServiceClass(DB);

  // 4. Execute logic
  const result = await service.method();

  // 5. Return JSON
  return Response.json({ data: result }, { status: 200 });
}
```

## UI Components

### Component Organization

- **`components/ui/`**: Shadcn UI primitives (Radix UI + Tailwind)
  - These are generated via `npx shadcn-ui@latest add <component>`
  - Don't modify directly; regenerate if needed

- **`components/admin/`**: Business logic components
  - Tables: `customers-table.tsx`, `subscriptions-table.tsx`
  - Forms: `create-customer.tsx`, `create-subscription.tsx`
  - Use `client:only="react"` directive in Astro pages

### Form Validation Pattern

```typescript
// 1. Define Zod schema
const formSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Invalid email address"),
});

// 2. Use with React Hook Form
const form = useForm({
  resolver: zodResolver(formSchema),
  defaultValues: { ... }
});

// 3. Handle submission
async function onSubmit(values) {
  // API call
  window.location.reload(); // Reload to show changes
}
```

### Styling

- **Tailwind CSS**: Utility-first styling
- **Theme**: Dark mode via `.dark` class
- **CSS Variables**: HSL-based color system in `globals.css`
- **Utility**: `cn()` function from `lib/utils.ts` for conditional classes

## Cloudflare Workflows

### Purpose

Background job processing for long-running tasks (emails, data processing, etc.)

### Current Implementation

File: `src/workflows/customer_workflow.ts`

```typescript
class CustomerWorkflow extends WorkflowEntrypoint<Env, Params> {
  async run(event: WorkflowEvent<Params>, step: WorkflowStep) {
    // Step-based execution with state persistence
  }
}
```

### Workflow Wrapper (CRITICAL)

**Problem**: Astro can't export non-Astro code from its bundle.

**Solution**: `src/workflows/wrapper.js` re-exports both Astro app and workflow classes.

**Build Process**:
1. Astro builds to `dist/_worker.js/index.js`
2. `wrangler:wrapper` script copies wrapper to `dist/index.js`
3. Wrapper imports and re-exports both Astro and workflows

**⚠️ Important**: Always run `npm run wrangler:wrapper` after `npm run build` (already in package.json scripts)

### Triggering Workflows

- **API**: `POST /api/customers/:id/workflow`
- **UI**: "Run Customer Workflow" button
- **Returns**: HTTP 202 Accepted immediately
- **Execution**: Asynchronous, with step-based state persistence

## Code Conventions

### File Naming

- `.astro` - Pages and layouts (SSR)
- `.tsx` - React components
- `.ts` - TypeScript modules
- **Files**: kebab-case (`create-customer.tsx`)
- **Components**: PascalCase (`CreateCustomerButton`)

### Import Patterns

```typescript
// 1. External dependencies
import { useState } from "react";
import { zodResolver } from "@hookform/resolvers/zod";

// 2. Internal components (use @ alias)
import { Button } from "@/components/ui/button";

// 3. Services/utilities
import { CustomerService } from "@/lib/services/customer";

// 4. Types
import type { APIContext } from "astro";
```

### TypeScript

- **Strict mode enabled**
- **Path alias**: `@/*` → `./src/*`
- **Explicit types**: Use explicit return types on functions
- **No any**: Avoid `any`; use `unknown` or proper types

### Code Style

- **Indentation**: 2 spaces (enforced by `.editorconfig`)
- **Quotes**: Double quotes preferred
- **Semicolons**: Required
- **Arrow functions**: Preferred for callbacks and short functions

## Common Tasks

### Adding a New Entity

1. **Create migration** in `/migrations/`:
   ```sql
   -- XXXX_create_entity_name.sql
   CREATE TABLE entity_name (
     id INTEGER PRIMARY KEY AUTOINCREMENT,
     -- fields
     created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
     updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
   );
   ```

2. **Create service** in `/src/lib/services/entity_name.ts`:
   ```typescript
   export class EntityService {
     constructor(private db: D1Database) {}

     async getAll() {
       // Implementation
     }
   }
   ```

3. **Create API routes** in `/src/pages/api/entity_name.ts`:
   ```typescript
   export async function GET({ request, locals }: APIContext) {
     // Follow the standard API pattern
   }
   ```

4. **Create UI table** in `/src/components/admin/entity-table.tsx`

5. **Create form** in `/src/components/admin/create-entity.tsx`

6. **Create pages** in `/src/pages/admin/entity.astro`

### Adding a UI Component

```bash
# Use Shadcn CLI to add primitives
npx shadcn-ui@latest add <component-name>

# This adds to components/ui/ and updates dependencies
```

### Modifying Database Schema

1. Create new migration file with next sequential number
2. Test locally: `npm run db:migrate`
3. Deploy: `npm run db:migrate:remote`

**⚠️ Migrations are irreversible in D1** - test thoroughly locally first!

### Adding Form Validation

1. Define Zod schema in component
2. Connect to React Hook Form with `zodResolver`
3. Use `<Form>` components from `components/ui/form.tsx`
4. Handle errors with `form.formState.errors`

## Important Files Reference

| File | Purpose | When to Modify |
|------|---------|----------------|
| `astro.config.mjs` | Astro configuration | Adding integrations, adapters |
| `wrangler.jsonc` | Cloudflare config | Adding bindings, workflows, KV |
| `tailwind.config.mjs` | Tailwind settings | Custom colors, themes |
| `components.json` | Shadcn config | Rarely (only for setup) |
| `src/env.d.ts` | Type definitions | Adding global types |
| `worker-configuration.d.ts` | Cloudflare types | Auto-generated (don't edit) |
| `.dev.vars` | Local secrets | Adding dev environment vars |

## Environment Variables

### Local Development (`.dev.vars`)

```bash
API_TOKEN=your_dev_token_here
```

### Production (Wrangler Secrets)

```bash
npx wrangler secret put API_TOKEN
# Enter token when prompted
```

### Accessing in Code

```typescript
// In API routes
const { API_TOKEN, DB, CUSTOMER_WORKFLOW } = locals.runtime.env;

// In workflows
const { DB } = this.env;
```

## Testing

### Current State

❌ No testing framework currently implemented

### Recommended Setup (If Adding Tests)

```bash
npm install -D vitest @cloudflare/vitest-pool-workers
```

**Test Structure**:
- Unit tests for services: `src/lib/services/*.test.ts`
- API tests: `src/pages/api/*.test.ts`
- Component tests: `src/components/**/*.test.tsx`

**Run with**: `vitest` (with Cloudflare Workers pool for D1 access)

## Deployment

### Pre-deployment Checklist

- [ ] All migrations created and tested locally
- [ ] Environment variables documented
- [ ] Build succeeds: `npm run check`
- [ ] No hardcoded secrets in code

### Deploy Process

```bash
# 1. Build and deploy
npm run deploy

# 2. Run remote migrations (if not using predeploy hook)
npm run db:migrate:remote

# 3. Set production secrets
npx wrangler secret put API_TOKEN
```

### Post-deployment

- Test API endpoints with production token
- Verify database migrations applied
- Check workflows are registered: `npx wrangler workflows list`

## Common Gotchas

### 1. Workflow Export Issues

**Problem**: "CustomerWorkflow is not exported"

**Solution**: Ensure `npm run wrangler:wrapper` runs after build. Check `package.json` scripts include wrapper step.

### 2. Database Binding Not Found

**Problem**: `DB is undefined`

**Solution**:
- Check `wrangler.jsonc` has D1 binding
- Run `npm run cf-typegen` to regenerate types
- Restart dev server

### 3. React 19 Edge Runtime Errors

**Problem**: Server component errors with React 19

**Solution**: Astro config includes alias:
```javascript
resolve: {
  alias: {
    "react-dom/server": "react-dom/server.edge"
  }
}
```

### 4. Form Not Submitting

**Problem**: Form validation fails silently

**Solution**:
- Check Zod schema matches form fields
- Log `form.formState.errors` to debug
- Ensure `onSubmit` is bound to form

### 5. Table Data Not Updating

**Problem**: After create/update, table shows stale data

**Solution**: Forms use `window.location.reload()` after success. Ensure this runs or implement proper state management.

### 6. Dark Mode Not Persisting

**Problem**: Theme resets on page load

**Solution**: Theme is stored in localStorage. Check `Header.tsx` theme observer pattern.

## Security Considerations

### API Authentication

- ✅ Timing-safe token comparison
- ✅ Multiple header formats supported
- ⚠️ No rate limiting (consider adding)
- ⚠️ No token rotation (manual process)

### SQL Injection Prevention

- ✅ Using D1 prepared statements (safe by default)
- Example: `db.prepare("SELECT * FROM users WHERE id = ?").bind(id)`

### Input Validation

- ✅ Zod schemas on API endpoints
- ✅ Zod schemas on forms
- ✅ Type safety throughout

### Areas for Enhancement

- [ ] Rate limiting on API endpoints
- [ ] Audit logging for sensitive operations
- [ ] Role-based access control (currently single admin)
- [ ] API token expiration/rotation
- [ ] CSRF protection (if adding cookie-based auth)

## Performance Considerations

### Database Queries

- Services use LEFT JOINs to fetch related data in single query
- Indexes exist on foreign keys (`customer_subscriptions`)
- Consider pagination for large datasets (not implemented)

### React Hydration

- Use `client:only="react"` for interactive components
- Static content rendered server-side
- Minimal JavaScript shipped to client

### Build Optimization

- Astro handles code splitting automatically
- Tailwind purges unused CSS
- Cloudflare Workers are edge-deployed (fast globally)

## Troubleshooting

### Development Server Won't Start

1. Check Node.js version (16.x or higher)
2. Delete `node_modules` and `package-lock.json`, reinstall
3. Check `.dev.vars` exists with API_TOKEN
4. Verify D1 database created: `npx wrangler d1 list`

### Build Fails

1. Run `npm run build` to see specific errors
2. Check TypeScript errors: `npx astro check`
3. Verify all imports resolve correctly
4. Check workflow wrapper script ran

### Deploy Fails

1. Verify wrangler is authenticated: `npx wrangler whoami`
2. Check `wrangler.jsonc` syntax (JSONC allows comments)
3. Ensure database_id is correct in wrangler.jsonc
4. Check migrations applied: `npm run db:migrate:remote`

### API Returns 401

1. Verify API_TOKEN is set (local: `.dev.vars`, prod: secret)
2. Check request includes auth header
3. Use browser network tab to inspect headers
4. Try all three header formats (Bearer, Token, x-api-token)

## Extension Points

### Adding Features

1. **Payment Integration**: Add Stripe/Paddle in workflows
2. **Email Notifications**: Use Cloudflare Email Workers in workflows
3. **Analytics**: Add Cloudflare Analytics or third-party
4. **User Auth**: Add Cloudflare Access or Auth.js
5. **File Uploads**: Use Cloudflare R2 for object storage
6. **Search**: Add full-text search with D1 or external service
7. **Webhooks**: Create webhook endpoints for external integrations

### Architecture Patterns to Follow

When extending:
- ✅ Keep service layer pure (no framework dependencies)
- ✅ Validate input at API boundary with Zod
- ✅ Use React Hook Form + Zod for forms
- ✅ Follow existing component structure (ui/ vs admin/)
- ✅ Add migrations for schema changes
- ✅ Document new endpoints in `api-endpoints.ts`

## Resources

### Documentation

- [Astro Docs](https://docs.astro.build)
- [Cloudflare Workers](https://developers.cloudflare.com/workers)
- [Cloudflare D1](https://developers.cloudflare.com/d1)
- [Cloudflare Workflows](https://developers.cloudflare.com/workflows)
- [Shadcn UI](https://ui.shadcn.com)
- [TanStack Table](https://tanstack.com/table)

### Useful Commands

```bash
# Cloudflare
npx wrangler dev                    # Start local dev server
npx wrangler d1 list                # List D1 databases
npx wrangler d1 execute DB --local --command="SELECT * FROM customers"
npx wrangler secret list            # List production secrets
npx wrangler workflows list         # List workflows

# Astro
npx astro add <integration>         # Add Astro integration
npx astro check                     # Type check
npx astro dev --host                # Expose dev server to network

# Shadcn
npx shadcn-ui@latest add <component> # Add UI component
npx shadcn-ui@latest diff            # Check for updates
```

## Key Principles for AI Assistants

When working with this codebase:

1. **Follow existing patterns**: This codebase has clear conventions - match them
2. **Service layer first**: Business logic goes in services, not API routes
3. **Validate everything**: Use Zod schemas for both API and forms
4. **Type safety**: No `any`, explicit types preferred
5. **Test locally**: Always test with `npm run dev` before deploying
6. **Migrations are permanent**: D1 migrations can't be rolled back easily
7. **Don't break the wrapper**: The workflow wrapper is critical for builds
8. **Match the style**: Use existing components as templates for new ones
9. **Security first**: Never commit secrets, always validate input
10. **Document as you go**: Update this file when adding major features

## Version Info

- **Astro**: 5.7.4
- **React**: 19.0.0
- **Node**: Requires 16.x or higher
- **Wrangler**: 4.16.1

Last Updated: 2025-11-20
