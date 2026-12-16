# LIWEDOC

Backend API and database layer for the LWIE project.

This repository contains the server-side API used by the LWIE platform and dashboard: authentication, user registration and management, payments, and revenue, backed by a PostgreSQL database. The public product lives in [lwie-platform](https://github.com/foziakassa/lwie-platform), and the admin dashboard lives in [LWIEDASHBOARD](https://github.com/foziakassa/LWIEDASHBOARD).

## Features

- User registration, login, and authentication with JWT and bcrypt password hashing
- Forgot-password flow with email support (Nodemailer)
- User management endpoints
- Payment and revenue endpoints
- File uploads with Multer and Cloudinary
- Scheduled jobs with node-cron
- Request validation with Zod
- PostgreSQL database access with `pg`, plus SQL schema and database setup scripts

## Tech stack

- Node.js and [Express](https://expressjs.com/)
- PostgreSQL (`pg`)
- JSON Web Tokens (`jsonwebtoken`) and bcrypt / bcryptjs
- Cloudinary and Multer for media uploads
- Nodemailer for email
- dotenv, CORS, body-parser, request-ip
- Deployment configuration for Vercel (`vercel.json`)

## Project structure

```text
api/              API modules: auth, db, login, forgot_password,
                  userregistration, users, payment, revenue
db-schema.sql     Database schema
schema.sql        Database schema
schemaSql.sql     Database schema (SQL variant)
setup-db.js       Database setup script
vercel.json       Vercel deployment configuration
package.json      Dependencies and package metadata
```

## Getting started

```bash
git clone https://github.com/foziakassa/LIWEDOC.git
cd LIWEDOC
npm install
```

Create a local `.env` file with the configuration the server expects — database connection, JWT secret, Cloudinary, and email settings — and never commit real credentials to the repository. Review the SQL files (`db-schema.sql`, `schema.sql`, `schemaSql.sql`) and `setup-db.js` before running them against a database, and use a development database first.

## Security note

Keep database credentials and API secrets in environment variables, not in committed JSON or source files. If any real credential has ever been committed, rotate it.

## Related repositories

- [lwie-platform](https://github.com/foziakassa/lwie-platform) — public LWIE platform
- [LWIEDASHBOARD](https://github.com/foziakassa/LWIEDASHBOARD) — admin and manager dashboard

## Author

Built and maintained by [Fozia Kassa](https://github.com/foziakassa), software engineer based in Addis Ababa, Ethiopia.
