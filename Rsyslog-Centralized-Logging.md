# Rsyslog Classes

Two classes provide the simplified TLS-based central logging setup:

* **`puppet_infrastructure::rsyslog_server`** – runs the central listener.
* **`puppet_infrastructure::rsyslog_client`** – forwards local logs to that listener.

The defaults are enough for the standard case. The examples below show both the simple and the more customized declarations.

---

## Server node declaration

For a simple node declaration that uses all the defaults:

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

For a more customized declaration:

```puppet
node 'node_name' {

  include puppet_infrastructure::node_base
  include passwd_common

  $logs_port = 6000

  class { 'puppet_infrastructure::rsyslog_server':
    log_root => '/mnt/logs',
    port     => $logs_port,
  }

  firewall { '201 accept rsyslog':
    proto  => 'tcp',
    dport  => $logs_port,
    action => 'accept',
  }
}
```

The server class installs `rsyslog` and `rsyslog-gnutls`, copies the node’s Puppet CA, certificate and key into `/etc/rsyslog.d/tls`, and starts a TLS-only listener that accepts any certificate signed by the Puppet CA.

The server class no longer supports self-forwarding. That logic was removed to avoid recursive logging loops on the log hub itself.

If `log_root` points outside the standard logging paths, for example to a mounted volume under `/mnt`, the rsyslog AppArmor profile may block writes even when normal Unix permissions are correct. In those cases, the AppArmor exception should be declared explicitly in the node declaration or another host-specific layer. This is intentional and is not handled automatically by the class, because it is a broad permission and should be applied only where needed.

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
node 'ubuntu24-test' {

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

---

## Operational notes

* Certificates are refreshed automatically by Puppet.
* If `log_root` points to a mount, make sure the mount is active before rsyslog starts.
* If `log_root` points to a path under `/mnt` or another non-standard location, AppArmor may require an explicit host-level exception.
* The server’s own local logs may also appear under the same host-based tree, using the server’s own hostname.
