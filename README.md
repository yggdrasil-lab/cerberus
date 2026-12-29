# Cerberus - Identity, SSO & Secrets

The gatekeeper stack for Yggdrasil. Canonical identity, SSO (OIDC and Embedded Outpost Traefik forward-auth), and directory services run via Authentik, with Vaultwarden for password management. Legacy Authelia and LLDAP services remain deployed temporarily pending Auth Migration completion.

```mermaid
flowchart LR
    User --> Traefik
    Traefik --> AuthentikServer[authentik-server]
    AuthentikServer --> AuthentikPostgres[(authentik-postgres)]
    AuthentikWorker[authentik-worker] --> AuthentikPostgres
    AuthentikLDAP[authentik-ldap] --> AuthentikServer
    Traefik --> Vaultwarden[vaultwarden]
    Traefik -. legacy .-> Authelia[authelia]
    Authelia --> LLDAP[(lldap)]
    Authelia --> AutheliaPostgres[(authelia-postgres)]
    Authelia --> AutheliaRedis[(authelia-redis)]
```

## Services

| Service | Role |
|---|---|
| authentik-server | Canonical SSO identity provider (OIDC and Embedded Outpost Traefik forward-auth) |
| authentik-worker | Authentik background task processing |
| authentik-ldap | Authentik LDAP outpost for directory integration |
| authentik-postgres | Authentik PostgreSQL database |
| vaultwarden | Bitwarden-compatible password manager (Muspelheim) |
| authelia | Legacy SSO identity provider (temporary, pending Auth Migration completion) |
| lldap | Legacy lightweight LDAP user directory (temporary, pending Auth Migration completion) |
| authelia-postgres | Legacy Authelia PostgreSQL database (temporary, pending Auth Migration completion) |
| authelia-redis | Legacy Authelia Redis session cache (temporary, pending Auth Migration completion) |

## Deploy

```bash
DOCKER_HOST=ssh://gaia docker stack deploy -c docker-compose.yml cerberus
```

CI/CD runs via GitHub Actions on a self-hosted runner.

## Documentation

Full architecture, backup strategy, volume layout, and OIDC client configuration: see [Cerberus Stack](../../second-brain/Areas/90-Infrastructure/Cerberus/Cerberus%20Stack.md) in the vault (`Areas/90-Infrastructure/Cerberus/Cerberus Stack.md`).
