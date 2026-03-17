# Cricket Auction Application

## Overview

A fully interactive cricket players' auction application with player management, team management, live bidding, and summary/download features.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Frontend**: React + Vite + Tailwind CSS
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Excel handling**: xlsx library
- **File uploads**: multer
- **Animations**: framer-motion, canvas-confetti

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/          # Express API server
│   │   ├── src/routes/
│   │   │   ├── players.ts   # Player CRUD + Excel upload
│   │   │   ├── teams.ts     # Team CRUD + logo upload
│   │   │   ├── auction.ts   # Bidding logic + sell/unsold
│   │   │   └── summary.ts   # Team summary + Excel download
│   │   └── uploads/         # Uploaded files (logos, etc.)
│   └── cricket-auction/     # React + Vite frontend
│       ├── src/pages/
│       │   ├── auction.tsx   # Interactive auction page
│       │   ├── players.tsx   # Player upload/management
│       │   ├── teams.tsx     # Team registration
│       │   └── summary.tsx   # Summary + download
│       └── src/hooks/
│           └── use-auction-api.ts  # API hooks wrapper
├── lib/
│   ├── api-spec/            # OpenAPI spec + Orval codegen
│   ├── api-client-react/    # Generated React Query hooks
│   ├── api-zod/             # Generated Zod schemas
│   └── db/                  # Drizzle ORM schema
│       └── src/schema/
│           ├── players.ts   # Players table
│           └── teams.ts     # Teams table
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## Key Features

1. **Upload Players**: Upload Excel file (.xlsx/.xls) with player details (number, name, role, picture, base price)
2. **Add Teams**: Register teams with name, purse amount, and optional logo
3. **Auction**: Interactive bidding with clickable team logos, +50/+100 bid increments, purse validation
4. **Summary**: Team-wise player list with remaining purse, downloadable as Excel

## Auction Rules

- Bid increments: +50 until reaching 500, then +100
- Teams cannot bid beyond their remaining purse
- "Sold" finalizes sale and deducts from purse
- "Unsold" skips the player

## Database Tables

- **players**: id, player_number, name, role, picture, base_price, sold_to, sold_price
- **teams**: id, name, logo, purse

## API Endpoints

- `GET /api/players` - List all players
- `POST /api/players/upload` - Upload Excel file
- `DELETE /api/players/:id` - Delete player
- `POST /api/players/reset` - Reset all players
- `GET /api/teams` - List all teams
- `POST /api/teams` - Add team
- `DELETE /api/teams/:id` - Delete team
- `POST /api/teams/:id/logo` - Upload team logo
- `GET /api/auction/current` - Current auction state
- `POST /api/auction/next` - Next unsold player
- `POST /api/auction/bid` - Place bid
- `POST /api/auction/sell` - Finalize sale
- `POST /api/auction/unsold` - Mark unsold
- `POST /api/auction/reset` - Reset auction
- `GET /api/summary` - Team summary
- `GET /api/summary/download` - Download Excel summary
