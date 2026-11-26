# Deploying this copy on Railway (added for Digital Dude, not part of upstream)

Upstream: https://github.com/evolution-foundation/evolution-go (version 0.7.3 at clone time).
Changes made to this copy: removed a committed 63 MB Linux binary (`evolution-go`) and the git history; added this file. No source code was modified.

Railway detects the `Dockerfile` in the repo root and builds it automatically (first build takes several minutes because it compiles Go with CGO).

## 1. Railway project

1. Push this folder to your own **private** GitHub repository (see the commands at the bottom).
2. Railway -> **New Project** -> **Deploy from GitHub repo** -> pick the repo.
3. In the same project: **+ New** -> **Database** -> **Add PostgreSQL**.
4. Create the two databases Evolution GO needs. Postgres service -> **Data** tab (query box), or use `psql` with the service's public URL:
   ```sql
   CREATE DATABASE evogo_auth;
   CREATE DATABASE evogo_users;
   ```

## 2. Variables (Evolution GO service -> Variables -> Raw Editor)

Replace `Postgres` with your Postgres service's actual name if different. These use Railway's private network, so `sslmode=disable` is expected.

```
SERVER_PORT=8080
GLOBAL_API_KEY=<long random key>
CLIENT_NAME=digitaldude
POSTGRES_AUTH_DB=postgresql://${{Postgres.PGUSER}}:${{Postgres.PGPASSWORD}}@${{Postgres.PGHOST}}:${{Postgres.PGPORT}}/evogo_auth?sslmode=disable
POSTGRES_USERS_DB=postgresql://${{Postgres.PGUSER}}:${{Postgres.PGPASSWORD}}@${{Postgres.PGHOST}}:${{Postgres.PGPORT}}/evogo_users?sslmode=disable
DATABASE_SAVE_MESSAGES=false
WEBHOOK_FILES=true
MINIO_ENABLED=false
CONNECT_ON_STARTUP=true
LOGTYPE=console
WADEBUG=INFO
TZ=Asia/Kolkata
```

Do not copy `WEBHOOK_URL`, `AMQP_URL` or the MinIO values from `.env.example`; the bot sets its own webhook per instance.

Notes from the repo's own example stack (`docker/stack-evocrm.yml`):
- Both `POSTGRES_*_DB` URLs may point at the **same** database, so creating `evogo_users` is optional. A single database is what `docker-compose.local.yml` uses and it starts fine.
- It mounts persistent volumes at `/app/dbdata` and `/app/logs`. On Railway add a **Volume** to the Evolution GO service mounted at `/app/dbdata` so local data survives redeploys.
- It sets `WEBHOOKFILES` (no underscore) while `.env.example` uses `WEBHOOK_FILES`. Set both to `true` to be safe.

## 3. Public URL

Service -> **Settings** -> **Networking** -> **Generate Domain**, target port **8080**. The result (`https://xxxx.up.railway.app`) is the base URL you enter in the bot dashboard.

## 4. Activate the license

The API returns 503 until activated. Open `https://<your-domain>/manager/login`, enter your `GLOBAL_API_KEY` and complete the registration flow. The activation is stored in Postgres, so redeploys keep it. Optionally add `EVOLUTION_OPERATOR_EMAIL=<the email you registered with>` so it re-activates headlessly if ever needed.

## 5. Create the instance

```bash
curl -X POST https://<your-domain>/instance/create \
  -H "apikey: <GLOBAL_API_KEY>" -H "Content-Type: application/json" \
  -d '{"name":"digitaldude","token":"<long random instance token>"}'
```

Then in the bot dashboard -> Settings: base URL = your Railway domain, instance token = the token above -> Save -> Register webhook -> Show QR code.

## License reminder

Apache 2.0 plus: keep the Evolution GO logo/copyright in its own console (do not edit `manager/`), and show a notice in your system that Evolution GO is used (the bot dashboard Settings page does this). Keep the repository private unless you are happy to publish it; do not rebrand it (see `TRADEMARKS.md`).

## Push to GitHub

Create an empty **private** repo on github.com first, then from this folder:

```bash
git add .
git commit -m "Evolution GO for Digital Dude"
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```
