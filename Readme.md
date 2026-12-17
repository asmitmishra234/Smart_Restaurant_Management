# RestoFlow -- Smart Restaurant Management System

```{=html}
<p align="center">
```
`<strong>`{=html}A real-time restaurant management and QR-based food
ordering platform.`</strong>`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<a href="https://smart-restaurant-management-1.onrender.com">`{=html}Live
Frontend`</a>`{=html} ·
`<a href="https://smart-restaurant-management-he75.onrender.com">`{=html}Backend`</a>`{=html}
```{=html}
</p>
```
## Overview

**RestoFlow** is a full-stack restaurant management system designed to
simplify restaurant operations. Customers can place orders through
QR-based menus, while restaurant staff can manage orders, kitchen
workflows, waiter requests, billing, and payments through dedicated
interfaces.

The application uses real-time communication to keep order information
synchronized across the restaurant.

## Live Demo

-   **Frontend:** https://smart-restaurant-management-1.onrender.com
-   **Backend:** https://smart-restaurant-management-he75.onrender.com

> The backend URL is the deployed server endpoint. API routes may
> require their respective paths; opening the base URL alone may not
> display an application page.

## Key Features

-   **QR-based ordering:** Customers can scan a restaurant/table QR code
    and place food orders.
-   **Admin dashboard:** Manage restaurant operations and monitor
    orders.
-   **Kitchen dashboard:** Receive and track orders sent to the kitchen.
-   **Real-time order updates:** Socket.IO keeps order status
    synchronized.
-   **Waiter call system:** Customers can request assistance from
    restaurant staff.
-   **Preparation-time handling:** Orders support preparation-time
    tracking.
-   **Billing and payments:** Support for online and cash payment
    workflows.
-   **Razorpay integration:** Online payment processing.
-   **GST option:** Billing supports an optional 12% GST calculation.

## Technology Stack

  Area                      Technologies
  ------------------------- ----------------------------
  Frontend                  React.js, Vite
  Styling                   Tailwind CSS
  Backend                   Node.js, Express.js
  Database                  MongoDB, Mongoose
  Authentication            JWT with HTTP-only cookies
  Real-time communication   Socket.IO
  Payments                  Razorpay
  State management          Redux Toolkit
  Deployment                Render

## Application Flow

1.  A customer scans the QR code for their table.
2.  The customer views the menu and places an order.
3.  The order is sent to the restaurant system and kitchen dashboard.
4.  Staff update the order status as it is prepared.
5.  The customer and restaurant interfaces receive real-time updates.
6.  The restaurant completes billing and accepts cash or online payment.
7.  Customers can request a waiter when assistance is needed.

## Getting Started

### Prerequisites

Install the following before running the project:

-   Node.js (LTS recommended)
-   npm
-   MongoDB connection (local MongoDB or MongoDB Atlas)
-   Git

### 1. Clone the repository

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_FOLDER>
```

### 2. Install backend dependencies

``` bash
cd backend
npm install
```

Create a `.env` file in the backend directory. Add the variable names
expected by your backend configuration. A typical setup may look like
this:

``` env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
FRONTEND_URL=http://localhost:5173
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

> Environment variable names must match the names read by your backend
> code. If your project uses different names, keep the names from your
> existing configuration. Never commit real secrets or `.env` files to
> GitHub.

Start the backend using the script defined in its `package.json`,
commonly:

``` bash
npm run dev
```

### 3. Install frontend dependencies

Open a second terminal:

``` bash
cd frontend
npm install
```

Create a `.env` file in the frontend directory:

``` env
VITE_API_BASE_URL=http://localhost:3000/api
```

For production, set `VITE_API_BASE_URL` to the deployed API base URL
used by your frontend.

Start the frontend:

``` bash
npm run dev
```

Open the local URL shown in your terminal (Vite commonly uses
`http://localhost:5173`).

> If your repository uses different folder names or npm scripts, use the
> structure and scripts defined in your project.

## Environment Variables

  -----------------------------------------------------------------------
  Variable                            Purpose
  ----------------------------------- -----------------------------------
  `PORT`                              Backend server port

  `MONGO_URI`                         MongoDB connection string

  `JWT_SECRET`                        Secret used to sign JWTs (use your
                                      actual configured variable name)

  `FRONTEND_URL`                      Frontend origin allowed by the
                                      backend

  `RAZORPAY_KEY_ID`                   Razorpay key ID

  `RAZORPAY_KEY_SECRET`               Razorpay key secret

  `VITE_API_BASE_URL`                 Frontend API base URL
  -----------------------------------------------------------------------

Keep credentials private. Use environment variables in your hosting
provider rather than putting production secrets in source code.

## Screenshots

Add screenshots of the main application screens here.

Suggested screenshots: - Customer QR menu and ordering page - Admin
dashboard - Kitchen order dashboard - Order tracking interface - Billing
and payment screen

Example:

``` md
![Admin Dashboard](./screenshots/admin-dashboard.png)
```

## Project Structure

The exact structure may differ in your repository. A typical full-stack
layout is:

``` text
RestoFlow/
├── frontend/
│   ├── src/
│   └── package.json
├── backend/
│   ├── src/
│   └── package.json
├── .gitignore
└── README.md
```

## Deployment

The project is deployed on Render:

-   Frontend: https://smart-restaurant-management-1.onrender.com
-   Backend: https://smart-restaurant-management-he75.onrender.com

Configure production environment variables in the Render dashboard.
Ensure the backend CORS configuration allows the deployed frontend
origin, cookies are configured for cross-origin production use, and the
frontend points to the correct API base URL.

## Future Improvements

-   Inventory and stock management
-   Sales analytics and reports
-   More detailed customer order history
-   Table reservation management
-   Expanded role-based access controls

## Contributing

Contributions and suggestions are welcome.

1.  Fork the repository.
2.  Create a feature branch.
3.  Commit your changes.
4.  Open a pull request describing your changes.

## Author

**Asmit Mishra**

-   GitHub: [@asmitmishra234](https://github.com/asmitmishra234)

------------------------------------------------------------------------

```{=html}
<p align="center">
```
Made with ❤️ for smarter restaurant operations.
```{=html}
</p>
```
