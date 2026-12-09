# uptime_kuma

Runs [Uptime Kuma](https://github.com/louislam/uptime-kuma) v2, a self-hosted
monitoring tool with status pages, as a docker compose project. The role only
deploys the container. Monitors, notifications, status pages and settings live
in Uptime Kuma's database and are managed in its web UI.

Requires privilege escalation, Docker Engine with the compose plugin on the
target (e.g. from `leegarrett.virtualization.docker`), and the
`community.docker` collection on the controller. The container uses the host
network and listens on `127.0.0.1:3001` only, so put a reverse proxy such as
`leegarrett.web.caddy` in front of it.

## Variables

Everything lives under `uptime_kuma.docker`:

- `compose` is the full content of `compose.yaml`. The default runs a single
  `uptime-kuma` service. Change its `environment` for other
  [settings](https://github.com/louislam/uptime-kuma/wiki/Environment-Variables),
  such as a different listen address or port.
- `project_src` is the project directory on the target. Application data is
  kept in its `data/` subdirectory.

Read the documented options with `ansible-doc`:

    ansible-doc -t role leegarrett.web.uptime_kuma

Overriding single keys inside `compose` and keeping the rest of the default
requires `hash_behaviour = merge`. Under Ansible's default `replace` behaviour,
pass the whole `uptime_kuma` dict. Lists such as `volumes` are always replaced,
never merged.

## Notes

- The first visitor to the web UI runs the setup wizard: they choose the
  database backend (embedded MariaDB or SQLite) and create the admin account.
  Finish the setup before you expose the site.
- The image is pulled only when it's missing (`pull_policy: missing`), so
  re-running the role doesn't update it.
- In check mode, the container is not pulled or started.

## Example

```yaml
- hosts: monitoring
  roles:
    - role: leegarrett.virtualization.docker
    - role: leegarrett.web.uptime_kuma
    - role: leegarrett.web.caddy
      vars:
        caddy:
          sites:
            - address: status.example.org
              upstream: 127.0.0.1:3001
```
