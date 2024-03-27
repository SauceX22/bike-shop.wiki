
# Deployment

## Preparing for Deployment

Before deploying the React Bike Rentals application to production, it's essential to ensure that all environmental configurations are correctly set. This includes:

- Setting `NODE_ENV` to `production`.
- Configuring `DATABASE_URL` with the correct PostgreSQL instance URL provided by Railway.
- Ensuring `NEXTAUTH_URL` accurately points to your production domain.

### Steps

1. **Verify Environment Variables**: Check `.env.production` or your deployment platform's settings to confirm all necessary variables are correctly configured.
2. **Database Migration**: Apply any pending migrations to your PostgreSQL database hosted on Railway to ensure the schema is up-to-date.

## Platform-Specific Guides

### Vercel

Deploying on Vercel offers a streamlined process for Next.js applications:

- Follow the [official Vercel guide for deploying Next.js applications](https://vercel.com/guides/deploying-nextjs-with-vercel) to connect your GitHub repository and set up your project on Vercel.
- Configure environment variables in Vercel’s project settings to match those required by your application, including the `DATABASE_URL` from Railway.

### Railway for PostgreSQL

For database hosting, the project uses Railway:

- Set up your PostgreSQL instance by following [Railway's documentation](https://docs.railway.app/).
- Ensure the `DATABASE_URL` in Vercel’s environment configuration aligns with your Railway database connection string.
