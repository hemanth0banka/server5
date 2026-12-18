# Server5

An Express 5 practice project that organizes a small shopping application into user, product, and cart route modules.

## Stack
- Node.js
- Express 5
- Nodemon

## Application structure
The application entry point is `app.js`. It configures JSON request parsing, serves static assets, mounts the user, product, and cart routers, and returns a not-found page for unmatched routes.

## Run locally
```bash
npm install
npm start
```

The application is configured to listen on port `1030`.

## Routes
- `/users` — user routes
- `/products` — product routes
- `/cart` — cart routes

## Project note
The current entry point imports router modules from `./routes/`, while the repository tree shows similarly named route files at the root. Check those import paths before running the application. This README documents the current project structure; it does not imply production readiness.
