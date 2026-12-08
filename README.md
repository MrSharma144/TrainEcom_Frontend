# TrainEcom Frontend

An Angular 18 e-commerce frontend for customers, vendors, and administrators. It provides product discovery and shopping flows, role-based management dashboards, order processing, notifications, reports, and account settings.

## Features

- Customer shopping: browse products, cart, checkout, order history, wishlist, reviews, and profile management
- Vendor portal: dashboard, product and order management, profile, users, and notifications
- Admin portal: dashboard, products, brands, categories, users, orders, reports, settings, and notifications
- Authentication with route guards and HTTP interceptors
- NgRx-based application state management and effects
- Angular Material and Bootstrap-based responsive UI
- Chart-based dashboards and reports
- Lazy-loaded feature modules

## Tech stack

- Angular 18
- TypeScript 5.5
- Angular Router and Angular Material
- NgRx Store and Effects
- RxJS 7
- Bootstrap 5 and Bootstrap Icons
- Chart.js and ng2-charts
- Karma and Jasmine

## Prerequisites

- Node.js (use a version compatible with Angular 18)
- npm
- Angular CLI

Install the Angular CLI globally if it is not already available:

```bash
npm install -g @angular/cli
```

## Getting started

1. Open a terminal in the project directory:

   ```bash
   cd train-ecom-frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

4. Open `http://localhost:4200/`.

## API configuration

The backend API URL is configured in `src/environments/environment.ts`:

```ts
export const environment = {
  production: false,
  apiBaseUrl: 'https://ecomm-cddbdhgwe9feadgw.centralindia-01.azurewebsites.net/api'
};
```

For local backend development, replace `apiBaseUrl` with your local API URL, for example:

```text
http://localhost:5009/api
```

## Available scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Angular development server |
| `npm run build` | Create a production build |
| `npm run watch` | Build continuously with the development configuration |
| `npm test` | Run unit tests with Karma |
| `npx ng serve --configuration development` | Start in the explicit development configuration |
| `npx ng generate component component-name` | Generate a new component |

Generated build files are written to `dist/train-ecom-frontend/`.

## Application routes

The application has separate protected areas for each role:

- `/` — public/customer home
- `/products` — product catalogue
- `/cart` — shopping cart
- `/checkout` — checkout flow
- `/account` — customer account, profile, orders, cart, and notifications
- `/vendor` — approved-vendor dashboard and management tools
- `/admin` — administrator dashboard and management tools

Routes are lazy-loaded and protected through authentication, role, portal-access, customer, and vendor approval guards.

## Project structure

```text
src/
├── app/
│   ├── core/                 # Guards, interceptors, models, services, and store
│   ├── features/             # Feature modules for auth and e-commerce areas
│   ├── shared/               # Shared layouts, components, directives, and utilities
│   ├── app-routing.module.ts
│   ├── app.component.ts
│   └── app.module.ts
├── environments/             # Environment-specific configuration
├── assets/                   # Public static assets
├── index.html
├── main.ts
└── styles.css
```

## Building for production

Create the production bundle:

```bash
npm run build
```

The generated application will be available in `dist/train-ecom-frontend/browser/`.

Before deployment, confirm that `apiBaseUrl` points to the intended deployed backend.

## Running tests

Run the unit test suite:

```bash
npm test
```

Angular CLI scaffolding help is available with:

```bash
npx ng help
```
