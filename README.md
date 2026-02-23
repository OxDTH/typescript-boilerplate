# TypeScript Fullstack Boilerplate

A modern, reusable fullstack boilerplate built with:

- **Next.js (App Router + Turbopack)**
- **TypeScript**
- **Express (Backend)**
- **Tailwind CSS**
- **Lucide React**
- **Yarn**
- **tsx (No Nodemon)**

This boilerplate removes repetitive setup so you can start building immediately.

---

# Tech Stack

## Frontend

- Next.js (App Router)
- Turbopack (`next dev --turbo`)
- TypeScript
- Tailwind CSS
- Lucide React

## Backend

- Express
- TypeScript
- tsx (watch mode runtime)
- dotenv
- cors

---

# 📁 Project Structure

```
typescript-boilerplate/
│
├─ public/
│  ├─ images/
│  └─ icons/
│
├─ src/
│  ├─ app/
│  │  ├─ layout.tsx
│  │  ├─ page.tsx
│  │  └─ globals.css
│  │
│  ├─ components/
│  │  ├─ layout/
│  │  ├─ ui/
│  │  │  ├─ Button.tsx
│  │  │  └─ Input.tsx
│  │  └─ auth/
│  │
│  ├─ lib/
│  │  ├─ utils.ts
│  │  └─ constants.ts
│  │
│  ├─ styles/
│  │  └─ theme.css
│  │
│  ├─ types/
│  │  └─ index.ts
│  │
│  └─ config/
│     └─ env.ts
│
├─ backend/
│  ├─ src/
│  │  ├─ index.ts
│  │  ├─ routes/
│  │  ├─ controllers/
│  │  └─ middleware/
│  │
│  ├─ tsconfig.json
│  └─ package.json
│
├─ .env.example
├─ next.config.ts
├─ tailwind.config.ts
├─ postcss.config.js
├─ package.json
└─ tsconfig.json
```

---

# Architecture Overview

## Frontend

- Uses Next.js App Router
- Turbopack enabled for fast development
- Absolute imports configured using `@/*`

Example:

```ts
import Button from "@/components/ui/Button";
```

---

## Backend

- Located in `/backend`
- Runs independently on port `5000`
- Uses `tsx watch` (no nodemon)

Backend entry file:

```
backend/src/index.ts
```

---

# ⚡ Getting Started

## Prerequisites

- **Node.js** 20.x or higher
- **Yarn** 1.22.x or higher

Check versions:

```bash
node --version
yarn --version
```

---

## Install Dependencies

From project root:

```bash
yarn
yarn --cwd backend install
```

---

## Run Development Mode

```bash
yarn dev
```

This starts:

- Frontend → [http://localhost:3000](http://localhost:3000)
- Backend → [http://localhost:5000](http://localhost:5000)

---

# Available Scripts

## Root Scripts

```bash
yarn dev         # Run frontend (with Turbopack) + backend concurrently
yarn dev:web     # Run frontend only (with Turbopack)
yarn dev:api     # Run backend only
yarn build       # Build frontend for production
yarn start       # Start production frontend
yarn lint        # Run ESLint
```

## Backend Scripts

```bash
yarn dev     # Run backend in watch mode
yarn build   # Compile TypeScript
yarn start   # Run compiled backend
```

---

# 🔐 Environment Variables

Copy the example file:

```bash
cp backend/.env.example backend/.env
```

Default backend configuration:

```
PORT=5000
```

Modify as needed.

---

# Styling

- Tailwind CSS configured
- Global styles → `src/app/globals.css`
- Theme styles → `src/styles/theme.css`

---

# Component Guidelines

## UI Components

Place reusable UI components inside:

```
src/components/ui/
```

Import directly from file paths (no barrel files):

```ts
import Button from "@/components/ui/Button";
```

---

## Layout Components

```
src/components/layout/
```

---

## Auth Components

```
src/components/auth/
```

---

# Backend Structure Guidelines

- Routes → `backend/src/routes`
- Controllers → `backend/src/controllers`
- Middleware → `backend/src/middleware`

Keep:

- Business logic in controllers
- Routing logic in routes
- Validation/middleware separate

---

# Creating a New Project from This Boilerplate

```bash
git clone <repo-url> my-new-project
cd my-new-project
yarn
yarn --cwd backend install
yarn dev
```

---

# Contribution Guidelines

## Branch Naming

- `feature/feature-name`
- `fix/bug-name`
- `refactor/module-name`

## Code Standards

- Use strict TypeScript
- Prefer absolute imports
- Keep components modular and reusable
- Keep backend logic separated properly
- Avoid unnecessary abstraction

---

# Production Build

## Frontend

```bash
yarn build
yarn start
```

## Backend

```bash
cd backend
yarn build
yarn start
```

---

# 👨‍💻 Maintainer

Ritik Mohapatra

---

# 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
