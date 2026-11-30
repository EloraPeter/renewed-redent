# MochiDo

MochiDo is a student productivity app focused on assignments, routines, reminders, and academic progress. This repository is the Next.js application variant named `renewed-redent`; it is separate from the `redent` marketing/dashboard prototype and the `mochido-timeapp` repository.

## Requirements

- Node.js and npm
- PostgreSQL and the configured authentication/notification services for server-backed features

## Local development

```sh
npm install
npm run dev
```

The development script starts Next.js with Webpack. Use `npm run build` to build for production, `npm start` to serve a production build, and `npm run lint` to run ESLint.

## Project structure

- `src/app/` — Next.js routes for marketing, login, signup, and dashboard
- `src/components/` — shared UI components
- `src/actions/` — server actions
- `src/lib/` — application integrations and helpers
- `src/types/` — shared TypeScript types
- `public/` — static assets

Configure database and provider secrets through local environment variables. Do not commit real credentials. Confirm the required variable names from the integration code and example environment files before deploying.