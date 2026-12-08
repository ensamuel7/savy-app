# savy-app

The skeleton of a [Savy](https://github.com/ensamuel7/savy) application: the folders, config and first models an app starts from. Copy it to start an app.

Savy is the first web framework built on [Dex](https://github.com/ensamuel7/dex). It is a full-stack web framework: routes, controllers, models, migrations, queues, events, notifications and broadcasting, built on most of Dex's standard library, with Dex's syntax sugar on top. For a full application built on it, see [BridgeBoard](https://github.com/ensamuel7/bridgeboard).

```sh
cp .env.example .env
dex mod download
dex build main.dx

./build/main migrate      # create the tables
./build/main db:seed      # add two example users
./build/main              # serve on APP_PORT (8000)
```

Then, in another terminal:

```sh
# Without a token, the API refuses: 401
curl -i localhost:8000/api/users

# Sign in as Ada and keep the token
TOKEN=$(curl -s -X POST localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","password":"password","deviceName":"cli"}' \
  | sed 's/.*"token":"\([^"]*\)".*/\1/')

# With the token: 200 and the users
curl -H "Authorization: Bearer $TOKEN" localhost:8000/api/users
```

Ada is an admin and may do anything. Grace is a reader: she can list users but creating one is answered 403.

`AGENTS.md` tells an AI agent how to build on this starter (`CLAUDE.md` points Claude Code to it): Dex, Savy, the conventions, and how to check its work.

## Layout

```
.env, .env.example       settings for this machine, and their template
main.dx                  boots the app and runs the command asked for
bootstrap/app.dx         the config, routes, migrations and seeders to load
config/                  settings, read from .env with defaults
routes/api.dx            the routes
app/http/controllers/    handlers
app/http/middleware/     code that runs before a group's handlers
app/gates/permissions.dx  who may do what, for routes marked .can()
app/guards/token.dx      the user a bearer token belongs to
app/models/user.dx       the users table
database/migrations/     one file per schema change; migrations.dx lists them
database/seeders/        rows to start with
```

## Commands

`serve` (the default), `migrate`, `migrate:rollback`, `migrate:reset`, `migrate:fresh`, `migrate:status`, `db:seed`, `route:list`.
