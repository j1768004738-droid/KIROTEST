---
inclusion: auto
---

# Package Manager Rules

## Bun as Default Package Manager

This project uses **Bun** as the package manager instead of npm or yarn.

### Installation Commands

- Install dependencies: `bun install`
- Add package: `bun add <package>`
- Add dev dependency: `bun add -d <package>`
- Remove package: `bun remove <package>`

### Running Scripts

- Run script: `bun run <script>`
- Run file: `bun <file>`
- Run tests: `bun test`

### Important Notes

- Always use `bun` commands instead of `npm` or `yarn`
- Bun uses `bun.lock` as the lockfile (already present in this project)
- Bun is faster than npm/yarn for installation and execution

## Database Configuration

This project uses **SQLite** as the database with Prisma ORM.

### Prisma Configuration

- Database provider: `sqlite`
- Database file location: `prisma/dev.db` (or as configured in schema.prisma)
- Connection string format: `file:./dev.db`

### Prisma Commands

- Generate Prisma Client: `bunx prisma generate`
- Run migrations: `bunx prisma migrate dev`
- Seed database: `bunx prisma db seed`
- Open Prisma Studio: `bunx prisma studio`
- Reset database: `bunx prisma migrate reset`
