# Saraha App

A REST API for account registration and authentication, email verification, profile management, and account security. It is built with Express and MongoDB and exposes JSON endpoints under `/users`.

## Features

- Email signup and verification
- Password login, failed-login lockout, and optional email OTP two-step verification
- JWT access tokens and stored refresh tokens
- Logout with access-token revocation
- Forgot/reset password and authenticated password changes
- Profile retrieval, updates, and Cloudinary avatar uploads
- Joi request validation and IP-based rate limits

## Tech stack

- Node.js (ES modules) and Express 5
- MongoDB with Mongoose
- JWT (`jsonwebtoken`) and bcryptjs
- Joi, `express-rate-limit`, and Multer
- Cloudinary for avatar storage
- Nodemailer using Gmail SMTP for email
- `dotenv` for local environment configuration

## Requirements

- Node.js 20 or newer
- npm
- MongoDB, local or hosted
- Gmail SMTP credentials for verification, password reset, and OTP email
- Cloudinary credentials for avatar uploads

## Installation and run

```bash
git clone <repository-url>
cd saraha-app
npm ci
```

Copy `.env.example` to `.env` and fill in the values for the services you use. Start MongoDB, then run:

```bash
npm run dev
```

The API listens on `http://localhost:3000` by default. `npm start` runs the same application without Node's watch mode. The root route, `GET /`, returns a welcome response and a short endpoint list.

## Environment variables

`src/index.js` loads `.env` at startup. Set these variables in your local `.env`; never commit real credentials.

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | HTTP port; defaults to `3000`. |
| `MONGODB_URI` | No | MongoDB connection URI; defaults to `mongodb://127.0.0.1:27017/sarahaApp`. |
| `JWT_SECRET` | Recommended | Secret used to sign access, verification, and password-reset tokens. The code has an insecure development fallback; set a unique secret. |
| `JWT_EXPIRE` | No | Access and generated verification/reset token lifetime; defaults to `1h`. Use a `jsonwebtoken` duration such as `15m` or `1h`. |
| `REFRESH_SECRET` | Recommended | Secret used to sign refresh tokens. The code has an insecure development fallback; set a separate unique secret. |
| `REFRESH_EXPIRE` | No | Refresh JWT lifetime; defaults to `7d`. |
| `EMAIL_USER` | For email | Gmail account used to send mail. |
| `EMAIL_PASS` | For email | Gmail app password used by Nodemailer. |
| `CLOUDINARY_CLOUD_NAME` | For uploads | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | For uploads | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | For uploads | Cloudinary API secret. |
| `FRONTEND_URL` | No | Base URL placed in email verification and password-reset links; defaults to `http://localhost:3000`. |
| `NODE_ENV` | No | Set to `development` to include validation details in API errors. |

Email features require working Gmail credentials. Avatar uploads require Cloudinary credentials. Set strong JWT secrets in every deployed environment; do not rely on the code defaults.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the API with Node.js. |
| `npm run dev` | Start the API with Node.js watch mode. |

## API

All request bodies are JSON except profile updates with an avatar, which use `multipart/form-data`. Successful controller responses use `{ "success": true, "message": "...", "data": ... }`; errors use `{ "success": false, "message": "...", "error": ... }` (the `error` value is only included in development mode).

### Public endpoints

| Method and path | Request | Description |
| --- | --- | --- |
| `POST /users/signup` | `{ "firstname", "lastname", "email", "password" }` | Creates an account and sends a verification email. Password must be at least 8 characters with uppercase, lowercase, and a number. |
| `POST /users/login` | `{ "email", "password" }` | Logs in; sends an OTP instead of tokens when two-step verification is enabled. Five failed password attempts lock the account for five minutes. |
| `POST /users/login/confirm` | `{ "email", "otp" }` | Completes two-step login using the six-digit emailed code. |
| `GET /users/verify-email/:token` | — | Verifies the email using the link token. |
| `POST /users/refresh-token` | `{ "refreshToken" }` | Returns a new access token for a stored, valid refresh token. |
| `POST /users/forgot-password` | `{ "email" }` | Sends a password reset link when an account exists. |
| `POST /users/reset-password` | `{ "token", "newPassword" }` | Sets a new password using the reset token. |

### Authenticated endpoints

Send `Authorization: Bearer <accessToken>` with these requests.

| Method and path | Request | Description |
| --- | --- | --- |
| `POST /users/logout` | — | Revokes the current access token. |
| `GET /users/profile` | — | Returns the authenticated user's profile. |
| `PUT /users/profile` | JSON fields `firstname`, `lastname`, `age`, `gender`, or multipart fields plus `avatar` | Updates profile data. Avatar accepts JPEG, PNG, or GIF up to 5 MB. Gender must be `male` or `female`. |
| `PUT /users/password` | `{ "currentPassword", "newPassword" }` | Changes the authenticated user's password. |
| `POST /users/2step/enable` | — | Sends an OTP to start enabling two-step verification. |
| `POST /users/2step/verify` | `{ "otp" }` | Enables two-step verification with the six-digit OTP. |

Signup is limited to 3 requests per hour per IP, login to 5 per 15 minutes, and general requests to 100 per 15 minutes. Account lockout after failed password attempts is separate from the login IP limit.

## Usage examples

Register an account:

```bash
curl -X POST http://localhost:3000/users/signup \
  -H "Content-Type: application/json" \
  -d '{"firstname":"Amina","lastname":"Hassan","email":"amina@example.com","password":"ExamplePass123"}'
```

Log in and use the returned access token:

```bash
curl -X POST http://localhost:3000/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"amina@example.com","password":"ExamplePass123"}'

curl http://localhost:3000/users/profile \
  -H "Authorization: Bearer <accessToken>"
```

When two-step verification is enabled, `/login` responds with `requiresTwoStep: true`; submit the emailed code and email to `/users/login/confirm` to receive tokens.

## Project structure

```text
src/
  controllers/   Request handlers and account workflows
  db/            MongoDB connection
  middlewares/   Authentication, validation, uploads, rate limits, errors
  models/        Mongoose user and token models
  routes/        User API routes
  utils/         Database, email, response, and token helpers
  validators/    Joi request schemas
  app.controller.js
  index.js       Loads environment and starts the app
```

## Development notes

The project currently defines `start` and `dev` scripts only; it has no configured test, lint, or build script. The checked-in `package-lock.json` should be kept in version control and updated when dependencies change.
