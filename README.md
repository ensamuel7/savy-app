# savy-app

The skeleton of a [Savy](https://github.com/ensamuel7/savy) application: what `laravel/laravel` is to Laravel. Copy it to start an app.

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
curl -H "Authorization: Bearer secret" localhost:8000/api/users  # 200
```

## Layout

```
.env, .env.example       settings for this machine, and their template
main.dx                  boots the app and runs the command asked for
bootstrap/app.dx         the config, routes, migrations and seeders to load
config/                  settings, read from .env with defaults
routes/api.dx            the routes
app/http/controllers/    handlers
app/http/middleware/     code that runs before a group's handlers
app/guards/token.dx      the user a bearer token belongs to
app/models/user.dx       the users table
database/migrations/     one file per schema change; migrations.dx lists them
database/seeders/        rows to start with
```

## Commands

`serve` (the default), `migrate`, `migrate:rollback`, `migrate:reset`, `migrate:fresh`, `migrate:status`, `db:seed`, `route:list`.
