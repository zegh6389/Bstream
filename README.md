# Financial Management Application

This is a comprehensive, production-ready web application for financial management. It allows users to track their income and expenses, manage businesses and categories, and view detailed analytics. The application is built with a modern tech stack and includes advanced features like real-time updates, two-factor authentication, and audit logging.

## Features

*   **User Authentication**: Secure user registration and login with email/password and OAuth (Google, GitHub). Includes two-factor authentication (2FA) for enhanced security.
*   **Transaction Management**: Create, edit, and delete income and expense transactions.
*   **Business & Category Management**: Organize transactions by creating and managing businesses and categories.
*   **Financial Analytics**: (Coming Soon) Visualize financial data with interactive charts and dashboards.
*   **Real-time Updates**: Real-time communication between the client and server using WebSockets (Socket.IO).
*   **Audit Logging**: Keeps a record of important user actions for security and compliance.
*   **File Attachments**: (Coming Soon) Attach receipts or other documents to transactions.
*   **Responsive Design**: A modern, responsive UI that works on all devices.

## Tech Stack

*   **Core Framework**: Next.js 15 (with App Router), React 19, TypeScript 5
*   **Styling**: Tailwind CSS 4, shadcn/ui, Lucide React, Framer Motion
*   **State Management & Data Fetching**: Zustand, TanStack Query, Axios
*   **Database & ORM**: Prisma, SQLite (for development), PostgreSQL (for production)
*   **Authentication**: NextAuth.js
*   **Real-time Communication**: Socket.IO
*   **Testing**: Vitest, React Testing Library
*   **Deployment**: AWS (S3, RDS, ElastiCache), Docker

## Getting Started

Follow these instructions to get the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   [Node.js](https://nodejs.org/en/) (v18 or later)
*   [npm](https://www.npmjs.com/)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env` file in the root of the project by copying the example file:
    ```bash
    cp .env.example .env
    ```
    Update the `.env` file with your own credentials for the following services:
    *   `NEXTAUTH_SECRET`: A secret key for NextAuth. You can generate one with `openssl rand -hex 32`.
    *   `DATABASE_URL`: The connection string for your database. For local development, you can leave it as `"file:./custom.db"`.
    *   `GOOGLE_CLIENT_ID` & `GOOGLE_CLIENT_SECRET`: Your Google OAuth credentials.
    *   `GITHUB_ID` & `GITHUB_SECRET`: Your GitHub OAuth credentials.
    *   `SMTP_*`: Your SMTP server details for sending emails (e.g., for password resets).

4.  **Set up the database:**
    Run the following command to create the database schema:
    ```bash
    npm run db:push
    ```

5.  **Start the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:3000`.

## Project Structure

```
.
├── aws/                  # AWS CloudFormation templates and scripts
├── prisma/               # Prisma schema and migration files
├── public/               # Static assets
├── scripts/              # Various utility and deployment scripts
├── src/
│   ├── app/              # Next.js App Router pages and API routes
│   ├── components/       # Reusable React components
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Core application logic, utilities, and configurations
│   └── types/            # TypeScript type definitions
├── __tests__/            # Vitest test files
├── .env.example          # Example environment variables
├── next.config.ts        # Next.js configuration
├── package.json          # Project dependencies and scripts
└── server.ts             # Custom server for Socket.IO integration
```

## Available Scripts

*   `npm run dev`: Starts the development server with hot-reloading.
*   `npm run build`: Builds the application for production.
*   `npm run start`: Starts the production server.
*   `npm run lint`: Lints the codebase using Next.js's built-in ESLint configuration.
*   `npm run test`: Runs the test suite using Vitest.
*   `npm run db:push`: Pushes the Prisma schema to the database.
*   `npm run db:migrate`: Creates a new database migration.
*   `npm run aws:deploy`: Deploys the application to AWS (requires PowerShell).

## Testing

This project uses [Vitest](https://vitest.dev/) for unit and integration testing. To run the tests, use the following command:

```bash
npm run test
```

## Deployment

The application is configured for deployment to AWS. The `aws/` directory contains CloudFormation templates for setting up the necessary infrastructure, and the `scripts/` directory contains deployment scripts. See the `AWS_DEPLOYMENT_CHECKLIST.md` and `AWS_SETUP_GUIDE.md` files for more details.
