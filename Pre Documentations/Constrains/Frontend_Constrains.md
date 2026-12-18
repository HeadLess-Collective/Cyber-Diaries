# Cyber Diaries — Frontend Development Standards

**Document Version:** 1.0  
**Status:** Approved  
**Scope:** React + Next.js Frontend  
**Language:** JavaScript (ES Modules)  
**Architecture:** Next.js App Router + ASP.NET Core Web API  
**Project:** Cyber Diaries

---

## 1. Technology Stack

| Area | Selected Technology |
|---|---|
| UI Library | React |
| Framework | Next.js |
| Language | JavaScript (ES6+) |
| Routing | Next.js App Router |
| Styling | Tailwind CSS |
| Design Tokens | CSS Variables |
| UI Components | shadcn/ui |
| Component Primitives | Radix UI |
| Forms | React Hook Form |
| Schema Validation | Zod |
| API | ASP.NET Core Web API |
| Data Fetching | Next.js Server-side Fetching |
| Client-side Server State | TanStack Query, when justified |
| Unit/Component Testing | Vitest + React Testing Library |
| End-to-End Testing | Playwright |
| Linting | ESLint |
| Formatting | Prettier |

**Important constraints:**
- JavaScript only. TypeScript is not part of the current project scope.
- Use the stable, compatible releases of the selected packages.
- Do not add a library merely because it is popular.
- Review package maintenance, security, compatibility, licensing, and whether a native solution is sufficient before adding dependencies.

---

## 2. Frontend Architecture

### 2.1 Architectural Approach

Use a feature-oriented frontend structure within the Next.js App Router.

The frontend should be organized around application features and responsibilities, rather than creating unnecessary layers or abstractions.

### 2.2 Architecture Responsibilities

**Next.js Frontend:**
- Render application pages and UI.
- Handle navigation and route composition.
- Manage UI state and user interactions.
- Perform server-side API communication.
- Handle frontend validation and presentation.
- Provide loading, error, and empty states.
- Manage the browser-facing authentication flow through secure server-side mechanisms.

**ASP.NET Core Backend:**
- Own all business rules and application workflows.
- Own authentication and token issuance.
- Own authorization and permission enforcement.
- Validate business operations.
- Access PostgreSQL and other backend infrastructure.
- Return authoritative API responses.

The frontend must never become a second implementation of backend business logic.

### 2.3 Separation of Concerns

- UI components should focus on presentation and interaction.
- Feature modules should organize feature-specific functionality.
- Shared components should contain genuinely reusable UI.
- API communication should be centralized.
- Authentication-related operations should be isolated from ordinary UI components.
- Avoid unnecessary abstractions, wrappers, and service layers.

---

## 3. Project Structure

Use the following initial structure:

```text
cyber-diaries-frontend/
│
├── public/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── src/
│   │
│   ├── app/
│   │   ├── (public)/
│   │   │   ├── login/
│   │   │   └── register/
│   │   │
│   │   ├── (dashboard)/
│   │   │   ├── dashboard/
│   │   │   ├── labs/
│   │   │   └── profile/
│   │   │
│   │   ├── api/
│   │   │   └── auth/
│   │   │
│   │   ├── layout.js
│   │   ├── page.js
│   │   ├── loading.js
│   │   ├── error.js
│   │   └── not-found.js
│   │
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   └── shared/
│   │
│   ├── features/
│   │   ├── authentication/
│   │   ├── labs/
│   │   ├── users/
│   │   └── dashboard/
│   │
│   ├── lib/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── validation/
│   │   └── utils/
│   │
│   ├── hooks/
│   ├── contexts/
│   ├── styles/
│   └── constants/
│
├── .env.example
├── components.json
├── eslint.config.mjs
├── jsconfig.json
├── next.config.mjs
└── package.json
```

**Structure rules:**
- `app/`: Routing, layouts, route-level composition, and route handlers.
- `components/ui/`: Reusable low-level UI components, including shadcn/ui components.
- `components/layout/`: Application layout components.
- `components/shared/`: Components shared by multiple features.
- `features/`: Feature-specific components, hooks, schemas, and supporting logic.
- `lib/api/`: Centralized API communication.
- `lib/auth/`: Server-side authentication utilities.
- `lib/validation/`: Shared validation utilities where appropriate.
- `hooks/`: General-purpose reusable React hooks.
- `contexts/`: Context providers when shared client state is genuinely needed.

Do not create empty folders or unnecessary files before they have a real purpose.

---

## 4. JavaScript Coding Standards

