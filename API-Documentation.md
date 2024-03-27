# API & Authentication Documentation

## API

### Introduction to Our Backend Technologies

The React Bike Rentals project leverages two key technologies for its backend architecture: **tRPC** and **Prisma ORM**. These technologies have been chosen for their efficiency, flexibility, and developer-friendly nature, allowing us to build a robust and scalable backend.

#### tRPC

tRPC stands for TypeScript Remote Procedure Call, which enables developers to build typesafe APIs without the need for traditional REST or GraphQL schemas. By leveraging TypeScript's capabilities, tRPC simplifies the process of creating and consuming APIs, ensuring type safety between the frontend and backend.

tRPC's design eliminates the need for manual type definitions on the client side, streamlining the development process and reducing the potential for errors. To learn more about tRPC and how it's used in our project, visit the [tRPC Documentation](https://trpc.io/).

#### Prisma ORM

Prisma ORM (Object-Relational Mapping) is a next-generation ORM for Node.js and TypeScript. It makes database access easy with an auto-generated and type-safe query builder that's tailored for TypeScript. Prisma helps bridge the gap between the database and our server, allowing for straightforward data operations.

With Prisma, we can define our application models in a human-readable schema, automatically generate CRUD operations, and perform complex queries with ease. This leads to a more maintainable and clear database layer within our project. For more details on Prisma ORM, check out the [Prisma Documentation](https://www.prisma.io/docs/).

By utilizing tRPC and Prisma ORM, the React Bike Rentals project benefits from strong typing, simplified data handling, and streamlined development workflows. These technologies are integral to our backend, enabling us to create a powerful and efficient platform for bike rental management.

---

## Endpoints

### Creating New Endpoints

#### Organizing Routers

When you need to add a new feature or a set of related endpoints, create a router. Here's how:

1. **Create a Router File**: In the `./src/server/api/routers` directory, create a new file with an appropriate name based on the data or feature it handles (e.g., `bike.ts` for bike-related operations).

2. **Define the Router**: Use the `createTRPCRouter` function to define your router, incorporating any necessary procedures for queries and mutations.

   ```typescript
   import { createTRPCRouter } from "@/server/api/trpc";
   import { TRPCError } from "@trpc/server";
   // Additional imports...

   export const bikeRouter = createTRPCRouter({
     // Define your queries and mutations here
   });
   ```

3. **Include the Router in the Application**: To expose your router to the application, import it into the root router file and add it to the `appRouter`:

   ```typescript
   // src/server/api/routers/_app.ts
   import { bikeRouter } from "@/server/api/routers/bike";
   import { createTRPCRouter } from "@/server/api/trpc";

   export const appRouter = createTRPCRouter({
     bike: bikeRouter,
     // Include other routers as needed
   });

   export type AppRouter = typeof appRouter;
   ```

#### Using Authorization Middleware

Choose the appropriate authorization scheme for your endpoint to ensure only authorized users can access it:

- **`publicProcedure`**: Accessible by anyone, authenticated or not.
- **`protectedProcedure`**: Requires the user to be authenticated.
- **`protectedManagerProcedure`**: Accessible only by users with a "MANAGER" role.
- **`protectedUserProcedure`**: Accessible only by users with a "USER" role.

Here's an example of defining an endpoint with `protectedManagerProcedure`:

```typescript
import { protectedManagerProcedure } from "@/server/api/trpc";

export const someManagerSpecificAction = protectedManagerProcedure
  .input(/* Your input validation here using zod or any validator */)
  .mutation(async ({ ctx, input }) => {
    // Your mutation logic here, accessible only by managers
  });
```


#### Creating Endpionts Best Practices

When creating endpoints, it's crucial to adhere to best practices to ensure your API is secure, maintainable, and user-friendly:

- **Authorization**: Always use the appropriate authorization middleware to protect your endpoints. This safeguards sensitive operations and data access.
  
- **Input Validation**: Define clear and strict input schemas using tools like Zod. This practice helps prevent invalid or malicious data from affecting your application and database.
  
- **Feedback on Actions**: Implement `onSuccess` and `onError` callbacks for mutations to provide users with immediate feedback on the action's outcome.

  **Example**:

  ```javascript
  const { mutateAsync: createUser } = api.user.createUser.useMutation({
    onError(error) {
      toast.error("Failed to create user. Please try again.");
    },
    async onSuccess() {
      toast.success("User created successfully.");
      // Invalidate and refetch queries as necessary
    },
  });
  ```

- **Error Handling**: Properly handle errors both on the server and client sides. Ensure that your API communicates clear error messages and codes that the frontend can use to inform users about what went wrong.

---

### Using Endpoints

Our API is structured around several key resources: bikes, reservations, and users. Below is an overview of the endpoints available for each resource, including required inputs and expected outputs.

#### Bikes

- **Create Bike** (`createBike`)
  - **Type**: Mutation
  - **Auth Required**: Yes (Manager)
  - **Description**: Adds a new bike to the system.
  - **Input**: `addNewBikeSchema` (includes `name`, `model`, `color`, `location`)
  - **Usage Example**:
    ```javascript
    const { mutateAsync: createBike } = api.bike.createBike.useMutation();
    ```

- **Get All Bikes** (`getAllBikes`)
  - **Type**: Query
  - **Auth Required**: Yes (Manager)
  - **Description**: Retrieves a list of all bikes.
  
- **Get Available Bikes** (`getAvailableBikes`)
  - **Type**: Query
  - **Auth Required**: Yes
  - **Description**: Fetches all bikes marked as available.

- **Get Bike** (`getBike`)
  - **Type**: Query
  - **Auth Required**: Yes
  - **Description**: Retrieves details for a specific bike.
  - **Input**: `z.object({ id: z.string() })`

- **Update Bike** (`updateBike`)
  - **Type**: Mutation
  - **Auth Required**: Yes (Manager)
  - **Description**: Updates details of an existing bike.
  - **Input**: `updateBikeSchema` (includes `id`, `name`, `model`, `color`, `location`, `available`)

- **Delete Bike** (`deleteBike`)
  - **Type**: Mutation
  - **Auth Required**: Yes (Manager)
  - **Description**: Removes a bike from the system.
  - **Input**: `z.object({ id: z.string() })`

#### Reservations

- **Create Reservation** (`createReservation`)
  - **Type**: Mutation
  - **Auth Required**: Yes (User)
  - **Description**: Allows a user to reserve a bike.
  - **Input**: Includes `startDate`, `endDate`, `bikeId`, `reservedById`

- **Get User Reservations** (`getUserReservations`)
  - **Type**: Query
  - **Auth Required**: Yes
  - **Description**: Retrieves all reservations made by the current user.

- **Cancel Reservation** (`cancelReservation`)
  - **Type**: Mutation
  - **Auth Required**: Yes
  - **Description**: Cancels a specific reservation.
  - **Input**: `z.object({ id: z.string() })`

#### Users

- **Register** (`register`)
  - **Type**: Mutation
  - **Auth Required**: No
  - **Description**: Registers a new user.
  - **Input**: `userAuthRegisterSchema` (includes `name`, `email`, `password`)

- **Get All Users** (`getAll`)
  - **Type**: Query
  - **Auth Required**: Yes (Manager)
  - **Description**: Retrieves a list of all users.

#### Best Practices

- **Mutations Handling**: Always implement `onSuccess` and `onError` callbacks for mutations to manage the UI feedback appropriately. This ensures a good user experience by providing immediate feedback on the action's outcome.

  **Example**:
  ```javascript
  const { mutateAsync: deleteBike } = api.bike.deleteBike.useMutation({
    onError(error) {
      toast.error("Something went wrong. Your bike was not deleted. Please try again.");
    },
    async onSuccess() {
      toast.success("Bike deleted successfully.");
      // Invalidate and refetch query to update UI
    },
  });
  ```

- **Queries Handling**: Leverage the TRPC's query hooks to fetch data efficiently. Handle loading states and errors to provide feedback to the user.

  **Example**:
  ```javascript
  const { data: users, isLoading, isError } = api.user.getAll.useQuery();
  if (isLoading) return <Spinner />;
  if (isError) return <p>Failed to load users.</p>;

---

## Authentication

### Registration Process

The React Bike Rentals application offers a straightforward registration process for new users and users manually added by managers through the `/auth/register` endpoint. This endpoint plays a crucial role in onboarding new users to the system, ensuring they have the necessary access privileges from the outset.

#### Endpoint Details

- **URL**: `/auth/register`
- **Method**: POST
- **Body Requirements**:
  - `name`: Full name of the user.
  - `email`: Email address of the user; serves as a unique identifier.
  - `password`: Password for the account.

#### For New Users

New users can register by providing their name, email, and password. Upon successful registration, they're granted user-level access to the system, allowing them to browse and reserve bikes, among other user-specific functionalities.

#### For Users Added by Managers

Managers have the capability to pre-register users by adding their email addresses to the system. These users then complete their registration through the `/auth/register` endpoint by setting their name and password. This method respects the privileges assigned by the manager, ensuring the user inherits the correct access level upon completing their registration.

### Integration with NextAuth.js

The React Bike Rentals project utilizes NextAuth.js with the credentials provider for handling authentication. This approach enables secure and flexible user authentication workflows, including the registration process.

To implement registration functionality in your components, you'll interact with NextAuth.js's API, specifically leveraging the credentials provider for custom user authentication logic. For detailed guidance on using the credentials provider and setting up authentication flows with NextAuth.js, refer to the [NextAuth.js Documentation](https://next-auth.js.org/providers/credentials).

### Best Practices

When handling registration and authentication:

- **Validate Input Data**: Ensure the provided name, email, and password meet your application's requirements for format and strength.
- **Secure Password Handling**: Use secure practices for password storage, such as hashing with a reliable cryptographic algorithm.
- **Error Feedback**: Provide clear error messages for registration failures, such as already used email addresses, without compromising security.
- **Session Management**: Upon successful registration, initiate a session for the user, leveraging NextAuth.js's session management capabilities to keep the user logged in.

