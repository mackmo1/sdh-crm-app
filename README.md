# CRM Admin Portal

Run the React/Vite frontend, NestJS API, and PostgreSQL database locally.

## Prerequisites

- **Node.js and npm.** Use the version pinned by the repo (`in `package.json`). If the repo has no pin, Node.js 24 LTS is a compatible choice for Prisma 6.19.x. [Prisma v6 system requirements](https://www.prisma.io/docs/orm/v6/reference/system-requirements)
- **PostgreSQL 15.** The local example uses `127.0.0.1:5432`. Use pgAdmin or the `psql` command-line client to create and inspect the database.

On Windows, run `node -v`, `npm -v`, and `where.exe node` in a fresh Command Prompt. If NVM for Windows manages Node.js, use `nvm list` and `nvm use <version>` to select the installed version. If you use the Node.js MSI, the optional native-module tools are only needed when a dependency must compile a native addon on your machine.

## 1. Start PostgreSQL and create the database

On Windows, Install and start the PostgreSQL service.

Connect to the local server as a PostgreSQL administrator. In pgAdmin, create a login role named `crm` with a local password, then create `crm_dev` with `crm` as **Owner**. Under **Definition**, select `template0` for a fresh database. This also lets you create the database when PostgreSQL reports a collation version mismatch in `template1`. If the role or database already exists, reuse it and verify ownership. [pgAdmin database dialog](https://www.pgadmin.org/docs/pgadmin4/latest/database_dialog.html) · [PostgreSQL template databases](https://www.postgresql.org/docs/15/manage-ag-templatedbs.html)

If you prefer `psql`, connect to the `postgres` database as an administrator. Run these commands for a fresh setup, skipping creation of any role or database that already exists.

```text
CREATE ROLE crm LOGIN;
\password crm
CREATE DATABASE crm_dev OWNER crm TEMPLATE template0;
```

## 2. Configure and install the backend

Create `backend/.env` next to the backend's `package.json`. Start from the repo's example env file if it has one, and fill in the required settings. Save the file as `.env` and keep it out of Git.

```dotenv
DATABASE_URL="postgresql://crm:YOUR_LOCAL_PASSWORD@127.0.0.1:5432/crm_dev?schema=public"
```

Replace `YOUR_LOCAL_PASSWORD` with the password you set for the PostgreSQL `crm` role. Percent-encode any characters that have special meaning in a URL. `crm_dev` is the database and `public` is the schema Prisma uses inside it. If the backend runs in a separate container, set the host and port for that container's network. [Prisma connection URLs](https://www.prisma.io/docs/orm/v6/reference/connection-urls)

From the repo root, run the following.

```sh
cd backend
npm ci --include=dev
```

Run `npm install --include=dev` if the package has no lockfile. If the repo uses npm workspaces with a single root lockfile, run `npm ci --include=dev` from the repo root instead.

If npm reports that it skipped Prisma install scripts, review them with `npm install-scripts ls`. If the three entries below match the dependencies you expect, approve them and rerun their setup from the directory that owns the npm install. Approval is recorded in `package.json`. [npm install-script approvals](https://docs.npmjs.com/cli/commands/npm-install-scripts/)

```sh
npm install-scripts approve @prisma/client @prisma/engines prisma
npm rebuild @prisma/client @prisma/engines prisma
```

## 3. Create the tables and first admin

From `backend/`, apply the repo's committed Prisma migrations to `crm_dev` and generate the client. If the repo intentionally uses Prisma schema sync and has no migrations, use `npx prisma db push` against your local database in place of `migrate deploy`. [Prisma v6 CLI reference](https://www.prisma.io/docs/orm/v6/reference/prisma-cli-reference)

```sh
npx prisma migrate deploy
npx prisma generate
```

Prefer to use pgAdmin to connect database and verify tables otherwise follow below steps.

To verify that the tables exist, connect using the same database role. Enter its password when `psql` prompts you.

```sh
psql -h 127.0.0.1 -p 5432 -U crm -d crm_dev -W
```

Run `\conninfo` and `\dt public.*` inside `psql`, then exit with `\q`. If you connect using a URL instead, omit Prisma's `?schema=public` parameter.

Once the tables exist, create the application login from `backend/`.

```sh
npm run admin:create
```

Keep PostgreSQL running. A script that connects directly to the database can run with the NestJS HTTP server stopped. If the script calls the API over HTTP, start the API first. The admin account is the one you use on the CRM login page.

For sample leads and contacts, optionally run `npm run seed:dev` against `crm_dev`.

## 4. Run the backend and frontend

Start the API from `backend/`.

```sh
npm run start:dev
```

The NestJS starter uses `http://localhost:3000`. If the repo sets another port, use the value in `src/main.ts` or the backend environment. If the root URL returns `Cannot GET /`, use a `GET` route shown in the startup log as `Mapped {..., GET}`. [NestJS first steps](https://docs.nestjs.com/first-steps)

In a second terminal, open the directory containing the React/Vite `package.json`. Install with `npm ci --include=dev` if it has a separate lockfile, or with `npm install --include=dev` if it has no lockfile and is outside an npm workspace. If the frontend uses a configured API URL or Vite proxy, use the repo's example env file or Vite config to point it at the local NestJS port.

```sh
npm run dev
```

Open the **Local** URL printed by Vite, usually [http://localhost:5173](http://localhost:5173), and sign in with the admin account. [Vite server options](https://vite.dev/config/server-options#server-port)

## Troubleshooting

### Prisma reports that `DATABASE_URL` is missing

From `backend/`, verify that Node can see a value without displaying the password.

```sh
node --env-file=.env -e "console.log(Boolean(process.env.DATABASE_URL))"
```

If the check fails, confirm that the filename is `.env` and that it contains `DATABASE_URL`. If it prints `true` and NestJS still reports a missing variable, check that `AppModule` loads the file via `ConfigModule.forRoot()` or the repo's existing environment loader. Restart the backend after editing `.env`. [NestJS configuration](https://docs.nestjs.com/techniques/configuration)

### `psql` reports a missing socket or connection refused

Use the TCP command in step 3. Check that PostgreSQL is running and that the host and port are reachable from the environment running the backend. If the `15/main` cluster stays down in the Debian-based container, inspect its startup log.

```bash
sudo tail -n 50 /var/log/postgresql/postgresql-15-main.log
```

### `template1` has a collation version mismatch

Use `template0` to create a fresh `crm_dev` as shown in step 1. To repair the default template on your local PostgreSQL 15 server, open a pgAdmin Query Tool session connected to `template1` as `postgres`. If needed, enable **Preferences → Browser → Display → Show template databases**. With auto-commit on, run each statement separately, and run the second only after the first succeeds. Close the `template1` session afterward so PostgreSQL can copy it. [PostgreSQL REINDEX](https://www.postgresql.org/docs/15/sql-reindex.html) · [PostgreSQL ALTER DATABASE](https://www.postgresql.org/docs/15/sql-alterdatabase.html)

```sql
REINDEX DATABASE template1;
ALTER DATABASE template1 REFRESH COLLATION VERSION;
```
