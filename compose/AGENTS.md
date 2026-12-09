# AGENTS.md

Instructions for AI coding agents (Claude Code, Cursor, Codex, GitHub Copilot and others) working in a
[docker-magento](https://github.com/markshust/docker-magento) project. An optional MCP server for the
`bin/` helpers may follow ([#1472](https://github.com/markshust/docker-magento/issues/1472)); this file works without it.

<!-- TODO: this file assumes the agent runs from the project root (next to bin/).
     Once an MCP server wraps the bin/ helpers (see #1472), revisit opening the
     agent in src/ instead, where host and container paths match. -->

## The one rule

Magento, PHP, Composer, Node and MySQL run **inside Docker containers**. Run everything through the
`bin/` helpers, from the project root (the directory that contains `bin/` and `compose.yaml`).

- Never run `php`, `composer`, `mysql`, `node` or `npm` on the host. They are not the versions the
  project uses, or they are not installed at all.
- Never run `src/bin/magento` or `php bin/magento` on the host. Use `bin/magento`.
- Don't use raw `docker exec` / `docker compose`. Use `bin/cli`, `bin/clinotty` or `bin/docker-compose`,
  which load the right compose files.
- The helpers use relative paths: run them from the project root, not from `src/`.

## Layout

| Path | What it is |
|---|---|
| `bin/` | Helper scripts, mostly one-liners. Read a script before using it if unsure what it does. |
| `src/` | Magento source on the host. In the containers it is `/var/www/html` (the Magento root). |
| `compose.yaml`, `compose.*.yaml`, `env/` | Docker config. Don't edit: `bin/update` overwrites them. Local changes go in `compose.override.yaml`. |
| `src/AGENTS.md` | Project-specific notes, if present. Read it too. Keep them there, since `bin/update` overwrites this file. |

Paths given to `bin/*` commands are relative to the Magento root, **without** `src/`:
the file `src/app/code/Vendor/Module` on the host is `app/code/Vendor/Module` for `bin/test/unit`,
`bin/phpcs`, etc. `src/` is often its own git repository: use `git -C src ...` for code changes.

Services (`bin/status` shows them): `app` (nginx), `phpfpm` (PHP, where `bin/cli` runs),
`phpfpm-xdebug` (PHP with Xdebug), `db` (MariaDB/MySQL, host `db`), `redis` (Valkey/Redis),
`opensearch`, `rabbitmq`, `mailcatcher` (mail UI on port 1080), `phpmyadmin` (port 8080).

**File sync.** On macOS/Windows the default `compose.dev.yaml` only mounts some paths to the host:
`app/code`, `app/design`, `app/etc`, `generated`, `var`, `composer.json`, `composer.lock`.
`vendor/` and the rest exist only in the container: read them with `bin/clinotty cat vendor/...`
or copy them out with `bin/copyfromcontainer vendor`. On Linux, `compose.dev.yaml` usually mounts
all of `./src` (check for `./src:/var/www/html` in it), so everything is visible on the host.

## Common tasks

| Task | Command |
|---|---|
| Any Magento CLI command | `bin/magento <command>` |
| Flush / clean cache | `bin/magento cache:flush` or `bin/cache-clean <type> ...` |
| Reindex | `bin/magento indexer:reindex` |
| Enable a module | `bin/magento module:enable Vendor_Module` then `bin/magento setup:upgrade` |
| Run setup:upgrade | `bin/magento setup:upgrade` |
| Compile DI | `bin/magento setup:di:compile` |
| Deploy static content | `bin/magento setup:static-content:deploy -f` |
| Check deploy mode | `bin/magento deploy:mode:show` |
| Composer | `bin/composer <command>`, e.g. `bin/composer require vendor/package` |
| n98-magerun2 | `bin/n98-magerun2 <command>` |
| Run any command in PHP container | `bin/clinotty <command>` (no TTY), e.g. `bin/clinotty ls var/log` |
| Run a command as root | `bin/rootnotty <command>` |
| Debug a CLI command with Xdebug | `bin/debug-cli <command>`, e.g. `bin/debug-cli bin/magento indexer:reindex` |
| SQL query (read) | `bin/mysql -e "SELECT ..."` or `bin/n98-magerun2 db:query "SELECT ..."` |
| Back up the database | `bin/mysqldump > src/var/backup.sql` (never commit dumps) |
| Container status | `bin/status` |
| Start / stop / restart project containers | `bin/start`, `bin/stop`, `bin/restart` |
| Fix file ownership / permissions | `bin/fixowns`, `bin/fixperms` |
| Frontend tools | `bin/npm`, `bin/node`, `bin/grunt`, `bin/hyva-build` |

Xdebug always runs in its own `phpfpm-xdebug` container. There is nothing to switch on or off:
web requests go there when the `XDEBUG_SESSION` cookie is set, CLI commands via `bin/debug-cli`.

### Logs

`bin/log` runs `tail -f` and never exits, so don't use it. Instead:

- Read the files directly on the host: `src/var/log/` (`system.log`, `exception.log`, `debug.log`)
  and `src/var/report/` (error reports, named by the ID shown in the browser).
- Or from the container: `bin/clinotty tail -n 100 var/log/exception.log`.
- Container logs: `bin/docker-compose logs --tail=100 <service>`, e.g. `phpfpm` or `app`.

### Tests and code quality

| Task | Command |
|---|---|
| Unit tests | `bin/test/unit app/code/Vendor/Module` (path is required) |
| Unit tests with coverage | `bin/test/unit-coverage app/code/Vendor/Module` (report in `dev/tests/unit/report`) |
| Integration tests, one-time setup | `bin/setup-integration-tests` |
| Integration tests | `bin/dev-test-run integration <phpunit args>` (runs in `dev/tests/integration`, so paths are relative to it, e.g. `../../../app/code/Vendor/Module/Test/Integration`) |
| Coding standard | `bin/phpcs app/code/Vendor/Module`, auto-fix with `bin/phpcbf app/code/Vendor/Module` |
| Static analysis | `bin/analyse app/code/Vendor/Module` (PHPStan) |

## Safety

**Safe to run without asking:** `bin/magento` read and cache/index commands, `bin/composer` (except
removing packages), `bin/n98-magerun2`, `bin/cache-clean`, `bin/status`, `bin/start`, `bin/stop`,
`bin/restart`, `bin/mysqldump`, reading logs, tests, `bin/phpcs`, `bin/analyse`.

**Ask the user first:**
- SQL that writes (`INSERT`, `UPDATE`, `DELETE`, `ALTER`, `DROP`, `TRUNCATE`).
- Importing a database (`bin/mysql < dump.sql`): it overwrites the current data.
- `bin/magento setup:upgrade` on a database with data that matters, and Magento or extension
  upgrades. Run `bin/mysqldump > src/var/backup.sql` before, and tell the user where the backup is.
- `bin/magento deploy:mode:set`, `bin/deploy`, `bin/composer remove`, `bin/root`/`bin/rootnotty`
  commands that change the system, `bin/install-php-extensions`.

**Never run unless the user explicitly asks for that exact command:**
- `bin/remove`, `bin/removeall`, `bin/removevolumes`, `bin/removenetwork`: delete containers,
  networks and volumes, including the database.
- `bin/stopall`: stops **every** running Docker container on the machine, not only this project's.
- `bin/setup`: deletes `src/` and reinstalls Magento. `bin/download` needs an empty `src/`.
- `bin/update`: overwrites the Docker config files in the project root.
- The same actions done another way, e.g. `bin/docker-compose down`, `bin/docker-compose rm`,
  or deleting Docker volumes.

If the user asks for one of these in general terms ("remove all containers"), don't choose a
command yourself: show the exact command and what it deletes, and wait for a yes.

**Secrets:** don't print, copy, commit or change `src/app/etc/env.php`, `src/auth.json`,
`~/.composer/auth.json` or `env/*.env`. Read only the values you need.

**Interactive commands** need a TTY and won't work from an agent. Use the alternative:

| Don't use | Use instead |
|---|---|
| `bin/bash`, `bin/cli bash` | `bin/clinotty <command>` |
| `bin/log` | read `src/var/log/` (see Logs) |
| `bin/mysql` with no arguments | `bin/mysql -e "..."` |
| `bin/create-user` | `bin/magento admin:user:create --admin-user=... --admin-password=... --admin-email=... --admin-firstname=... --admin-lastname=...` |
| `bin/devconsole`, `bin/check-dependencies`, `bin/docker-stats`, `bin/hyva-watch` | ask the user to run them |

Commands that need `sudo` (`bin/setup-domain`, `bin/setup-ssl`, `bin/setup-ssl-ca`, `bin/configure-linux`)
will prompt for a password: ask the user to run them.

## Magento gotchas

- Don't edit `generated/`, `pub/static/` or `var/view_preprocessed/`: they are generated.
  Change the source in `app/code` or `app/design` instead.
- `bin/start` runs a cache-clean watcher that clears affected caches when files change. Changes to
  `di.xml`, plugins or constructor arguments can still need `bin/magento cache:flush`; if you get
  errors about generated classes or interceptors, run `bin/magento setup:di:compile`.
- New module, or changes to `db_schema.xml` / data patches: run `bin/magento setup:upgrade`.
- The project is installed in **developer** mode, which generates code and static files on demand.
  Don't switch to production mode unless asked. In production mode, `setup:di:compile` and
  `setup:static-content:deploy` are needed after code changes.
- Files created in the container belong to the `app` user. On "permission denied", run `bin/fixowns`
  and `bin/fixperms`.
