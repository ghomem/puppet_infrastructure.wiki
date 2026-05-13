# Desktop Configuration with Puppet

This page documents the Puppet classes used to manage Ubuntu and Kubuntu desktop machines.

The desktop baseline currently covers:

* central log forwarding with `rsyslog_client`;
* local firewall enforcement with `firewall_secure`;
* desktop-safe IPv6 input/forward drop policy with IPv6 loopback allowed;
* firewall persistence through `iptables-persistent` / `netfilter-persistent`;
* GNOME screen lock policy for Ubuntu desktops;
* KDE screen lock policy for Kubuntu desktops;
* optional use of the consolidated `node_base_desktop` profile.

The preferred production approach is to apply, where possible, the consolidated desktop profile:

* **`puppet_infrastructure::node_base_desktop`**

For targeted validation or gradual rollout, the same behavior can also be declared class-by-class.

---

## Main desktop classes

The desktop configuration uses the following classes:

* **`puppet_infrastructure::node_base_desktop`** – consolidated desktop baseline for Ubuntu/Kubuntu machines.
* **`puppet_infrastructure::rsyslog_client`** – forwards local logs to the central rsyslog listener.
* **`puppet_infrastructure::firewall_secure`** – manages the IPv4 firewall baseline.
* **`puppet_infrastructure::firewall_ipv6_drop_policy_desktop`** – sets IPv6 `INPUT` and `FORWARD` policies to `DROP`, while allowing IPv6 loopback on `lo`.
* **`puppet_infrastructure::packages_base`** – installs base packages and provides firewall persistence on Ubuntu/Debian through `iptables-persistent` / `netfilter-persistent`.
* **`puppet_infrastructure::filesystem_base_desktop`** – creates the required `/opt/puppet-infrastructure` desktop filesystem layout.
* **`puppet_infrastructure::filesystem_apt`** – installs the managed APT helper scripts.
* **`puppet_infrastructure::gnome_lock_screen`** – manages system-wide GNOME screen lock policy using dconf.
* **`puppet_infrastructure::user_kde_lock_screen`** – manages KDE screen lock settings for a specific desktop user.

---

## Recommended production declaration with `node_base_desktop`

The consolidated desktop profile should be used for normal desktop onboarding.

It applies the common desktop baseline and keeps the node declaration smaller and more consistent.

### Ubuntu / GNOME desktop example

