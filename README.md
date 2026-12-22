# Prisma Learning Exercise (hello-prisma)

โปรเจกต์ฝึกใช้งาน Prisma ORM กับฐานข้อมูล SQLite สำหรับทำ CRUD พื้นฐาน (User, Post, Profile)

## What it does

A small TypeScript script (`index.ts`) that uses Prisma Client to run CRUD
operations against a SQLite database. Currently only `user.create` and
`user.findMany` are active; create/update/delete examples for `Post` and
`Profile` exist but are commented out (`index.ts`).

## Tech stack

- TypeScript (`tsconfig.json`, `package.json` devDependency `typescript`)
- Prisma CLI + Prisma Client (`package.json` deps `prisma`, `@prisma/client`; `prisma/schema.prisma`)
- SQLite datasource (`prisma/schema.prisma` → `provider = "sqlite"`, file `prisma/demo1.sqlite`)
- ts-node for running the script (`package.json` devDependency `ts-node`)
- Node.js types (`@types/node` in `package.json`)

## Features/skills demonstrated

- Prisma schema modeling with relations: `User` 1–1 `Profile`, `User` 1–many `Post` (`prisma/schema.prisma`)
- A generated SQL migration for the above schema (`prisma/migrations/20231111170111_init/migration.sql`)
- Basic Prisma Client `create` and `findMany` calls (`index.ts`)
- Commented-out examples of `update`, `delete`, nested `create` (`index.ts`)

## Status

Learning/exercise. Evidence: package name is `hello-prisma` with no description/author
(`package.json`), it ships a bundled SQLite demo database (`prisma/demo1.sqlite`),
`index.ts` has most CRUD operations commented out as scratch examples, and there is
no test suite (`package.json` test script just exits with an error) or CI config
(no `.github/workflows` directory).

## Authors

- ITTIPOL_CHA <110074014+ITTIPOLCHA@users.noreply.github.com> (all 3 commits, per `git shortlog -sn --all`)

## How to run

(not verified — not executed in this review)

1. `npm install`
2. `npx prisma generate`
3. `npx prisma migrate dev --name init`
4. `npx ts-node ./index.ts`
