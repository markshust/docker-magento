# AGENTS.md

This is a [docker-magento](https://github.com/markshust/docker-magento) project. Magento, PHP, Composer,
Node and MySQL run inside Docker containers.

## Running commands

- Run everything through the `bin/` helpers, from the project root (the directory with `bin/` and `compose.yaml`).
- Never run `php`, `composer`, `mysql`, `node`, `npm` or `src/bin/magento` on the host.
- Don't use raw `docker exec` or `docker compose`. Use `bin/clinotty <command>` for the PHP container and
  `bin/docker-compose` for anything else, so the right compose files are loaded.
- `src/` on the host is `/var/www/html` in the containers. Paths passed to helpers leave out `src/`,
  e.g. `bin/phpcs app/code/Vendor/Module`.
- On macOS and Windows only some of `src/` is synced (see `compose.dev.yaml`). Read the rest from the
  container, e.g. `bin/clinotty cat vendor/...`.
- Put Docker changes in `compose.override.yaml`. `bin/update` overwrites the other compose files.

| Task | Command |
|---|---|
| Magento CLI, Composer | `bin/magento <command>`, `bin/composer <command>` |
| SQL query | `bin/mysql -e "SELECT ..."` |
| Back up the database | `bin/mysqldump > src/var/backup.sql` |
| Unit tests | `bin/test/unit app/code/Vendor/Module` |
| Integration tests | `bin/setup-integration-tests` once, then `bin/dev-test-run integration <phpunit args>` |
| Coding standard, static analysis | `bin/phpcs <path>`, `bin/phpcbf <path>`, `bin/analyse <path>` |
| Debug a CLI command with Xdebug | `bin/debug-cli <command>` |
| Magento logs | read `src/var/log/` and `src/var/report/` |
| Container logs | `bin/docker-compose logs --tail=100 <service>` |

These wait for input or never exit, so don't run them: `bin/bash`, `bin/log`, `bin/create-user`
(use `bin/magento admin:user:create` with options), `bin/mysql` without `-e`. Ask the user to run anything that
needs `sudo`, such as `bin/setup-domain` and `bin/setup-ssl`.

## Safety

Ask first, and offer a database backup, before SQL that writes, importing a database, or running
`bin/magento setup:upgrade` on data that matters.

Never run these, or do the same thing another way (e.g. `bin/docker-compose down -v`), unless the user asks for
that exact command. If the request is general ("remove all containers"), show the command and what it deletes, then wait:

- `bin/setup`: deletes `src/` and reinstalls Magento.
- `bin/remove`, `bin/removevolumes`, `bin/removenetwork`, `bin/removeall`: delete containers, networks and
  volumes, including the database.
- `bin/stopall`: stops every running container on the machine, not only this project's.
- `bin/update`: overwrites the Docker config files in the project root.

Don't print, commit or change secrets: `src/app/etc/env.php`, `src/auth.json`, `~/.composer/auth.json`, `env/*.env`.
