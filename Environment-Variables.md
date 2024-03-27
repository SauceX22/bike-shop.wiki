
## Environment Variables

In the React Bike Rentals project, we utilize environment variables to manage configuration and secrets both on the server and client sides. To streamline this process and ensure the robustness of our application, we've adopted the **T3 Env** library. This choice allows us to define, validate, and use environment variables with greater confidence and less hassle.

### T3 Env Overview

T3 Env offers a simplified and error-resistant approach to handling environment variables. It allows for the definition of environment variable schemas, ensuring that our application doesn't run with missing or incorrect configurations. The library also supports transformations, default values, and specific settings for different environments (development, test, production), enhancing our project's scalability and maintainability.

For a deeper dive into T3 Env and its capabilities, refer to the [T3 Env Documentation](https://env.t3.gg/docs/introduction).

### Project Environment Variable Setup

Our project leverages T3 Env to define two main categories of environment variables: server-side and client-side.

#### Server-Side Variables

These are essential for the server's operation and include configurations such as database connections and authentication secrets. For example:

- `DATABASE_URL`: The connection string to our database. It's validated to ensure it's a proper URL and not left as the default placeholder.
- `NODE_ENV`: Specifies the environment the application is running in. Defaults to `development` if not specified.
- `NEXTAUTH_SECRET`: A secret key used by NextAuth.js for authentication. It's mandatory in production for security reasons.
- `NEXTAUTH_URL`: The base URL for the NextAuth.js callbacks. It dynamically adapts to Vercel's deployment URL if available.

#### Client-Side Variables

Client-side variables are exposed to the browser and include any global settings needed by the frontend:

- `NEXT_PUBLIC_APP_URL`: The public-facing URL of the application. This is accessible both server-side and client-side thanks to the `NEXT_PUBLIC_` prefix.

#### Validation and Usage

Our `env.mjs` file outlines the schema for these variables using Zod for validation, ensuring that each variable meets our requirements before the application builds or runs. This proactive validation step helps prevent runtime errors related to misconfiguration.

To use these variables within the application, we import `env` from `env.mjs`, granting us access to a typed and validated set of environment variables that align with our defined schema.

```javascript
import { env } from "@/env.mjs";

console.log(env.DATABASE_URL); // Use environment variables safely throughout the project
```

#### Skipping Validation

In certain scenarios, like Docker builds, you might need to skip environment variable validation. Our setup supports this via the `SKIP_ENV_VALIDATION` flag, allowing for more flexible deployment workflows.

### Best Practices

- **Securely Manage Secrets**: Always keep sensitive information, such as `NEXTAUTH_SECRET`, out of version control. Use environment-specific files or secrets management tools.
- **Prefix Client-Side Variables**: Use the `NEXT_PUBLIC_` prefix for any environment variable that needs to be accessible client-side, ensuring Next.js includes it in the browser bundle.
- **Validate Early**: Leverage T3 Env's validation features to catch configuration errors during the build phase, rather than at runtime.

By integrating T3 Env into our project, we've established a reliable and efficient method for managing our environment variables, ensuring our application runs smoothly across different environments and deployments.