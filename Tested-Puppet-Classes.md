| File | Tested for 22.04 | Tested for 24.04 | Comment |
| -----|------------------|------------------|---------|
| backup.pp | YES | NO | Indirectly via puppet_backup and sysmon_backup |
| backup_rsnapshot.pp | NO | YES | |
| backup_rsnapshot_pre.pp | NO | YES | |
| caching_nameserver.pp | YES | NO | Indirectly via network_vpn |
| dns_client.pp | YES | YES | Indirectly via node_base |
| docker_container.pp | YES | YES | |
| extra_packages_el.pp | YES | NO | |
| filesystem_apt.pp | YES | YES | Indirectly via node_base |
| filesystem_base.pp | YES | YES | Indirectly via node_base |
| filesystem_base_desktop.pp | NO | NO | |
| filesystem_lib64.pp | YES | YES | Indirectly via node_base |
| filesystem_sec.pp | YES | YES | Indirectly via node_base |
| filesystem_yum.pp | YES | NO | |
| firewall.pp | YES | NO | |
| firewall_addon_caching_nameserver.pp | YES | NO | Indirectly via network_vpn |
| firewall_addon_hosting.pp | NO | NO | |
| firewall_addon_openvpn_server.pp | YES | NO | Indirectly via network_vpn |
| firewall_addon_web.pp | YES | NO | |
| firewall_addon_xrdp.pp | NO | NO | |
| firewall_ipv6_drop.pp | YES | YES | Indirectly via node_base |
| firewall_ipv6_drop_policy.pp | NO | NO | |
| firewall_secure.pp | YES | YES | Indirectly via node_base |
| firewall_secure_extra.pp | YES | NO | |
| hashman_base.pp | YES | NO | |
| hashman_web.pp | YES | NO | |
| hello_world_flask.pp | YES | NO | |
| hello_world_flask_common.pp | YES | NO | |
| letsencrypt_base.pp | YES | NO | |
| letsencrypt_certificate.pp | YES | NO | |
| linux_policies_common.pp | YES | NO | |
| linux_policies_user.pp | YES | NO | |
| mount_shares_desktop.pp | NO | NO | |
| mysql_server.pp | YES | YES | |
| network_dhcp.pp | YES | NO | |
| network_static.pp | NO | NO | |
| network_vpn.pp | YES | NO | |
| nginx_base.pp | YES | YES | |
| nginx_default_removal.pp | YES | YES | Indirectly via nginx_frontend |
| nginx_frontend.pp | YES | YES | |
| nginx_frontend_domain.pp | YES | YES | |
| nginx_frontend_mail.pp | NO | NO | |
| nginx_proxy_smtp_auth_ppa.pp | NO | NO | |
| nginx_static.pp | YES | YES | |
| nginx_static_domain.pp | YES | NO | |
| node_base.pp | YES | YES | |
| node_base_desktop.pp | NO | NO | |
| node_base_domain_desktop.pp | NO | NO | |
| openvpn_domain.pp | YES | NO | |
| openvpn_nm_connection.pp | NO | NO | |
| openvpn_server.pp | YES | YES | |
| openvpn_set_vpn_passwd_file.pp | NO | NO | |
| packages_base.pp | YES | YES | Indirectly via node_base |
| postfix_smtp_base.pp | YES | NO | |
| postfix_smtp_base_config_file.pp | YES | NO | |
| postfix_smtp_node.pp | YES | NO | |
| puppet_backup.pp | YES | NO | |
| puppet_boot_run.pp | NO | NO | |
| puppet_commush.pp | YES | NO | |
| puppet_reports_cleanup.pp | YES | NO | |
| rsyslog_base.pp | NO | NO | |
| rsyslog_client.pp | NO | NO | |
| rsyslog_server.pp | NO | NO | |
| sftp_only.pp | NO | NO | |
| ssh_secure.pp | YES | YES | Indirectly via node_base |
| ssl_base.pp | YES | YES | Indirectly via ssl_nginx_domain and nginx_frontend |
| ssl_nginx.pp | YES | NO | |
| ssl_nginx_domain.pp | YES | YES | Indirectly via nginx_frontend |
| ssl_postfix.pp | YES | NO | |
| sync.pp | NO | YES | |
| sysmon_backup.pp | YES | NO | |
| sysmon_base.pp | YES | YES | Indirectly via node_base |
| sysmon_fs_health.pp | NO | NO | |
| sysmon_integrity_master.pp | NO | NO | |
| sysmon_integrity_node.pp | NO | NO | |
| sysmon_mysqldump_health.pp | NO | NO | |
| sysmon_puppet_cert_status.pp | YES | NO | |
| user.pp | YES | YES | |
| user_base.pp | YES | YES | Indirectly via user |
| user_desktop.pp | NO | NO | |
| user_desktop_sudoer.pp | NO | NO | |
| user_kde_lock_screen.pp | NO | NO | |
| user_kde_lock_screen_common.pp | NO | NO | |
| user_lock.pp | NO | NO | |
| user_samba.pp | NO | NO | |
| user_sudoer.pp | YES | NO | |
| user_sysmon.pp | YES | NO | |
| users_sudoers.pp | YES | NO | |

## Stats

| | 22.04 | 24.04 | Overall |
|-|-------|-------|---------|
| Tested | 57 / 87 | 26 / 87 | 60 / 87 |
| Coverage | 65% | 29% | 68% |
