# Vendor Management

A vendor management application built with React, TypeScript, and Vite. It provides tools for tracking vendors, managing approvals, and monitoring performance, all backed by mocked API data (via MSW) so the app runs fully client-side with no external backend.

**Live preview:** https://vendor-management-3x387rkak-nikzdev-8511s-projects.vercel.app

## Features

- **Dashboard** — high-level overview of vendor activity
- **Vendor Directory** — browse and search vendors
- **Vendor Details** — view individual vendor information
- **Vendor Form** — add and edit vendor records
- **Vendor Performance** — track vendor performance metrics
- **Approval Workflow** — manage vendor approval requests
- **Notifications** — in-app notifications

## Tech Stack

- [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/) for tooling and dev server
- [React Router](https://reactrouter.com/) for routing
- [TanStack Query](https://tanstack.com/query) and [TanStack Table](https://tanstack.com/table) for data fetching and tables
- [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) for form handling and validation
- [Zustand](https://zustand-demo.pmnd.rs/) for client state
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [Recharts](https://recharts.org/) for charts
- [MSW](https://mswjs.io/) for mocking the API layer

## Getting Started

```bash
npm install
npm run dev
```

Other scripts:

```bash
npm run build    # type-check and build for production
npm run lint      # run Oxlint
npm run preview   # preview the production build locally
```
