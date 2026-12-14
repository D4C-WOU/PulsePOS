# PulsePOS 🍽️

**A restaurant Point of Sale (POS) and operations management platform.**

PulsePOS is a full-stack application designed to support restaurant operations through a centralized POS interface, order management, kitchen workflows, employee management, payments, and operational reporting.

Developed collaboratively for the **Odoo Hackathon 2026**.

> **Project status:** The backend has been deployed. The frontend is not currently deployed. This repository contains both applications.

## Overview

PulsePOS is designed around two connected components:

- **Frontend:** A React application for restaurant staff to interact with POS and operational workflows.
- **Backend:** A Node.js and Express API backed by MySQL, with JWT-based authentication and Socket.IO support for real-time communication.

## Features

The backend is organized into the following functional areas:

- **Authentication** — login and JWT-based authentication.
- **Product management** — product and menu operations.
- **Category management** — menu category operations.
- **Order management** — order creation and lifecycle operations.
- **Payment handling** — payment-related endpoints.
- **Kitchen workflow** — kitchen order management.
- **Table management** — restaurant table operations.
- **Employee management** — employee-related operations.
- **Customer management** — customer records.
- **Dashboard and reports** — operational data and reporting endpoints.
- **Real-time communication** — Socket.IO integration.

## My Contribution

This was a team project, and my primary responsibility was the backend engineering.

My contributions included:

- Designing the backend structure and relational database schema.
- Implementing REST API routes and controller logic.
- Working on authentication using JWT and password hashing.
- Implementing role-based authorization middleware.
- Building backend workflows for orders, products, payments, and restaurant operations.
- Working on Socket.IO integration for real-time communication.
- Handling backend deployment and frontend-backend integration.

The frontend was developed by teammates. This distinction is intentional: the project is collaborative, while the contributions listed above describe my individual work.

## Architecture

~~~text
                 React + Vite
                (Frontend UI)
                      |
                      | HTTP / REST
                      |
                      v
              Node.js + Express
                 (Backend API)
                      |
             +--------+--------+
             |                 |
             v                 v
         MySQL DB          Socket.IO
             |                 |
             v                 v
       Persistent Data    Real-time Events
~~~

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| Real-time | Socket.IO |
| Backend utilities | dotenv, CORS, Morgan, express-validator |
| Development | npm, Nodemon, Git |

## Repository Structure

~~~text
PulsePOS/
│
├── backend/
│   ├── database/
│   │   ├── schema.sql
│   │   └── seed.sql
│   │
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── services/
│   │   └── server.js
│   │
│   ├── package.json
│   └── .gitignore
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
~~~

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MySQL 8 or a compatible MySQL server
- Git

### 1. Clone the repository

~~~bash
git clone https://github.com/D4C-WOU/PulsePOS.git
cd PulsePOS
~~~

### 2. Configure the database

Start your MySQL server and execute the database schema:

~~~bash
mysql -u root -p < backend/database/schema.sql
~~~

Optionally, insert the sample products:

~~~bash
mysql -u root -p < backend/database/seed.sql
~~~

The current schema script creates the `pulsepos` database and its initial users, products, orders, order-items, and payments tables.

### 3. Configure the backend

~~~bash
cd backend
npm install
~~~

Create a `.env` file inside the `backend` directory:

~~~env
PORT=5000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=pulsepos

JWT_SECRET=replace_with_a_long_random_secret
~~~

Use your own database credentials and a securely generated JWT secret. Never commit this file.

Start the backend in development mode:

~~~bash
npm run dev
~~~

Or start it normally:

~~~bash
npm start
~~~

The API uses port `5000` by default.

### 4. Configure the frontend

Open another terminal:

~~~bash
cd frontend
npm install
npm run dev
~~~

Vite starts the frontend development server. Configure its API base URL to point to your running backend, using the configuration expected by the frontend source.

## API Modules

The backend currently registers the following route groups:

| Module | Base route |
|---|---|
| Authentication | `/api` |
| Products | `/api/products` |
| Orders | `/api` |
| Payments | `/api` |
| Dashboard | `/api` |
| Categories | `/api/categories` |
| Kitchen | `/api/kitchen` |
| Tables | `/api/tables` |
| Customers | `/api/customers` |
| Employees | `/api/employees` |
| Receipts | `/api/receipts` |
| Reports | `/api/reports` |

For exact endpoint paths and request/response formats, refer to the route files under `backend/src/routes/`.

## Security

- Keep database credentials and JWT secrets in environment variables.
- Do not commit `.env` files or private API credentials.
- Use a unique, strong JWT secret in every environment.
- Rotate credentials if they have ever been exposed in repository history.

## Project Background

PulsePOS was developed as a collaborative software project during the Odoo Hackathon 2026. It provided an opportunity to work on backend architecture, relational database design, API development, authentication, and real-time application workflows in a team environment.

---

**Repository:** [D4C-WOU/PulsePOS](https://github.com/D4C-WOU/PulsePOS)

**Maintained by:** The PulsePOS project team
