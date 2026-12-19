# NutriControl Frontend

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Live-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

> **Next.js 16 (React 19)** frontend for **NutriControl** — web interface for nutritionists, clinic administrators, and patients.
>
> **Live preview:** [frontend-nutricontrol.vercel.app](https://frontend-nutricontrol.vercel.app)

## App Structure

Uses the Next.js App Router organized into role-based route groups:

- **`(auth)`** — Sign in and authentication flows (`next-auth`)
- **`(admin)`** — Nutritionist & administrator workspace
- **`(patient)`** — Patient portal for appointments, plans, and records
- **`profile`** — User profile management
- **`api`** — Next.js route handlers

## Tech Stack

- **Next.js 16** + **React 19** + **TypeScript 5**
- **Tailwind CSS 4** + **DaisyUI 5**
- **Forms & Validation:** `react-hook-form`, `@hookform/resolvers`, `zod`
- **Auth & Realtime:** `next-auth`, `@stomp/stompjs`, `sockjs-client`, `jwt-decode`
- **UI & Motion:** `framer-motion`, `react-flatpickr`, `react-select`, `react-timezone-select`

## Getting Started

```bash
npm ci
npm run dev       # Open http://localhost:3000
```

## Scripts

```bash
npm run build     # Production build
npm run start     # Start production server
npm run lint      # ESLint checks
```

## Related Repositories

- [`backend-nutricontrol`](https://github.com/gianmdp03/backend-nutricontrol) — Spring Boot 4 (Java 25) API
