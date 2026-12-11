# Stockguard

An inventory backend for a shop or warehouse, built with NestJS, TypeORM and PostgreSQL. It tracks products, suppliers and purchase and sale invoices, warns when stock runs low, and exports a PDF report.

## What's inside

| Module | Route | What it does |
| --- | --- | --- |
| Auth | `/auth` | Register and log in with a JWT. Passwords are hashed with bcrypt. |
| Products | `/products` | Products with a current quantity and a minimum quantity. |
| Suppliers | `/suppliers` | Supplier records. |
| Invoices | `/invoice` | Purchase and sale invoices. |
| Invoice items | `/invoice-item` | The lines of each invoice, each linked to a product. |
| Alerts | `/alerts` | Every 12 hours a scheduled job checks each product against its minimum, creates a low-stock or out-of-stock alert (once, until it's read) and emails it. Alerts can be listed and marked as read. |
| Reports | `/reports` | Profit, quantity sold, best sellers and active suppliers, plus a full report as a PDF built with pdfkit. |

Access is split by role with a roles guard: `Admin`, `Seller`, `Storeman` and `Accountant`. Swagger docs are served at `/api-docs`.

## Project layout

```
src/
  main.ts               app bootstrap and Swagger
  app.module.ts         modules, scheduler and mailer
  database/             TypeORM connection
  auth/ decorator/      login, roles and the roles guard
  middleware/           JWT check
  products/ supplier/ invoice/ invoice-item/ alerts/ reports/
```

## Run it locally

Requirements: Node.js 20 or newer, and PostgreSQL.

1. `npm install`
2. Create a `.env` file with these values:
   - `DATABASE_URL`: the PostgreSQL connection string
   - `JWT_SECRET`
   - `ADMIN_EMAIL` and `EMAIL_PASSWORD`: the Gmail account and app password that send the alert emails
3. `npm run build`.

The app is built as a serverless handler (`src/main.ts` exports `handler` through `@vendia/serverless-express` and never calls `app.listen`), so it runs on Vercel or Lambda as it is. To run it as a normal local server, add `await app.listen(process.env.PORT ?? 3000)` in `bootstrap()`.

TypeORM runs with `synchronize: true`, so the tables are created from the entities on start. That suits development; turn it off and use migrations before running it on real data.

## Scripts

- `npm run build`: compile to `dist/`
- `npm run start:prod`: run the compiled app
- `npm test`, `npm run test:e2e`: unit and end-to-end tests
- `npm run lint`

`vercel.json` sends every request to the compiled `dist/main.js`.
