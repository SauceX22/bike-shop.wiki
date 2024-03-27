# Getting Started with Bike Shop

Welcome to the Bike Shop project! This guide will walk you through the steps needed to get the project up and running on your local machine. Whether you're a contributor or just exploring, we're glad to have you here.

## [Installation](https://github.com/SauceX22/bike-shop/wiki/Getting-Started#installation)

To install the project, you'll need to have Node.js and npm (Node Package Manager) installed on your computer. If you haven't already, visit [Node.js's website](https://nodejs.org/) to download and install them.

1. **Clone the Repository**

   Open a terminal and run the following command to clone the Bike Shop repository:

   ```
   git clone https://github.com/SauceX22/bike-shop.git
   ```

2. **Navigate to the Project Directory**

   After cloning, move into the bike-shop directory:

   ```
   cd bike-shop
   ```

3. **Install Dependencies**

   Inside the project directory, install the project's dependencies by running:

   ```
   npm install
   ```

## [Environment Setup](https://github.com/SauceX22/bike-shop/wiki/Getting-Started#environment-setup)

Before you can successfully run the Bike Shop application, you'll need to set up the necessary environment variables.

Create a `.env.local` file in the root of your project directory. Here, you'll specify the values for the environment variables required by the application:

- `DATABASE_URL`: The URL to your PostgreSQL database.
- `NODE_ENV`: The environment where the app is running. Use `development` for local development.
- `NEXTAUTH_SECRET`: A secret key used by NextAuth for authentication. Generate a secure one for production.
- `NEXTAUTH_URL`: The full URL of your site. Locally, this will be `http://localhost:3000`.
- `NEXT_PUBLIC_APP_URL`: The public-facing URL of your application. For local development, this is also `http://localhost:3000`.

For detailed instructions on how to generate and configure these values, refer to the [Environment Variables section](https://github.com/SauceX22/bike-shop/wiki/Getting-Started#environment-setup) of this guide.

## [Running Locally](https://github.com/SauceX22/bike-shop/wiki/Getting-Started#running-locally)

Once you've installed the project dependencies and set up the environment variables, you're ready to run the application on your local machine.

1. **Start the Development Server**

   Run the following command to start the development server:

   ```
   npm run dev
   ```

2. **Access the Application**

   Open your web browser and navigate to [http://localhost:3000](http://localhost:3000) to view the application.

Congratulations! 🎉 You've now set up the Bike Shop project on your local machine. Explore the application, and when you're ready, consider contributing to the project. For more details on how to contribute, please see the [Contributing section](https://github.com/SauceX22/bike-shop/wiki/Contributing).
