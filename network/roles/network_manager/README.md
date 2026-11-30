# network_manager

Installs and starts [NetworkManager](https://networkmanager.dev/) and
configures connections with
[community.general.nmcli](https://docs.ansible.com/ansible/latest/collections/community/general/nmcli_module.html).
Connections that change are brought up afterwards, unless they set
`autoconnect: false`. If bringing one up fails, later runs don't retry it.

Debian only. Requires the `community.general` collection.

## Variables

`network_manager.packages` is the list of packages to install. It replaces
the default, so include `network-manager`. The default also installs `ethtool`
and `network-manager-config-connectivity-debian`, which makes NetworkManager
periodically check connectivity against a Debian server.

`network_manager.system_connections` is a dict keyed by connection name. Each
value is a dict of `community.general.nmcli` arguments; `conn_name` is set
from the key and `state` defaults to `present`. A `null` value skips the
connection, e.g. to drop one inherited from `group_vars`. It does not remove
the connection; use `state: absent` for that.

Connections not listed, e.g. NetworkManager's automatic "Wired connection 1",
are left untouched.

    ansible-doc -t role leegarrett.network.network_manager

## Example

```yaml
- hosts: all
  roles:
    - role: leegarrett.network.network_manager
      vars:
        network_manager:
          system_connections:
            uplink:
              ifname: eth0
              method4: auto
              method6: auto
            wireguard:
              type: wireguard
              ifname: wg0
              autoconnect: false
              ip4: 10.69.1.2/24
```
