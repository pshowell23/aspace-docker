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

## Files

- `Dockerfile.2x` — ArchivesSpace 2.x line (build args `ASPACE_VERSION`, `CONNECTOR_URL`).
- `Dockerfile` — original single-instance image, kept until Phase 1.5 is finished.
- `docker-compose.yml` — shared compose: restart policy, healthcheck, log caps, memory/CPU limits.
- `.env.example` — template for per-instance settings.

## Tech involved

- Ubuntu 18.04 / OpenJDK 8
- ArchivesSpace v2.8.1
- MySQL 8.4 on the host (JDBC connector under test; control is 8.0.26)

## Notes

On [Docker Hub](https://hub.docker.com/r/pshowell23/aspace-docker)
Used [this repo](https://gitlab.msu.edu/msu-libraries/public/archivesspace-docker/-/tree/master) for inspiration.