Follow modern JavaScript and React conventions.

### 4.1 Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Components | PascalCase | `LabCard.jsx` |
| Functions | camelCase | `getLabDetails()` |
| Variables | camelCase | `currentUser` |
| Constants | UPPER_SNAKE_CASE for true global constants | `API_BASE_URL` |
| Hooks | camelCase with `use` prefix | `useLabProgress()` |
| Contexts | PascalCase | `AuthContext` |
| Utility files | camelCase or descriptive kebab-case | `formatDate.js` |
| Route segments | lowercase | `/labs/[id]` |

### 4.2 General Rules

- Use `const` by default.
- Use `let` only when reassignment is necessary.
- Avoid `var`.
- Prefer arrow functions where appropriate.
- Use destructuring when it improves readability.
- Use template literals for dynamic strings.
- Use optional chaining and nullish coalescing appropriately.
- Avoid deeply nested conditional expressions.
- Avoid unnecessary mutation of objects and arrays.
- Keep functions focused on one responsibility.
- Use explicit, descriptive names.
- Avoid unexplained magic values.
- Use ES Modules (`import` / `export`).
- Avoid default exports for ordinary utility functions; follow Next.js conventions for route entry files.

### 4.3 Code Quality

- Prefer readable code over clever code.
- Avoid premature optimization.
- Avoid duplicated business rules.
- Extract shared logic only when reuse or clarity justifies it.
- Handle rejected promises and asynchronous failures explicitly.
- Never silently swallow errors.

---

## 5. React Standards

### 5.1 Component Design

- Build the UI using reusable functional components.
- Use function components and React Hooks.
- Keep components focused and reasonably small.
- Separate presentation from complex feature logic when beneficial.
- Prefer composition over complicated inheritance-like structures.
- Avoid creating components for trivial markup without a real benefit.
- Do not create overly generic components that make the UI difficult to understand.

### 5.2 React Hooks

Follow the official Rules of Hooks:

- Call Hooks only at the top level of React components or custom Hooks.
- Never call Hooks inside loops, conditions, or nested functions.
- Never call Hooks from ordinary JavaScript functions.
- Keep custom Hooks focused on reusable stateful logic.
- Keep side effects outside the render phase.

### 5.3 State Management

Use the simplest appropriate state mechanism.

**Decision order:**

1. Local component state using `useState`.
2. Shared state through component composition.
3. Context API for genuinely shared, relatively stable client state.
4. A dedicated state-management library only when the application demonstrates a real need.

Do not introduce Redux by default.

Use URL search parameters for state that should be shareable or preserved in navigation, such as filters, search terms, and pagination.

Do not duplicate server data unnecessarily in client state.

### 5.4 Effects

- Do not use `useEffect` to derive values that can be calculated during rendering.
- Do not use `useEffect` for data fetching when Next.js server-side fetching is appropriate.
- Use Effects for synchronization with external systems and browser APIs when necessary.
- Always consider cleanup for subscriptions, event listeners, and other external resources.

### 5.5 Component Boundaries

Use Server Components by default.

Use Client Components only when the component requires:
- React state or event handlers.
- Browser APIs.
- Client-side Effects.
- Client-side interactive libraries.

Keep the `'use client'` boundary as small as practical.

Do not convert an entire page or layout into a Client Component just because one child needs interactivity.

---

## 6. Next.js Standards

### 6.1 App Router

Use the Next.js App Router.

Follow its conventions for:
- `page.js`
- `layout.js`
- `loading.js`
- `error.js`
- `not-found.js`
- Route Handlers
- Dynamic routes
- Metadata

Avoid implementing a separate routing system.

### 6.2 Server Components

Server Components are the default.

Use them for:
- Initial page rendering.
- Server-side API requests.
- Data preparation.
- Reading server-only configuration.
- Rendering content that does not require browser interaction.

### 6.3 Client Components

Use Client Components only when necessary.

Examples:
- Interactive forms.
- Dropdown menus.
- Dialogs and modals.
- Client-side filters.
- Interactive lab controls.
- Browser-dependent functionality.

Avoid unnecessarily expanding the client-side JavaScript bundle.

### 6.4 Data Fetching

Prefer server-side data fetching for initial page data when appropriate.

Use Next.js-supported data fetching patterns.

Rules:
- Centralize API communication.
- Use explicit caching policies.
- Do not accidentally cache user-specific or sensitive responses.
- Use `no-store` for authenticated, user-specific data unless a carefully designed caching strategy explicitly allows otherwise.
- Use streaming and Suspense when they improve the loading experience.
- Do not fetch the same data repeatedly without a reason.
- Do not access PostgreSQL or MongoDB directly from the frontend.

