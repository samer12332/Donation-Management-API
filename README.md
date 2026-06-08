# Donation Management API

A secure RESTful API built with Node.js, Express, and MongoDB for managing users, posts, and online donations. The project includes JWT authentication, role-based authorization, input validation, payment integration with Kashier, webhook signature verification, and automated email notifications.

## Features

- User signup and login with JWT-based authentication
- Role-based access control for admin-only operations
- CRUD operations for posts with ownership checks
- Donation creation flow with Kashier payment session generation
- Secure Kashier webhook validation using HMAC-SHA256
- Automated welcome and donation success emails with Nodemailer and EJS
- Centralized error handling and request validation
- API hardening with Helmet, rate limiting, NoSQL sanitization, XSS sanitization, and HPP protection

## Tech Stack

- Node.js
- Express.js
- MongoDB with Mongoose
- JWT
- bcrypt
- Axios
- Nodemailer
- EJS
- express-validator

## Project Structure

```text
config/         Database connection
controllers/    Route handlers
middlewares/    Auth, validation, webhook verification, error handling
models/         Mongoose schemas
routes/         API routes
services/       Business logic, payments, and emails
utils/          Shared helpers
views/emails/   Email templates
```

## Environment Variables

Create a `.env` file based on `.env.example` and provide the following values:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password

KASHIER_MERCHANT_ID=your_kashier_merchant_id
KASHIER_API_KEY=your_kashier_api_key
KASHIER_SECRET_KEY=your_kashier_secret_key
KASHIER_WEBHOOK_URL=your_public_webhook_url
KASHIER_REDIRECT_URL=your_frontend_or_success_redirect_url
```

## Installation

```bash
npm install
```

## Running the App

Development:

```bash
npm run dev
```

Production:

```bash
npm start
```

The server runs on `http://localhost:3000` unless `PORT` is overridden.

## API Endpoints

### Users

- `POST /users/signup`
- `POST /users/login`
- `GET /users` admin only
- `GET /users/:id`
- `PUT /users/:id`
- `DELETE /users/:id`

### Posts

- `POST /posts`
- `GET /posts`
- `GET /posts/:id`
- `PUT /posts/:id`
- `DELETE /posts/:id`

### Donations

- `GET /donations/all` admin only
- `GET /donations`
- `POST /donations`
- `POST /donations/webhook`

## Security

- `helmet` for secure HTTP headers
- `express-rate-limit` for throttling repeated requests
- `@exortek/express-mongo-sanitize` against NoSQL injection
- `express-xss-sanitizer` against XSS payloads
- `hpp` against HTTP parameter pollution

## Notes

- Protected routes require a bearer token in the `Authorization` header.
- Posts can only be updated or deleted by their owners.
- Donation success emails are sent only when a pending donation becomes completed through the verified webhook flow.
