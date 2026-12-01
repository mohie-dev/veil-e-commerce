# Veil Backend

The backend API for the Veil e-commerce application. It is built with NestJS and TypeScript, uses PostgreSQL through Prisma, and provides authentication, catalog, order, store settings, and image upload endpoints.

## Requirements

- Node.js 22 LTS (recommended)
- npm
- A PostgreSQL database
- Cloudinary credentials for image uploads

## Local setup

Run these commands from the `veil-backend` directory:

```bash
npm ci
```

Create a `.env` file in this directory with the values required by the application:

```dotenv
NODE_ENV=development
PORT=3000
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?sslmode=require"
DIRECT_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?sslmode=require"
JWT_SECRET="<replace-with-a-secret-at-least-16-characters-long>"
JWT_EXPIRES_IN=7d
CLOUDINARY_CLOUD_NAME="<your-cloud-name>"
CLOUDINARY_API_KEY="<your-api-key>"
CLOUDINARY_API_SECRET="<your-api-secret>"
FRONTEND_URL="http://localhost:5173"
```

`DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, and the three Cloudinary values are required. The application defaults `NODE_ENV` to `development`, `PORT` to `3000`, and `JWT_EXPIRES_IN` to `7d`. Set `FRONTEND_URL` to the frontend origin allowed by CORS. Keep real credentials out of source control.

Generate the Prisma client and apply development migrations:

```bash
npx prisma generate
npx prisma migrate dev
```

To load the configured seed data, run:

```bash
npx prisma db seed
```

## Running

Start the API in watch mode:

```bash
npm run start:dev
```

The API listens on port `3000` by default. Override it with `PORT` if needed.

## API

All API routes use the `/api/v1` prefix. Swagger documentation is available at `/api/docs` (for example, `http://localhost:3000/api/docs`).

Main route groups:

| Route | Purpose |
| --- | --- |
| `/auth` | Login and current-user information |
| `/categories` | Product categories |
| `/products` | Product catalog |
| `/variants` | Product variants |
| `/packages` | Product bundles |
| `/orders` | Order creation, tracking, and management |
| `/customers` | Customer records |
| `/settings` | Store settings |
| `/upload` | Image uploads |

Most routes are protected by JWT authentication; public access is explicitly enabled for applicable endpoints. Consult Swagger for endpoint methods, request schemas, and authorization requirements.

## Database

The Prisma schema is in `prisma/schema.prisma`, and versioned migrations are in `prisma/migrations/`.

For production, apply committed migrations with:

```bash
npx prisma migrate deploy
```

Do not use `prisma migrate dev` against a production database.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run start` | Start NestJS |
| `npm run start:dev` | Start in watch mode |
| `npm run start:debug` | Start in debug/watch mode |
| `npm run build` | Compile the backend into `dist/` |
| `npm run start:prod` | Run the compiled backend |
| `npm run lint` | Lint `src/` and `test/` |
| `npm test` | Run unit tests |
| `npm run test:e2e` | Run end-to-end tests |
| `npm run test:cov` | Run tests with coverage |
