# Meterya

Meterya helps you track household energy consumption and costs. This repository brings together parent issues that coordinate work across Meterya components and provides example files for installation with Docker Compose.

## Local authentication without Keycloak

Use `compose.local.yaml`, `Caddyfile.local` and `postgres/init-local.sh` for a **fresh** installation with API and web images that support local authentication. Keep the existing HTTPS proxy in front of the loopback gateway. Use a separate environment file with `GHCR_OWNER`, `API_TAG`, `APP_TAG`, `PUBLIC_HOST`, `POSTGRES_PASSWORD`, a URL-safe `APP_DB_PASSWORD`, `AUTH_ENCRYPTION_KEY`, `SMTP_ADDR` (host:port), `SMTP_FROM` and optional `SMTP_USER` and `SMTP_PASSWORD`. SMTP requires STARTTLS. Generate the encryption key once with `openssl rand -base64 32 | tr -d '=\n'` and store it securely outside Git. Use a separate wrapping key for authentication backups. The application export excludes credentials.

```sh
docker compose --env-file .env.local -f compose.local.yaml config --quiet
docker compose --env-file .env.local -f compose.local.yaml up -d
docker compose --env-file .env.local -f compose.local.yaml exec api meterya bootstrap --name Household --email admin@example.com
```

Wait for API readiness before running bootstrap. The 15-minute setup link verifies the first administrator's mailbox. Set a password and confirm TOTP, then sign in separately with a fresh code. Rerunning bootstrap replaces a pending link and fails once initialized. Operator backup and restore permissions require explicit `OPERATOR_SUBJECT`. This configuration uses its own Compose project and database volume. It does not migrate Keycloak accounts. Stop any other gateway using port 8080 before deploying on the same host.

### Backup and restore without Keycloak

Use the same image version and public origin throughout. Save the operator subject separately. Pause changes and export the application through the operator account with MFA. The encrypted authentication archive includes the runtime key. Generate a different 32-byte random key in unpadded standard base64 and keep it outside the archive storage. Only the CLI should see this wrapping key. The examples assume private directories accessible to container UID 10001.

```sh
dc() { docker compose --env-file .env.local -f compose.local.yaml "$@"; }
archive() {
  dc run --rm --no-deps -v /private/backup.key:/backup.key:ro -v /archive:/archive \
    -e AUTH_BACKUP_KEY_FILE=/backup.key api "$@"
}
archive auth-backup -file /archive/local.enc
```

On an isolated **new** installation, omit the inline key, set `AUTH_ENCRYPTION_KEY_FILE=/run/secrets/runtime.key` and restore the original `OPERATOR_SUBJECT`. Start only PostgreSQL and wait for readiness. Skip administrator bootstrap.

```sh
dc up -d --wait postgres
archive auth-restore -file /archive/local.enc
dc run --rm --no-deps -v /private/backup.key:/backup.key:ro -v /archive:/archive:ro \
  -v /private/runtime:/output -e AUTH_BACKUP_KEY_FILE=/backup.key api \
  auth-restore -file /archive/local.enc -confirm -key-out /output/runtime.key
```

Save this override as `runtime.yaml` and include it on subsequent starts. Mount only the restored key in the server.

```yaml
services:
  api:
    volumes:
      - /private/runtime/runtime.key:/run/secrets/runtime.key:ro
```

Run `dc -f runtime.yaml up -d`. Sign in with the original operator password and MFA, validate and restore the matching application backup, then sign in again. Verify workspace access and reconcile revoked factors, changed passwords and used recovery codes since the snapshot before reopening the service. No session transfers to the new instance.

## Migrate an existing Keycloak installation

Review the [rehearsal results and outstanding release gates](keycloak-rehearsal.md) before scheduling production cutover.

Follow the [API migration runbook](https://github.com/roman-kiefer/meterya-api#migrate-multiple-keycloak-users) before enabling `compose.bridge.yaml`. Back up PostgreSQL and Keycloak, configure the dedicated password and WebAuthn client, set the encryption key and select exact subjects with `AUTH_MIGRATION_SUBJECTS`. Use matching releases that support bridge mode.

Run these commands in the existing Compose project after stopping all API replicas.

```sh
docker compose -f compose.yaml -f compose.bridge.yaml config --quiet
docker compose -f compose.yaml -f compose.bridge.yaml run --rm --no-deps api auth-migration -action begin -confirm
docker compose -f compose.yaml -f compose.bridge.yaml up -d api
docker compose -f compose.yaml -f compose.bridge.yaml exec api meterya auth-migration
```

Keep the same PostgreSQL volume, public origin, operator subject and encryption key through cutover and rollback. The fresh installation file defaults to a separate project named `meterya-local`. Override the project name with `-p` and verify the volume mapping before using it for an existing installation. Keep the realm and bridge configuration available for rollback. Rollback restores mixed operation and retains local MFA for migrated users.

## Installation with Keycloak

- Prepare a Linux server with Docker Engine, the Docker Compose plugin, OpenSSL, and Caddy running on the host. Point your domain to the server, allow ports 80 and 443, and have SMTP credentials ready.
- Copy the repository's installation files to the server, keeping the `postgres` and `realm` subdirectories.
- Configure the included `.env` with your domain, image versions, SMTP settings, and unique passwords and secrets. Keep your configured `.env` private.
- Validate and start the services: `docker compose config --quiet`, `docker compose pull`, `docker compose up -d`, then `docker compose ps`.
- Configure the host Caddy for HTTPS, forwarding your domain to `127.0.0.1:8080`, and check `/health/ready` through your public HTTPS address.
- Follow the installation guide to create the first administrator and workspace, then restore the restriction on public access to the Keycloak administration interface.

## Documentation

See the [full installation guide](https://meterya.com/en/installation/) for configuration details, administrator setup, updates, and backups.

## Community

See the [contribution guide](CONTRIBUTING.md), [security policy](SECURITY.md), and
[accessibility information](ACCESSIBILITY.md). Please follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## License

Licensed under [AGPL-3.0-only](LICENSE). Copyright (c) 2026 Meterya contributors.
