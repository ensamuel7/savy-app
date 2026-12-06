# savy-app

A small test app for [Savy](https://github.com/ensamuel7/savy), the first web framework built on [Dex](https://github.com/ensamuel7/dex). It exists to try what the framework can do: sign-in with tokens, routes guarded by permissions, models, migrations and seeders, in a few files.

Savy uses most of Dex's standard library to give the structure and developer experience of Laravel, with Dex's syntax sugar on top. For a full application built on it, see [BridgeBoard](https://github.com/ensamuel7/bridgeboard).

```sh
cp .env.example .env
dex mod download
dex build main.dx

./build/main migrate      # create the tables
./build/main db:seed      # add two example users
./build/main              # serve on APP_PORT (8000)
```

```sh
curl localhost:8000/api/users                                  # 401
curl -X POST localhost:8000/api/login -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","password":"password","deviceName":"cli"}'   # {"token":"1|..."}
curl -H "Authorization: Bearer 1|..." localhost:8000/api/users   # 200
```

Ada is an admin and may do anything. Grace is a reader: she can list users but creating one is answered 403.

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
