# Frontend Technology Research

## 1. Objective

Select a maintainable, secure, reusable and responsive frontend
technology stack for TaskFlow.

Research date: December 24, 2026.

## 2. Selected Technologies

| Technology | Purpose | Status |
|---|---|---|
| Next.js 16 | Frontend framework and routing | Mandatory |
| React | Component-based user interfaces | Selected |
| TypeScript | Static type checking | Selected |
| Node.js 24 LTS | JavaScript runtime | Selected |
| Tailwind CSS | Responsive styling | Selected |
| shadcn/ui | Customizable UI components | Selected |
| TanStack Query | API data fetching and caching | Selected |
| ESLint | Code quality | Selected |
| Figma | UI/UX design and prototyping | Mandatory |

## 3. Next.js

Next.js is a React-based framework that provides routing,
rendering strategies and production build tools.

TaskFlow will use the App Router and feature-based organization.

Reasons for selection:

- Required by the project supervisor.
- Supports reusable layouts and components.
- Provides TypeScript integration.
- Supports server and client components.
- Supports containerized deployment.

## 4. TypeScript and React

React will be used to build reusable user interface components.

TypeScript will provide type safety for:

- API responses.
- Component properties.
- Forms.
- Authentication data.
- Application state.

Each React component will have its own file.

## 5. UI/UX and Styling

Figma will be used to create the approved application designs.

Tailwind CSS and shadcn/ui will be used to implement the design
system, including:

- Buttons and inputs.
- Dialogs and dropdowns.
- Tables and cards.
- Navigation and dashboards.
- Responsive layouts.

Components must match the approved Figma designs.

## 6. API Communication

The frontend will communicate with the ASP.NET Core REST API
through HTTPS.

TanStack Query will manage server-state fetching,
cache invalidation, loading states and request errors.

Tenant-specific queries must include the tenant context
in their cache keys.

Cached private data must be cleared when switching
accounts or tenants as appropriate.

## 7. Candidate Technologies

| Technology | Purpose |
|---|---|
| React Hook Form | Form management |
| Zod | Client-side form validation |
| Lucide React | Interface icons |
| dnd-kit | Kanban drag-and-drop |
| Recharts | Dashboard charts |
| Zustand | Shared client-side state if needed |

Candidates will only be introduced when required by a feature.

## 8. Security Considerations

- No database access from the frontend.
- No secrets inside public environment variables.
- No authorization decisions based only on the UI.
- All protected operations must be authorized by the backend.
- Private tenant data must not be publicly cached.
- Dependencies must be reviewed and kept up to date.

## 9. Alternatives Considered

React with Vite provides a simpler SPA setup, but Next.js
was selected because it is a project requirement and provides
an integrated application framework.

Angular and Vue were not selected because they would increase
learning effort and do not satisfy the required frontend stack.

## 10. Official References

- https://nextjs.org/docs/app/getting-started
- https://nextjs.org/support-policy
- https://react.dev/learn
- https://nodejs.org/en/about/previous-releases
- https://tailwindcss.com/docs
- https://ui.shadcn.com/docs
- https://tanstack.com/query/latest/docs/framework/react/overview
