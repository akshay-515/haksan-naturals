# Haksan Naturals

A full-stack e-commerce application for Haksan Naturals, built with **React, TypeScript, Java, Spring Boot, and PostgreSQL**.

The platform allows customers to browse natural fruit, vegetable, leaf, and spice powders, manage their shopping cart, authenticate, place orders, and make online payments. Administrators can manage products, monitor orders, and oversee store operations through a dedicated admin portal.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Authentication and Security](#authentication-and-security)
- [Payment Integration](#payment-integration)
- [Product Image Storage](#product-image-storage)
- [Database and Migrations](#database-and-migrations)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Development and Deployment](#development-and-deployment)
- [Future Improvements](#future-improvements)

---

## Overview

Haksan Naturals is designed as a production-oriented e-commerce application using a **modular monolith architecture**.

The application consists of two main parts:

- **Customer Storefront:** A responsive shopping experience where visitors can browse products, manage their cart, authenticate, and complete purchases.
- **Admin Portal:** A separate, protected interface for managing products, viewing orders, updating order statuses, and monitoring dashboard information.

The Spring Boot backend acts as the source of truth for authentication, authorization, business logic, payment verification, and data persistence.

The React frontend communicates with the backend through REST APIs.

## Features

### Customer Features

- Browse products without authentication.
- View product listings and individual product details.
- Search and explore product categories.
- Add products to the shopping cart.
- Update product quantities and remove cart items.
- Maintain a shopping cart for guest users.
- Authenticate during checkout.
- Sign in using Google OAuth 2.0 / OpenID Connect.
- Authenticate using email OTP.
- Manage delivery addresses.
- Place orders.
- Complete payments through Razorpay.
- View order history.
- View individual order details.

### Admin Features

- Dedicated admin login.
- Role-based access protection.
- Admin dashboard with key business metrics.
- View total orders, pending orders, undelivered orders, and revenue.
- View and manage products.
- Add new products with image uploads.
- Edit existing product information.
- Manage product pricing, discounts, categories, and stock.
- Activate and deactivate products.
- Search and filter products.
- View customer orders.
- Filter and search orders.
- Update order statuses.
- Responsive admin interface.

### Application Features

- RESTful API architecture.
- JWT-based authentication.
- Spring Security authorization.
- PostgreSQL persistence.
- Flyway database migrations.
- Product image storage abstraction.
- Razorpay payment integration.
- Responsive React frontend.
- TypeScript-based frontend development.
- Centralized API communication using Axios.
- Loading, validation, and error-handling states.

---

## Technology Stack

| Layer              | Technology                                        |
| ------------------ | ------------------------------------------------- |
| Frontend           | React                                             |
| Language           | TypeScript                                        |
| Build Tool         | Vite                                              |
| Styling            | Tailwind CSS                                      |
| Routing            | React Router                                      |
| HTTP Client        | Axios                                             |
| Icons              | Lucide React                                      |
| Backend            | Java 21                                           |
| Framework          | Spring Boot                                       |
| API                | REST                                              |
| Security           | Spring Security                                   |
| Authentication     | JWT, Google OIDC, Email OTP                       |
| Password Hashing   | BCrypt                                            |
| Database           | PostgreSQL                                        |
| Database Migration | Flyway                                            |
| ORM                | Spring Data JPA / Hibernate                       |
| Object Storage     | Supabase Storage, MinIO, Amazon S3 implementation |
| Payment Gateway    | Razorpay                                          |
| API Documentation  | Swagger / OpenAPI                                 |
| Version Control    | Git and GitHub                                    |
| Containerization   | Docker                                            |

---

## Architecture

The application follows a **modular monolith architecture** with a layered backend structure.

```text
                         HAKSAN NATURALS
                                |
                  +-------------+-------------+
                  |                           |
             CUSTOMER STORE               ADMIN PORTAL
                  |                           |
                  +-------------+-------------+
                                |
                         React + TypeScript
                                |
                           Axios / REST
                                |
                         Spring Boot API
                                |
          +---------------------+---------------------+
          |                     |                     |
       Security              Services             Controllers
          |                     |                     |
          +---------------------+---------------------+
                                |
                         Repositories
                                |
                         PostgreSQL
                                |
                    +-----------+-----------+
                    |                       |
                User Data              Commerce Data
                    |
              External Services
                    |
       +------------+------------+------------+
       |            |            |            |
    Google       Email        Razorpay     Object
     OIDC         OTP         Payments     Storage
```

### Backend Responsibilities

The backend is responsible for:

- Authentication and authorization.
- Customer and administrator operations.
- Product and inventory management.
- Cart operations.
- Address management.
- Order creation and management.
- Payment order creation and verification.
- Database transactions and persistence.
- Product image upload and storage integration.

### Frontend Responsibilities

The frontend is responsible for:

- Customer and admin user interfaces.
- Navigation and routing.
- Form handling and validation.
- Managing client-side authentication state.
- Shopping cart presentation.
- API integration.
- Displaying product images using backend-provided image URLs.
- Handling loading, success, and error states.

Business rules and security-sensitive operations remain on the backend.

---

## Project Structure

The repository contains two independently developed applications.

```text
haksan-naturals/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/haksannaturals/ecommerce/
│   │   │   │   ├── config/
│   │   │   │   ├── controller/
│   │   │   │   ├── dto/
│   │   │   │   ├── entity/
│   │   │   │   ├── repository/
│   │   │   │   ├── security/
│   │   │   │   │   └── otp/
│   │   │   │   ├── service/
│   │   │   │   ├── storage/
│   │   │   │   └── swagger/
│   │   │   │
│   │   │   └── resources/
│   │   │       ├── db/migration/
│   │   │       ├── application.properties
│   │   │       └── application-local.properties
│   │   │
│   │   └── test/
│   │
│   ├── Dockerfile
│   ├── pom.xml
│   └── mvnw
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── admin/
│   │   │   ├── auth/
│   │   │   ├── layout/
│   │   │   └── product/
│   │   ├── context/
│   │   ├── pages/
│   │   │   ├── customer/
│   │   │   └── public/
│   │   ├── routes/
│   │   ├── types/
│   │   └── utils/
│   │
│   ├── package.json
│   └── vite.config.ts
│
└── README.md
```

### Backend Package Responsibilities

| Package        | Responsibility                                                 |
| -------------- | -------------------------------------------------------------- |
| `config`       | Application configuration and integrations                     |
| `controller`   | REST API endpoints                                             |
| `dto`          | Request and response objects                                   |
| `entity`       | JPA database entities                                          |
| `repository`   | Database access using Spring Data JPA                          |
| `security`     | JWT, authentication, authorization, and security configuration |
| `security/otp` | Email OTP functionality                                        |
| `service`      | Business logic                                                 |
| `storage`      | Product image storage implementations                          |
| `swagger`      | OpenAPI documentation configuration                            |

### Frontend Package Responsibilities

| Package             | Responsibility                               |
| ------------------- | -------------------------------------------- |
| `api`               | Axios client and API integration             |
| `assets`            | Images, logos, and static assets             |
| `components`        | Reusable UI components                       |
| `components/admin`  | Admin dashboard, products, orders, and login |
| `components/auth`   | Authentication components                    |
| `components/layout` | Navbar, footer, and layouts                  |
| `context`           | Shared authentication and cart state         |
| `pages/customer`    | Customer account, cart, checkout, and orders |
| `pages/public`      | Homepage, product pages, and login           |
| `routes`            | Application routing and protected routes     |
| `types`             | TypeScript interfaces and domain types       |
| `utils`             | Shared utilities and Razorpay integration    |

---

## Authentication and Security

The application uses Spring Security with JWT-based authentication.

### Customer Authentication

Customers can authenticate using:

1. Email OTP authentication.
2. Google Sign-In using OpenID Connect.

After successful authentication, the backend issues an application JWT.

### Admin Authentication

Administrators authenticate using email and password.

Passwords are secured using BCrypt hashing.

### Authorization

The application uses role-based authorization.

| Role       | Access                              |
| ---------- | ----------------------------------- |
| `CUSTOMER` | Customer-facing operations          |
| `ADMIN`    | Protected administrative operations |

Protected backend endpoints enforce authorization independently of frontend route protection.

The frontend also uses protected routes to prevent unauthorized navigation to customer and admin pages.

---

## Payment Integration

The application integrates **Razorpay** for online payments.

The payment flow is designed around backend verification.

```text
Customer Checkout
       |
       v
Create Order Request
       |
       v
Spring Boot Backend
       |
       v
Create Razorpay Order
       |
       v
Return Payment Details
       |
       v
Razorpay Checkout
       |
       v
Customer Completes Payment
       |
       v
Frontend Sends Payment Details
       |
       v
Backend Verifies Signature
       |
       v
Update Payment Status
       |
       v
Payment Result
```

### Payment Security

- Razorpay order creation is handled by the backend.
- Payment signature verification is performed by the backend.
- Secret credentials are not exposed in frontend code.
- Payment status is managed by the backend.

The integration can be tested using Razorpay test credentials before production configuration.

---

## Product Image Storage

The application uses an abstraction-based image storage design.

The backend defines a common `ImageStorageService` interface with different storage implementations.

### Storage Implementations

| Storage Provider | Purpose                            | Status                                                  |
| ---------------- | ---------------------------------- | ------------------------------------------------------- |
| Supabase Storage | Current development image storage  | In use                                                  |
| MinIO            | Local development and testing      | Available                                               |
| Amazon S3        | Intended production object storage | Implementation available; production deployment pending |

### Storage Architecture

```text
             React Frontend
                   |
                   | Select Product Image
                   v
             Spring Boot API
                   |
                   v
          ImageStorageService
                   |
          +--------+--------+
          |        |        |
          v        v        v
       MinIO   Supabase    Amazon S3
       Local    Current    Planned
               Storage    Production
```

The frontend does not need to know which storage provider is being used.

It receives an image URL from the backend and uses that URL to display the product image.

### Why This Design?

The storage abstraction keeps provider-specific logic inside the backend.

Moving from Supabase Storage or MinIO to Amazon S3 should primarily involve storage configuration and implementation selection rather than changes throughout the frontend or product business logic.

---

## Database and Migrations

The application uses PostgreSQL for persistent data storage.

Flyway manages database schema changes through versioned SQL migration scripts.

Current migration files:

```text
db/migration/
│
├── V1__create_users_table.sql
├── V2__create_products_table.sql
├── V3__create_addresses_table.sql
├── V4__create_carts_table.sql
├── V5__create_cart_items_table.sql
├── V6__create_orders_table.sql
├── V7__create_order_items_table.sql
├── V8__create_payments_table.sql
├── V9__add_razorpay_order_id_to_payments.sql
├── V10__create_oauth_login_codes_table.sql
├── V11__add_discounted_price_to_products.sql
└── V12__add_original_price_to_order_items.sql
```

Flyway applies migrations in version order and maintains a migration history, helping keep database schema changes consistent across environments.

---

## Getting Started

### Prerequisites

Install the following before running the application:

- Java 21
- Maven (or use the included Maven Wrapper)
- Node.js and npm
- PostgreSQL database access
- Git

Additional services may be required depending on the features being tested:

- Google OAuth credentials
- Razorpay test credentials
- Email OTP provider configuration
- Supabase Storage or a local MinIO instance

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/haksan-naturals.git

cd haksan-naturals
```

Replace `YOUR_USERNAME` with the actual GitHub account or organization that hosts the repository.

### Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Configure the database connection and required application credentials in your local configuration.

Make sure the PostgreSQL database is available and the required credentials are configured.

Run the backend:

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

The backend runs on:

```text
http://localhost:8080
```

Flyway applies pending database migrations during application startup when configured.

### Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://localhost:8080
```

Start the development server:

```bash
npm run dev
```

Vite will display the local frontend URL in the terminal.

Open that URL in your browser.

---

## Environment Configuration

Environment-specific configuration must remain outside the committed source code.

### Frontend

Example `.env.example`:

```env
VITE_API_URL=http://localhost:8080
```

Vite exposes variables prefixed with `VITE_` to browser-side code. Only public configuration values should be placed there.

### Backend

The backend requires environment-specific configuration for the services being used.

Depending on the active configuration, this includes:

- PostgreSQL connection details.
- JWT signing configuration.
- Google OAuth client configuration.
- Email OTP delivery configuration.
- Razorpay API credentials.
- Object storage configuration.
- Active storage provider selection.

Keep local and production configuration in their respective untracked configuration files or secure environment variables.

**Never commit:**

- Database passwords.
- JWT signing secrets.
- Google OAuth client secrets.
- Razorpay secret keys.
- Email provider credentials.
- AWS access keys and secret keys.

---

## API Documentation

The backend uses Swagger / OpenAPI for API documentation.

Once the backend is running, the Swagger UI is typically available at:

```text
http://localhost:8080/swagger-ui/index.html
```

The exact URL depends on the OpenAPI configuration.

Swagger provides an interface to explore and test the backend REST endpoints.

---

## Development and Deployment

### Current Development Setup

| Component           | Current Setup       |
| ------------------- | ------------------- |
| Frontend            | React + Vite        |
| Backend             | Spring Boot         |
| Database            | Supabase PostgreSQL |
| Image Storage       | Supabase Storage    |
| Local Image Testing | MinIO               |
| Payment Gateway     | Razorpay Test Mode  |
| Version Control     | Git + GitHub        |

### Planned Production Architecture

The intended production infrastructure is:

| Component        | Planned Technology        |
| ---------------- | ------------------------- |
| Frontend         | React production build    |
| Backend          | Spring Boot               |
| Database         | Amazon RDS for PostgreSQL |
| Image Storage    | Amazon S3                 |
| Payment Gateway  | Razorpay Live Mode        |
| Authentication   | Google OIDC and Email OTP |
| Containerization | Docker                    |

The production infrastructure is a planned target, not a claim that the application is currently deployed on AWS.

### Deployment Considerations

Before production deployment:

- Configure production database credentials securely.
- Configure the production object storage provider.
- Configure Google OAuth redirect URLs.
- Configure the production email delivery service.
- Switch Razorpay from test mode to live mode.
- Configure HTTPS.
- Restrict CORS to trusted frontend origins.
- Review database backup and recovery procedures.
- Configure application logging and monitoring.
- Verify all secrets are supplied through secure environment configuration.

---

## Future Improvements

Potential enhancements beyond the current application scope:

- Production deployment on AWS.
- Amazon RDS and Amazon S3 integration.
- Automated CI/CD pipeline.
- Centralized logging and monitoring.
- Automated backend and frontend testing.
- Email order notifications.
- Advanced inventory management.
- Order tracking integration.
- Product reviews and ratings.
- Wishlist functionality.
- Coupon and discount management.
- Caching where justified by application requirements.

---

## Project Status

The project has a substantial backend and customer/admin frontend implementation.

Core areas include:

- Customer and admin authentication.
- Product catalog and management.
- Shopping cart.
- Address management.
- Order processing.
- Razorpay payment integration.
- Product image upload and storage abstraction.
- Admin dashboard and order management.
- Responsive frontend.

Production deployment, AWS infrastructure configuration, and final end-to-end production verification remain separate deployment activities.

---

## License

This project is currently maintained as a private development project. Add an appropriate license if it is intended to be distributed publicly.

---

**Haksan Naturals**

*Pure Goodness, Naturally.# Haksan Naturals  A full-stack e-commerce application for Haksan Naturals, built with \*\*React, TypeScript, Java, Spring Boot, and PostgreSQL\*\*.  The platform allows customers to browse natural fruit, vegetable, leaf, and spice powders, manage their shopping cart, authenticate, place orders, and make online payments. Administrators can manage products, monitor orders, and oversee store operations through a dedicated admin portal.  ---  ## Table of Contents  - [Overview]\(#overview) - [Features]\(#features) - [Technology Stack]\(#technology-stack) - [Architecture]\(#architecture) - [Project Structure]\(#project-structure) - [Authentication and Security]\(#authentication-and-security) - [Payment Integration]\(#payment-integration) - [Product Image Storage]\(#product-image-storage) - [Database and Migrations]\(#database-and-migrations) - [Getting Started]\(#getting-started) - [Environment Configuration]\(#environment-configuration) - [Running the Application]\(#running-the-application) - [API Documentation]\(#api-documentation) - [Development and Deployment]\(#development-and-deployment) - [Future Improvements]\(#future-improvements)  ---  ## Overview  Haksan Naturals is designed as a production-oriented e-commerce application using a \*\*modular monolith architecture\*\*.  The application consists of two main parts:  - \*\*Customer Storefront:\*\* A responsive shopping experience where visitors can browse products, manage their cart, authenticate, and complete purchases. - \*\*Admin Portal:\*\* A separate, protected interface for managing products, viewing orders, updating order statuses, and monitoring dashboard information.  The Spring Boot backend acts as the source of truth for authentication, authorization, business logic, payment verification, and data persistence.  The React frontend communicates with the backend through REST APIs.  ## Features  ### Customer Features  - Browse products without authentication. - View product listings and individual product details. - Search and explore product categories. - Add products to the shopping cart. - Update product quantities and remove cart items. - Maintain a shopping cart for guest users. - Authenticate during checkout. - Sign in using Google OAuth 2.0 / OpenID Connect. - Authenticate using email OTP. - Manage delivery addresses. - Place orders. - Complete payments through Razorpay. - View order history. - View individual order details.  ### Admin Features  - Dedicated admin login. - Role-based access protection. - Admin dashboard with key business metrics. - View total orders, pending orders, undelivered orders, and revenue. - View and manage products. - Add new products with image uploads. - Edit existing product information. - Manage product pricing, discounts, categories, and stock. - Activate and deactivate products. - Search and filter products. - View customer orders. - Filter and search orders. - Update order statuses. - Responsive admin interface.  ### Application Features  - RESTful API architecture. - JWT-based authentication. - Spring Security authorization. - PostgreSQL persistence. - Flyway database migrations. - Product image storage abstraction. - Razorpay payment integration. - Responsive&#x20;*