```puppet
node 'ubuntu-desktop' {

  class { 'puppet_infrastructure::node_base_desktop':
    # Central logging
    log_target      => 'logs.example.com',
    log_target_ip   => '192.0.2.10',
    log_port        => 6514,
    log_check_names => false,

    # Firewall
    firewall_strict_purge    => true,
    firewall_ignore_patterns => [],

    # Screen lock policy
    screenlock_timeout_minutes => 5,
    screenlock_grace_seconds   => 0,

    # GNOME lock screen policy
    manage_gnome_screenlock => true,

    # KDE lock screen should stay unused on GNOME-only desktops
    screenlock_users => [],

    # SSH policy
    password_authentication => false,
    ssh_allow_root_login    => false,
    ssh_port                => 22,

    # Desktop APT helpers
    apt_surface_list => [],
  }

}
````

The screen lock values are expressed in **minutes**.

In this example:

* timeout is `5` minutes;
* lock grace is `0` seconds;
* the GNOME session locks after 5 minutes of inactivity with no grace period.

---

### Kubuntu / KDE desktop example

```puppet
node 'kubuntu-desktop' {

  class { 'puppet_infrastructure::node_base_desktop':
    # Central logging
    log_target      => 'logs.example.com',
    log_target_ip   => '192.0.2.10',
    log_port        => 6514,
    log_check_names => false,

    # Firewall
    firewall_strict_purge    => true,
    firewall_ignore_patterns => [],

    # KDE lock screen policy
    screenlock_users           => ['salatiel'],
    screenlock_timeout_minutes => 5,
    screenlock_grace_seconds   => 0,

    # GNOME lock screen should stay disabled on KDE-only desktops
    manage_gnome_screenlock => false,

    # SSH policy
    password_authentication => false,
    ssh_allow_root_login    => false,
    ssh_port                => 22,

    # Desktop APT helpers
    apt_surface_list => [],
  }

}
```

The screen lock values are expressed in **minutes**.

In this example:

* timeout is `5` minutes;
* lock grace is `0` seconds;
* the policy is applied for the user `salatiel`.

KDE screen lock settings are per-user, so every managed desktop user must be listed in `screenlock_users`.

---

## Class-by-class Ubuntu / GNOME declaration

This style is useful for validation or partial rollout when the full desktop profile is not desired.

```puppet
node 'ubuntu-desktop' {

  # Provides baseline packages and firewall persistence.
  class { 'puppet_infrastructure::packages_base':
    unattended_upgrades => false,
  }

  # Required by firewall_secure for:
  # /opt/puppet-infrastructure/bin/iptables-flush.sh
  class { 'puppet_infrastructure::filesystem_base_desktop':
    customize_syslog_mode => false,
  }

  # Desktop firewall validation target.
  class { 'puppet_infrastructure::firewall_secure':
    strict_purge    => true,
    ignore_patterns => [],
  }

  include puppet_infrastructure::firewall_ipv6_drop_policy_desktop

  # Desktop rsyslog_client validation target.
  class { 'puppet_infrastructure::rsyslog_client':
    target    => 'ubuntu24-test',
    target_ip => '192.168.77.136',
    port      => 6514,
  }

  # Ubuntu GNOME lock-screen validation target.
  class { 'puppet_infrastructure::gnome_lock_screen':
    screenlock_timeout_minutes => 5,
    screenlock_grace_seconds   => 0,
  }

}
```

The `packages_base` class is important for Ubuntu/Debian firewall persistence. Without it, `firewall_secure` can apply runtime rules, but the machine may return to default `ACCEPT` policies after reboot because `iptables-persistent` / `netfilter-persistent` is missing.

---

## Class-by-class Kubuntu / KDE declaration

```puppet
node 'kubuntu-desktop' {

  # Provides baseline packages and firewall persistence.
  class { 'puppet_infrastructure::packages_base':
    unattended_upgrades => false,
  }

  # Required by firewall_secure and user_kde_lock_screen_common.
  class { 'puppet_infrastructure::filesystem_base_desktop':
    customize_syslog_mode => false,
  }

  # Desktop firewall validation target.
  class { 'puppet_infrastructure::firewall_secure':
    strict_purge    => true,
    ignore_patterns => [],
  }

  include puppet_infrastructure::firewall_ipv6_drop_policy_desktop

  # Desktop rsyslog_client validation target.
  class { 'puppet_infrastructure::rsyslog_client':
    target    => 'ubuntu24-test',
    target_ip => '192.168.77.136',
    port      => 6514,
  }

  # Kubuntu KDE lock-screen validation target.
  puppet_infrastructure::user_kde_lock_screen { 'salatiel':
    screenlock_timeout_minutes => 5,
    screenlock_grace_seconds   => 0,
  }

}
```

The KDE lock screen class configures the named user’s `~/.config/kscreenlockerrc`.

---

## Recommended rollout approach

For new desktop onboarding:

1. create one node declaration file per desktop;
2. use `node_base_desktop` where possible;
3. start with `puppet agent --test --noop`;
4. apply with `puppet agent --test`;
5. run Puppet a second time to confirm convergence;
6. reboot;
7. confirm firewall persistence before Puppet reapplies anything;
8. confirm rsyslog forwarding still works;
9. confirm the GNOME or KDE lock policy;
10. confirm SSH access still works.

For partial validation or troubleshooting, use the class-by-class declarations instead of the full profile.

```