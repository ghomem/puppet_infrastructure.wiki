# Rsyslog Classes

Two classes ship our minimal TLS-forwarding setup:

* **`puppet_infrastructure::rsyslog_server`** – runs the central listener.
* **`puppet_infrastructure::rsyslog_client`** – forwards every local log to that listener.

The defaults work out of the box; every setting below is optional.

---

## Server node declaration

For a simple node declaration that uses all the defaults, simply include the class as such:

```puppet
# logs land under /var/log/hosts/…
node 'node_name' {

  # Basic desirable configuration for a generic Ubuntu node
  include puppet_infrastructure::node_base
  include passwd_common
  include puppet_infrastructure::rsyslog_server
  firewall { '201 accept rsyslog': proto  => 'tcp', dport  => 6514, action => 'accept', }
}
```

For a more customized declaration, you can specify the following variables:

```puppet
node 'node_name' {

  # Basic desirable configuration for a generic Ubuntu node
  include puppet_infrastructure::node_base
  include passwd_common

  # logs on a mounted volume and the hub forwards its own lines too
  class { 'puppet_infrastructure::rsyslog_server':
    log_root     => '/mnt/logs',   # directory is created + chown syslog
    port         => 6000,     # listener port (default 6514)
    self_forward => true,     # hub forwards to itself
  }
  firewall { '201 accept rsyslog': proto  => 'tcp', dport  => 6514, action => 'accept', }

}
```

The class installs rsyslog+gnutls, copies the node’s Puppet cert/key/CA to `/etc/rsyslog.d/tls` and starts a TLS‑only listener that accepts any certificate signed by the Puppet CA.

---

## Client declaration

For a simple node declaration for the client, refer to the following:

```puppet
node 'node_name' {

  # Basic desirable configuration for a generic Ubuntu node
  include puppet_infrastructure::node_base
  include passwd_common

  class { 'puppet_infrastructure::rsyslog_client':
    target => 'logserver.example.com',
  }

}
```

For additional customization, you can use the following node declaration as an example:

```puppet
node 'ubuntu24-test' {

  # Basic desirable configuration for a generic Ubuntu node
  include puppet_infrastructure::node_base
  include passwd_common

  # strict name check + fail‑over hub
  class { 'puppet_infrastructure::rsyslog_client':
    target      => 'logserver.example.com',
    port        => 6514,
    check_names => true,                # CN must match host name
    failover    => 'loghub-backup.example.net',
  }

}

```

The client copies its own cert/key/CA to `/etc/rsyslog.d/tls`, creates a
forwarding config and restarts rsyslog. All facilities, all priorities are
sent over encrypted TCP; if the primary hub is unreachable the fail-over
block becomes active automatically.

---

## Operational notes

* Certificates are refreshed automatically by Puppet.
* If `log_root` points to a mount, be sure the mount is active before rsyslog
  starts; the class prepares the directory tree but cannot mount filesystems.