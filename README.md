# Collection layout

This is the proposed grouping of all the roles that haven't been
migrated from my personal repo to this repo yet:

| Collection                | Roles                                                                                              | Depends on           |
|---------------------------|----------------------------------------------------------------------------------------------------|----------------------|
| leegarrett.mail           | apt_rspamd, dovecot, nullmailer, postfix, rspamd                                                   | leegarrett.databases |
| leegarrett.databases      | autopostgresqlbackup, postgresql, redis                                                            |                      |
| leegarrett.web            | apache2, apache2_php_fpm, apt_collaboraoffice, certbot, haproxy, nextcloud, php_fpm                | leegarrett.databases |
| leegarrett.network        | tor, unbound, wireguard_server                                                                     |                      |
| leegarrett.security       | server_hardening                                                                                   |                      |
| leegarrett.debian_dev     | apt_pyxian, git_buildpackage, mini_dinstall, pyxian, sbuild                                        |                      |
| leegarrett.debian         | borgmatic                                                                                          |                      |
| leegarrett.desktop        | gnome, kodi, nextcloud_desktop, noise_suppression, vscode_continue_langdock                        |                      |
| leegarrett.hardware       | chameleon_mini, hp_color_laserjet_mfp_m277dw, physical_host, proxmark3, smartd, thinkpad_t490, zfs |                      |
| leegarrett.virtualization | apt_docker, qemu_guest, qemu_host                                                                  |                      |
| leegarrett.games          | ark, quake, retroarch, steamcmd                                                                    |                      |
| leegarrett.windows        | apply_win_updates, win_firefox                                                                     |                      |
| leegarrett.services       | home_assistant, irssi_bouncer, samba, vllm                                                         |                      |

`leegarrett.services` is a catch-all and may be split up later.
