# Moved to caddy-plugins

Development has moved to **[gsmlg-dev/caddy-plugins](https://github.com/gsmlg-dev/caddy-plugins)**.

- New location: [adminui](https://github.com/gsmlg-dev/caddy-plugins/tree/main/adminui).
- New Go package: `github.com/gsmlg-dev/caddy-plugins/adminui`.
- Build instructions and maintained documentation: [plugin README](https://github.com/gsmlg-dev/caddy-plugins/blob/main/adminui/README.md).
- The Caddy module ID and existing configuration names are preserved; update Go imports and xcaddy paths when switching.

The new monorepo is currently **private** and requires access. This repository's
existing source, tags and history remain available as historical references.
Please use the new repository for further development.

---

## Historical README

# caddy-admin-ui

Add a caddy http directive to serve a web ui for admin api.

## How to use

Build caddy with this package

```bash
xcaddy build --with github.com/gsmlg-dev/caddy-admin-ui@main
```

Add a http config

```
{
        admin localhost:2021
}

:2022 {
    route {
        caddy_admin_ui
        reverse_proxy localhost:2021 {
            header_up Host localhost:2021
        }
    }
}
```

## Feature

- Show Server Config
- Show Upstream
- Convert Server Config and Save Config to Server
- View Metrics from "/metrics"
- Web Shell

## Screenshots
