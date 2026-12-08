# Car Rental System

A full-stack car rental web application built with the MERN stack. The project provides a React interface backed by an Express API and MongoDB data models for cars, users, and bookings.

**Live demo:** [car-rental-p1wz.vercel.app](https://car-rental-p1wz.vercel.app/)

## Features

- View available cars.
- Add, edit, and delete car records through the car API.
- Register and log in users.
- Create car bookings and retrieve booking records.
- Stripe payment integration is present in the booking API (configure credentials safely before use).

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, React Router, Redux, Ant Design, Axios |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Payments | Stripe integration |

## Project structure

```text
Car-Rental-System/
├── client/             # React frontend
├── models/             # Mongoose models
├── routes/             # Cars, users, and bookings API routes
├── db.js               # MongoDB connection
├── server.js           # Express application
├── package.json        # Backend dependencies
└── vercel.json         # Vercel routing configuration
```

## Prerequisites

- Node.js and npm
- A MongoDB database
- Stripe test credentials if you intend to exercise the payment flow

## Local development

### 1. Clone the repository

```bash
git clone https://github.com/SyedZaki03/Car-Rental-System.git
cd Car-Rental-System
```

### 2. Install backend dependencies

```bash
npm install
```

### 3. Install frontend dependencies

Open a second terminal from the repository root:

```bash
cd client
npm install
```

### 4. Start the backend

From the repository root:

```bash
node server.js
```

The Express server uses port `5000` by default.

### 5. Start the frontend

From the `client/` directory:

```bash
npm start
```

The React development server starts on its default local port. The client package is configured to proxy API requests to `http://localhost:5000`.

## Security notice

**Do not deploy this repository in its current state.** The current source contains credentials embedded in backend files, including database and payment configuration. Rotate any exposed credentials immediately, move secrets into environment variables, and ensure they are excluded from Git before using the application or sharing a deployment. The current user login implementation also needs a security review before production use.

## Notes

- The backend package currently does not define a `dev` or `start` script; use `node server.js` as shown above.
- The live demo link is retained from the project's previous documentation. Availability and current functionality may change.

---

Built as a learning and portfolio project by [Syed Zaki Ul Hassan](https://github.com/SyedZaki03).