### 6.5 Server Actions and Route Handlers

Use Server Actions for suitable UI-triggered server operations.

Use Route Handlers when an HTTP endpoint is needed, including authentication-related endpoints and the frontend BFF.

Neither should become a second backend business-logic layer.

All actual business operations must be delegated to the ASP.NET Core API.

### 6.6 Metadata and Assets

- Use Next.js Metadata API for page metadata.
- Use `next/image` for optimized images when appropriate.
- Use `next/font` for font optimization when appropriate.
- Keep static assets in `public/`.
- Avoid unnecessary client-side image and font loading.

---

## 7. API Integration Standards

### 7.1 Integration Architecture

The frontend communicates with the existing ASP.NET Core Web API.

Use a centralized server-side API client.

The browser should not communicate directly with protected backend endpoints or receive JWT credentials.

**Selected approach: Next.js Backend for Frontend (BFF) pattern for protected browser interactions.**

The BFF is a thin communication layer. It must not duplicate backend business logic.

### 7.2 Responsibilities

**Next.js API Client:**
- Centralize HTTP requests.
- Set common headers.
- Handle request serialization.
- Handle response parsing.
- Normalize communication errors.
- Forward authentication credentials server-side.
- Support cancellation where appropriate.

**ASP.NET Core API:**
- Validate requests.
- Enforce business rules.
- Authenticate users.
- Authorize operations.
- Execute application workflows.
- Return authoritative responses.

### 7.3 API Client Rules

- Do not scatter raw `fetch()` calls throughout components.
- Keep protected API communication in server-only modules.
- Do not expose internal API credentials or tokens to the browser.
- Use environment variables for API configuration.
- Set appropriate request timeouts and cancellation behavior.
- Handle network errors separately from API validation errors.
- Avoid duplicating API endpoint definitions.
- Keep request and response contracts consistent with the backend DTOs.

### 7.4 Error Handling

Handle common API outcomes consistently:

- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`
- `409 Conflict`
- `422 Unprocessable Content`, when used by the API contract
- `429 Too Many Requests`
- `500 Internal Server Error`
- Network and timeout failures

Never expose internal stack traces, infrastructure details, or sensitive backend information to users.

---

## 8. Authentication and Authorization

### 8.1 Authentication Architecture

The backend owns authentication.

The selected backend authentication mechanism remains:

- ASP.NET Core Identity.
- JWT Access Tokens.
- Refresh Tokens.
- Refresh Token Rotation.
- Refresh Token Revocation.
- Roles, Claims, and Policies.

Next.js integrates with this mechanism without implementing an independent authentication system.

### 8.2 Token Storage

Use server-managed cookies with appropriate security attributes:

- `HttpOnly`
- `Secure` in production
- `SameSite=Lax` where compatible with the deployment flow
- Appropriate `Path`
- Appropriate expiration

The browser must never store access or refresh tokens in:
- `localStorage`
- `sessionStorage`
- JavaScript-accessible persistent storage

The frontend BFF should keep tokens inaccessible to client-side JavaScript.

### 8.3 Authentication Flow

The intended flow:

1. The user submits login credentials through the frontend.
2. A Next.js server endpoint forwards the credentials to the ASP.NET Core API.
3. The backend validates credentials and issues tokens.
4. Next.js receives the token response server-side.
5. Next.js stores the tokens in appropriately configured HttpOnly cookies.
6. Protected frontend requests are forwarded server-side with the access token.
7. When the access token expires, the server-side authentication layer handles refresh using the backend refresh endpoint.
8. The backend validates and rotates the refresh token.
9. Next.js updates or clears the cookies according to the result.

The browser must not receive the raw tokens.

### 8.4 CSRF Protection

Because cookies are automatically attached to requests, protect state-changing BFF endpoints.

Use:
- Appropriate SameSite cookie settings.
- Origin/Referer validation where applicable.
- CSRF protection for sensitive state-changing operations.
- Secure handling of login, logout, refresh, and mutation endpoints.

### 8.5 Authorization

Frontend authorization is primarily for user experience.

It can:
- Hide unavailable actions.
- Display appropriate navigation.
- Redirect users from inaccessible pages.
- Present permission-aware UI.

However:

**The ASP.NET Core API must independently enforce authorization on every protected operation.**

Never trust a hidden button, frontend role check, route guard, or client-side permission value as a security boundary.

---

## 9. Forms and Validation

### 9.1 Selected Libraries

- React Hook Form for form state and submission management.
- Zod for schema-based validation.

### 9.2 Form Standards

- Validate user input on the client for usability.
- Validate all important input again on the backend.
- Keep validation rules organized and reusable where appropriate.
- Display clear field-level error messages.
- Disable repeated submissions while requests are pending.
- Provide loading, success, and failure feedback.
- Preserve entered values when appropriate after validation failures.
- Avoid unnecessary controlled inputs when uncontrolled form handling is sufficient.

Client-side validation is not a replacement for backend validation.

---

## 10. Styling and UI Standards

### 10.1 Styling Strategy

**Primary:** Tailwind CSS.

**Design Tokens:** CSS Variables.

**Additional Styling:** CSS Modules only when they provide a clear advantage for isolated or complex styles.

Avoid introducing multiple competing styling systems.

### 10.2 Component Library

**Selected:** shadcn/ui with Radix UI primitives.

Reasons:
- Components are added to the project source rather than treated as an opaque UI package.
- Component behavior can be customized.
- Radix provides accessible interaction primitives.
- The approach integrates naturally with Tailwind CSS.
- It provides a reusable foundation without forcing a complete visual identity.

Configure shadcn/ui for JavaScript output. Do not allow generated `.tsx` or `.ts` files to introduce TypeScript into the project.

### 10.3 Design System

Use centralized design tokens for:
- Colors.
- Typography.
- Spacing.
- Border radius.
- Shadows.
- Z-index layers.
- Transitions.

Avoid hardcoding repeated design values across components.

### 10.4 Responsive Design

Use a mobile-first approach.

The interface must adapt to:
- Mobile phones.
- Tablets.
- Desktop screens.
- Large displays.

Do not rely on fixed widths when a responsive layout is more appropriate.

### 10.5 Accessibility

Follow WCAG accessibility principles and semantic HTML.

- Use correct HTML elements.
- Provide labels for form controls.
- Support keyboard navigation.
- Maintain visible focus indicators.
- Use accessible dialog and menu behavior.
- Provide meaningful alternative text for informative images.
- Maintain sufficient color contrast.
- Do not communicate status through color alone.

### 10.6 RTL and Internationalization Readiness

Keep the styling compatible with right-to-left layouts.

- Prefer CSS logical properties where appropriate.
- Avoid unnecessary assumptions about left-to-right layout.
- Keep text direction separate from visual component logic.
- Ensure forms, navigation, dialogs, and tables can support RTL.

---

## 11. Performance Standards

Prioritize performance without premature optimization.

- Prefer Server Components when appropriate.
- Minimize unnecessary Client Components.
- Avoid large dependencies when native solutions are sufficient.
- Use dynamic imports for genuinely heavy client-side components.
- Optimize images with `next/image`.
- Use `next/font` where appropriate.
- Avoid unnecessary re-renders.
- Use pagination for large data collections.
- Avoid loading large datasets when only a subset is required.
- Use caching only when the data's security and freshness requirements permit it.
- Use Suspense and streaming where they improve perceived performance.

Do not use `useMemo`, `useCallback`, or memoization everywhere. Apply them when there is a demonstrated performance or referential-stability benefit.

---

## 12. Error and Loading States

Provide consistent UI states.

### Loading
- Use `loading.js` for route-level loading experiences where appropriate.
- Use component-level loading indicators for interactive operations.
- Use skeletons when they meaningfully improve perceived loading.

### Errors
- Use Next.js error boundaries.
- Display understandable error messages.
- Keep technical details in server-side logs.
- Provide retry behavior when appropriate.
- Avoid exposing sensitive exception information.

### Empty States
Provide meaningful empty states for:
- No labs available.
- No search results.
- No activity history.
- No notifications.
- No records matching the selected filters.

---

## 13. Frontend Security Standards

- Never expose secrets in Client Components.
- Never use `NEXT_PUBLIC_` variables for secrets.
- Keep server-only code isolated from client bundles.
- Do not trust user input.
- Avoid unsafe HTML rendering.
- Sanitize untrusted HTML if rendering it is genuinely necessary.
- Prevent XSS through safe rendering and appropriate output handling.
- Protect cookie-authenticated mutations against CSRF.
- Enforce authorization on the backend.
- Avoid leaking sensitive data through logs or error messages.
- Apply appropriate Content Security Policy and security headers.
- Validate redirect destinations to prevent open redirect vulnerabilities.
- Keep dependencies updated and review security advisories.
- Do not store authentication tokens in browser-accessible storage.

---

## 14. Testing Standards

### 14.1 Selected Tools

| Test Type | Tool |
|---|---|
| Unit Tests | Vitest |
| Component Tests | React Testing Library |
| End-to-End Tests | Playwright |

### 14.2 Testing Rules

**Unit Testing:**
- Test utility functions.
- Test validation logic.
- Test independent frontend logic.

**Component Testing:**
- Test user-visible behavior.
- Test form validation.
- Test loading and error states.
- Test accessibility-relevant interactions.

**End-to-End Testing:**
- Test login and logout.
- Test protected navigation.
- Test important user workflows.
- Test lab interactions and progress-related workflows.
- Test important API integration paths.

Prefer testing observable behavior rather than internal implementation details.

---

## 15. Code Quality and Tooling

### 15.1 ESLint

Use ESLint with the official Next.js and React recommendations.

Enforce:
- React Rules of Hooks.
- Correct component patterns.
- Detection of common React errors.
- Consistent code quality.

### 15.2 Prettier

Use Prettier for consistent formatting.

Avoid manually enforcing formatting rules that Prettier already handles.

### 15.3 Dependency Management

Before adding a dependency, evaluate:
1. Is it actually needed?
2. Is there a built-in React or Next.js solution?
3. Is it actively maintained?
4. Is it compatible with the current stack?
5. Does it introduce security or licensing concerns?
6. Does its benefit justify its maintenance cost?

### 15.4 Environment Configuration

Use:
- `.env.local` for local development secrets and environment-specific values.
- `.env.example` for documenting required variables without actual secrets.
- Deployment environment variables or a secret manager in production.

Never commit real secrets.

---

## 16. Architectural Restrictions

The following are prohibited unless a documented technical reason justifies an exception:

- Introducing TypeScript into the current project.
- Duplicating backend business logic in Next.js.
- Accessing backend databases directly from the frontend.
- Storing JWT tokens in localStorage or sessionStorage.
- Enforcing security exclusively through frontend checks.
- Making every component a Client Component.
- Using `useEffect` for data fetching when server-side fetching is appropriate.
- Introducing Redux without a demonstrated need.
- Adding unnecessary state-management libraries.
- Scattering API requests across UI components.
- Creating excessive abstraction layers.
- Adding multiple styling systems without a clear reason.
- Exposing secrets through client-side environment variables.
- Rendering untrusted HTML without appropriate sanitization.
- Adding dependencies without evaluating their necessity and maintenance impact.

---

## 17. Official References

The following documentation takes precedence when implementing framework-specific behavior.

### React
- React Documentation: https://react.dev/
- Rules of React: https://react.dev/reference/rules
- Managing State: https://react.dev/learn/managing-state

### Next.js
- Next.js Documentation: https://nextjs.org/docs
- App Router: https://nextjs.org/docs/app
- Server and Client Components: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Data Fetching: https://nextjs.org/docs/app/getting-started/fetching-data
- Authentication: https://nextjs.org/docs/app/guides/authentication
- Data Security: https://nextjs.org/docs/app/guides/data-security

### UI and Styling
- Tailwind CSS: https://tailwindcss.com/docs
- shadcn/ui: https://ui.shadcn.com/docs
- Radix UI: https://www.radix-ui.com/primitives/docs/overview/introduction

### Forms and Validation
- React Hook Form: https://react-hook-form.com/
- Zod: https://zod.dev/

### Testing and Quality
- Vitest: https://vitest.dev/
- React Testing Library: https://testing-library.com/docs/react-testing-library/intro/
- Playwright: https://playwright.dev/docs/intro
- ESLint: https://eslint.org/docs/latest/

### Industry Adoption Reference
- Stack Overflow Developer Survey 2026: https://survey.stackoverflow.co/2026/technology/data

---

## 18. Final Approval

The following frontend decisions are established for Cyber Diaries:

- React + Next.js.
- JavaScript only.
- App Router.
- Server Components by default.
- Tailwind CSS + CSS Variables.
- shadcn/ui + Radix UI.
- Feature-oriented project structure.
- Centralized server-side API communication.
- Next.js BFF for protected browser interactions.
- HttpOnly cookie-based token handling.
- Backend-owned authentication, authorization, and business logic.
- React Hook Form + Zod.
- Local React state first.
- TanStack Query only when justified.
- Vitest + React Testing Library + Playwright.
- ESLint + Prettier.

**These standards define the initial frontend architecture and implementation rules for Cyber Diaries.** Any future deviation must be justified by an actual project requirement, not simply by personal preference or library popularity.