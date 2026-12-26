# PALNI ArchivesSpace Docker Image

One shared compose file runs every institution. Each instance gets its own env file
and its `INSTITUTION` value names the compose project.

## Start an instance

1. Create the MySQL database and user per the
   [ArchivesSpace instructions](https://archivesspace.github.io/tech-docs/provisioning/mysql.html).
   The server needs `log_bin_trust_function_creators=1`.
2. `cp .env.example .env.<name>` and fill in `INSTITUTION`, DB name/user/password and unique ports.
   `INSTITUTION` must match the nginx path (`/<institution>/staff`) and names the compose project.
   `.env.*` files are git-ignored; never commit them.
3. `docker compose --env-file .env.<name> build`
4. `docker compose --env-file .env.<name> up -d`
5. `docker compose --env-file .env.<name> ps` should show the container as healthy (allow a few minutes on first boot).

Every compose command (`ps`, `logs`, `down`, ...) needs `--env-file .env.<name>`.

## Customizing text per institution

ArchivesSpace's own locale files are used as shipped, so they always match the version in the image.
To change public-interface text for one institution, create a small YAML file with only the keys you
change and point `LOCALE_FILE` at it (absolute path) in that institution's env file:

```yaml
en:
  brand:
    title: Example University Archives
```

It is mounted read-only as the `local` plugin's public locale (`plugins/local/public/locales/en.yml`).
Restart the instance after editing (`docker compose --env-file .env.<name> restart`); if an edit does not
show up, use `up -d --force-recreate`. Do not copy the whole stock `en.yml` into it.

## Reusing existing volumes; disabling the public interface

- A new instance gets volumes named `<INSTITUTION>_aspace_data` and `<INSTITUTION>_aspace_logs`. To keep an
  instance's existing volumes (check `docker volume ls`), set `DATA_VOLUME` and `LOGS_VOLUME` in its env file.
  Never start an instance against a volume name you have not checked: Compose creates it empty if it is missing.
- Set `ENABLE_PUBLIC=false` for an institution that does not use the public interface (it defaults to true).

## Changing the version of a 3.x instance

The Solr volume name includes `ASPACE_VERSION`, so a new version starts with an empty index.
ArchivesSpace must also be told to reindex. Back up the database first, then change
`ASPACE_VERSION` in the env file and run:

```bash
docker compose --env-file $E build
docker compose --env-file $E down
docker compose --env-file $E run --rm --no-deps --entrypoint bash aspace -c 'rm -rf /archivesspace/data/indexer_state /archivesspace/data/indexer_pui_state'
docker compose --env-file $E up -d
```

Do not set `SOLR_VOLUME` to a volume created by a different version.

## Files

- `Dockerfile.2x` — ArchivesSpace 2.x line (build args `ASPACE_VERSION`, `CONNECTOR_URL`).
- `docker-compose.yml` — shared compose: restart policy, healthcheck, log caps, memory/CPU limits.
- `.env.example` — template for per-instance settings.
- `configuration/locale-override.yml` — empty default for the text-override mount (see below).
- `Dockerfile.3x`, `docker-compose.solr.yml`, `solr/` — 3.x line with external Solr. Set `COMPOSE_FILE`,
  `ASPACE_VERSION` and `SOLR_PORT` in the env file (see `.env.example`).

## Tech involved

- Ubuntu 18.04 / OpenJDK 8
- ArchivesSpace v2.8.1
- MySQL 8.4 on the host (JDBC connector under test; control is 8.0.26)

## Notes

On [Docker Hub](https://hub.docker.com/r/pshowell23/aspace-docker)
Used [this repo](https://gitlab.msu.edu/msu-libraries/public/archivesspace-docker/-/tree/master) for inspiration.
