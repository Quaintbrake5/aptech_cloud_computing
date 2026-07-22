# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Node.js/TypeScript backend project** using **Express.js** with **Prisma ORM** for PostgreSQL database management. The project is structured for a cloud computing course (Aptech) and includes user management with roles, permissions, profiles, and audit logging.

## Tech Stack

- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js v5
- **Database**: PostgreSQL with Prisma ORM v7.9
- **Authentication**: JWT (jsonwebtoken), bcrypt for password hashing
- **Validation**: validator.js
- **Environment**: dotenv for configuration

## Project Structure

```
cloud_computing/
├── prisma/
│   ├── schema.prisma          # Prisma schema (database models)
│   └── migrations/            # Database migrations (to be created)
├── src/
│   ├── config/
│   │   └── db.config.ts       # Prisma client configuration with pg adapter
│   ├── utils/
│   │   └── bcrypt.utilities.ts # Password hashing utilities
│   ├── index.ts               # Entry point (currently just bcrypt demo)
│   └── server.ts              # Express server (empty, needs implementation)
├── .env                       # Environment variables
├── prisma.config.ts           # Prisma CLI configuration
├── tsconfig.json              # TypeScript configuration
└── package.json               # Dependencies and scripts
```

## Database Schema (Prisma)

The schema defines these models:
- **User** - Core user entity with roles, status, email verification
- **Role** - User roles with slug-based identification
- **Permission** - Granular permissions with slugs
- **RolePermission** - Many-to-many join table between Role and Permission
- **Profile** - Extended user profile (gender, DOB, avatar, bio, address)
- **RefreshToken** - JWT refresh tokens with revocation support
- **AuditLog** - Comprehensive audit trail for all entity changes

Enums: `UserStatus` (PENDING, ACTIVE, INACTIVE, SUSPENDED), `Gender` (MALE, FEMALE)

## Common Commands

### Development
```bash
# Install dependencies
npm install

# Generate Prisma client (run after schema changes)
npx prisma generate --schema=prisma/schema.prisma

# Run database migrations
npx prisma migrate dev --schema=prisma/schema.prisma

# Push schema changes without migrations (development)
npx prisma db push --schema=prisma/schema.prisma

# Open Prisma Studio (database GUI)
npx prisma studio --schema=prisma/schema.prisma

# TypeScript type checking
npx tsc --noEmit

# Run development server (needs nodemon script)
npx ts-node src/index.ts
```

### Building
```bash
# Compile TypeScript
npx tsc

# Run compiled JavaScript
node dist/index.js
```

### Database
The `.env` file contains:
- `DATABASE_URL` - PostgreSQL connection string (port 5433)
- `PORT` - Server port (3010)

Database: `cloud_aptech` on localhost:5433

## Architecture Notes

1. **Prisma Client Generation**: Output is configured to `../src/generated/prisma` relative to schema location. Import path in code: `../generated/prisma/client`

2. **Database Adapter**: Uses `@prisma/adapter-pg` with PostgreSQL driver for connection pooling. The `db.config.ts` creates a singleton Prisma client with the adapter.

3. **Global Prisma Singleton**: The `db.config.ts` declares a global `prisma` variable to prevent multiple instances in development (hot reload).

4. **Environment Loading**: Both `prisma.config.ts` and `db.config.ts` import `dotenv/config` to load `.env` variables.

5. **Server Entry Point**: `src/server.ts` exists but is empty - this is where Express app should be initialized.

## Key Files to Know

- **`prisma/schema.prisma`** - Single source of truth for database schema
- **`src/config/db.config.ts`** - Database connection setup with Prisma adapter
- **`prisma.config.ts`** - Prisma CLI config with migration path and datasource URL
- **`src/utils/bcrypt.utilities.ts`** - Password hashing utilities (ready to use)

## Next Steps for Development

1. Implement Express server in `src/server.ts`
2. Create API routes for user authentication (register, login, refresh token)
3. Add role/permission middleware for authorization
4. Create Prisma migrations: `npx prisma migrate dev --name init`
5. Add request validation using `validator` package
6. Implement audit logging middleware