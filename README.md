# Team & Operations Management Platform

Full-stack team and GST/MCA operations management monorepo combining a **TypeScript + Prisma + PostgreSQL** API (`backend/`), a **React + Vite + TypeScript** admin dashboard (`admin_tl/`), and a **Flutter** employee mobile app (`employee app/`).

**Live Deployment:** [https://team-management-intern-s.vercel.app](https://team-management-intern-s.vercel.app)

## Tech Stack

- TypeScript & Node.js + Prisma ORM
- PostgreSQL
- React & Vite + TypeScript (`traxa-admin`)
- Flutter & Dart (Employee App)
- Vercel Serverless Hosting

## Project Structure

- `backend/` — TypeScript REST API, Prisma schema, and deployment/verification docs
- `admin_tl/` — Team Lead / Admin web console (`traxa-admin`)
- `employee app/` — Cross-platform Flutter employee mobile app

## Getting Started

```bash
git clone https://github.com/krishna-tech1/team-management-platform.git
cd team-management-platform/backend && cp .env.example .env && npm install && npm run dev
cd ../admin_tl && cp .env.example .env && npm install && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
