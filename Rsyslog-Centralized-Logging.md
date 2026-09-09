# Rsyslog Classes

Two classes provide the simplified TLS-based central logging setup:

* **`puppet_infrastructure::rsyslog_server`** – runs the central listener.
* **`puppet_infrastructure::rsyslog_client`** – forwards local logs to that listener.

The defaults cover the standard case. The examples below show both the simple and the customized declarations.

---

## Server node declaration

For a simple server declaration that uses the defaults:

```puppet
# logs land under /var/log/hosts/...
node 'node_name' {

  include puppet_infrastructure::node_base
  include passwd_common

  include puppet_infrastructure::rsyslog_server

  firewall { '201 accept rsyslog':
    proto  => 'tcp',
    dport  => 6514,
    action => 'accept',
  }
}
```

For a customized server declaration:

```puppet
node 'node_name' {

  include puppet_infrastructure::node_base
  include passwd_common

  $logs_port = 6000

  class { 'puppet_infrastructure::rsyslog_server':
    log_root         => '/mnt/logs',
    port             => $logs_port,
    active_days      => 7,
    retention_days   => 7,
    rotation_hour    => 0,
    rotation_minute  => 0,
    retention_hour   => 3,
    retention_minute => 17,
  }

  firewall { '201 accept rsyslog':
    proto  => 'tcp',
    dport  => $logs_port,
    action => 'accept',
  }
}
```

The server class installs `rsyslog` and `rsyslog-gnutls`, copies the node’s Puppet CA, certificate and key into `/etc/rsyslog.d/tls`, and starts a TLS-only listener that accepts any certificate signed by the Puppet CA.

Server-side self-forwarding is intentionally not supported. It was removed to avoid recursive logging loops on the log hub.

The server also manages log rotation and retention for the per-host log tree.

Active `.log` files rotate **daily**, independently of how recently they were written to. Rotated files use logrotate’s normal date suffix format, for example:

```text
puppet-agent.log
puppet-agent.log-20260904
puppet-agent.log-20260904.gz
```

The retention lifecycle is:

```text
active .log
    ↓ daily rotation
rotated clear-text log
    ↓ after active_days
compressed .gz log
    ↓ after retention_days
deleted
```

`active_days` therefore controls how long already-rotated logs remain available as clear text. It does **not** delay rotation of the active log.

Compression and deletion are handled by the Puppet-managed `rsyslog-hosts-retention.sh` helper. The rotation date embedded in the filename is used to decide when a clear-text rotated log is old enough to compress. When compression happens, the resulting `.gz` file receives a fresh timestamp, and `retention_days` is measured from that compression time.

The rotation and retention schedules are configurable:

* `rotation_hour` – hour when the system `logrotate.timer` runs. Default: `0`.
* `rotation_minute` – minute when the system `logrotate.timer` runs. Default: `0`.
* `retention_hour` – hour when the rsyslog retention/compression job runs. Default: `3`.
* `retention_minute` – minute when the rsyslog retention/compression job runs. Default: `17`.

With the defaults, rotation runs at **00:00** and the retention/compression job runs at **03:17**.

The server class manages a systemd override for the machine-wide `logrotate.timer`. This means changing `rotation_hour` or `rotation_minute` changes the execution time of the global logrotate timer on that machine, not only the rsyslog-hosts configuration.

If `log_root` points to a mounted path outside the standard logging locations, for example under `/mnt`, Ubuntu AppArmor may block rsyslog writes even when normal Unix permissions are correct. In those cases, an explicit AppArmor exception should be declared at node level. This is intentional and is not handled automatically by the class.

Example:

```puppet
node 'node_name' {
  $volume_dir = '/mnt/HC_Volume_105433232'
  $logs_dir   = "${volume_dir}/logs"

  include puppet_infrastructure::node_base
  include passwd_common

  class { 'puppet_infrastructure::rsyslog_apparmor_exception':
    logs_dir => $logs_dir,
  }

  class { 'puppet_infrastructure::rsyslog_server':
    log_root         => $logs_dir,
    port             => 6000,
    active_days      => 7,
    retention_days   => 7,
    rotation_hour    => 0,
    rotation_minute  => 0,
    retention_hour   => 3,
    retention_minute => 17,
  }
}
```

---

## Client node declaration

For a simple client declaration:

```puppet
node 'node_name' {

  include puppet_infrastructure::node_base
  include passwd_common

  class { 'puppet_infrastructure::rsyslog_client':
    target => 'logserver.example.com',
  }

}
```

For a more customized client declaration:

```puppet
node 'node_name' {

  include puppet_infrastructure::node_base
  include passwd_common

  class { 'puppet_infrastructure::rsyslog_client':
    target      => 'logserver.example.com',
    target_ip   => '192.0.2.10',
    port        => 6514,
    check_names => true,
    failover    => 'loghub-backup.example.net',
    failover_ip => '192.0.2.11',
  }

}
```

The client class copies the node’s Puppet CA, certificate and key into `/etc/rsyslog.d/tls`, creates the forwarding configuration and restarts rsyslog. All facilities and all priorities are sent over encrypted TCP. If a failover server is defined, rsyslog automatically switches to it whenever the primary destination is unavailable.

The `target_ip` and `failover_ip` parameters are optional. They are only needed when you want Puppet to manage `/etc/hosts` entries for those destinations instead of relying on DNS.

For Puppet masters acting as rsyslog clients, the SSL directory usually differs from the normal agent path. In those cases, use `ssldir_override`.

Example:

```puppet
class { 'puppet_infrastructure::rsyslog_client':
  target          => 'logs.mdops.es',
  port            => 6000,
  ssldir_override => '/etc/puppetlabs/puppet/ssl',
}
```

---

## Operational notes

* Certificates are refreshed automatically by Puppet.
* If `log_root` points to a mount, make sure the mount is active before rsyslog starts.
* If `log_root` points to a path under `/mnt` or another non-standard location, AppArmor may require an explicit node-level exception.
* The log server’s own local logs can also appear under the same host-based tree, using the server’s own hostname.
* Rotation is time-based, not size-based.
* Active logs rotate daily; `active_days` controls how long rotated logs remain clear text before compression.
* `retention_days` controls how long compressed logs are retained after compression.
* Changing `rotation_hour` or `rotation_minute` changes the machine-wide `logrotate.timer` schedule.
