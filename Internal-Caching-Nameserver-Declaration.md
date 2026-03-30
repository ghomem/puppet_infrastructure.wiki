To **only** allow requests from the node itself simply include the class in your node declaration:

```puppet

(...)

include puppet_infrastructure::caching_nameserver

(...)

```

To also allow DNS requests from other machines on the same network, pass the `lan_iface` parameter to open the nameserver to that interface's network:

```puppet

(...)

$lan_iface = 'br0'

include puppet_infrastructure::caching_nameserver
class { 'puppet_infrastructure::firewall_addon_caching_nameserver':
    lan_iface => $lan_iface
}

(...)

```


In both cases the dns nameserver of the machine should point to **127.0.0.1**.