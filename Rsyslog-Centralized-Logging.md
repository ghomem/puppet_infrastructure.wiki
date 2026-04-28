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
````

For a customized server declaration:

```puppet
node 'node_name' {

  include puppet_infrastructure::node_base
  include passwd_common

  $logs_port = 6000

  class { 'puppet_infrastructure::rsyslog_server':
    log_root       => '/mnt/logs',
    port           => $logs_port,
    active_days    => 7,
    retention_days => 7,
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

The server also manages log rotation and retention for the per-host log tree. Active log files stay open for `active_days`, then rotate and are compressed. Compressed rotated files are kept for `retention_days` and then removed.

If `log_root` points to a mounted path outside the standard logging locations, for example under `/mnt`, Ubuntu AppArmor may block rsyslog writes even when normal Unix permissions are correct. In those cases, an explicit AppArmor exception should be declared at node level. This is intentional and is not handled automatically by the class.

Example:

```puppet
$volume_dir = '/mnt/HC_Volume_105433232'
$logs_dir   = "${volume_dir}/logs"

file { '/etc/apparmor.d/local/usr.sbin.rsyslogd':
  ensure  => file,
  owner   => 'root',
  group   => 'root',
  mode    => '0644',
  content => "${logs_dir}/ rw,\n${logs_dir}/** rwk,\n",
  notify  => Exec['reload_rsyslog_apparmor'],
}

exec { 'reload_rsyslog_apparmor':
  command     => '/sbin/apparmor_parser -r /etc/apparmor.d/usr.sbin.rsyslogd',
  refreshonly => true,
  path        => ['/sbin', '/usr/sbin', '/bin', '/usr/bin'],
  notify      => Service['rsyslog'],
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