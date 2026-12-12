# Portfolio Website

My personal portfolio site, built with Next.js and Tailwind CSS.

## Tech Stack

| Layer     | Technology                                      |
| --------- | ----------------------------------------------- |
| Framework | [Next.js](https://nextjs.org) 16 (App Router)   |
| UI        | React 19, [Tailwind CSS](https://tailwindcss.com) 4 |
| Language  | TypeScript                                      |
| Database  | [Neon](https://neon.tech) (Postgres) — *planned* |
| ORM       | [Drizzle](https://orm.drizzle.team) — *planned* |

## Getting Started

### Prerequisites

- Node.js 20+
- [pnpm](https://pnpm.io) (recommended; npm, yarn, or bun also work)

### Installation

```bash
pnpm install
pnpm dev
```

Then open [http://localhost:3000](http://localhost:3000).

### Environment Variables

None are required to run the site locally. Once the database is added, create a `.env.local` file with:

```bash
DATABASE_URL=   # Neon Postgres connection string
```

## Scripts

| Command      | Description                      |
| ------------ | -------------------------------- |
| `pnpm dev`   | Start the development server     |
| `pnpm build` | Build for production             |
| `pnpm start` | Serve the production build       |
| `pnpm lint`  | Run ESLint                       |

## Project Structure

```
src/
└── app/
    ├── layout.tsx    # Root layout
    ├── page.tsx      # Home page
    └── globals.css   # Global styles
public/               # Static assets
```

## Deployment

The site can be deployed to [Vercel](https://vercel.com) or any platform that supports Next.js. See the [Next.js deployment docs](https://nextjs.org/docs/app/building-your-application/deploying) for details.
