# SSL for NGINX (Static & Frontend)

This page explains how SSL is handled for both **NGINX Static Server** and **NGINX Frontend** in this module. The two features share the same SSL mechanism and file layout.

If you’re adding HTTPS to either static servers or frontends, read this first and then follow the examples on each page.


## Quick Start

To enable HTTPS on a site:

1. Set `ssl => true`.
2. Give `static_sslprefix` a value (usually the same as the domain).
3. Decide who deploys the certificate:
   - `manage_ssl => true` → the module deploys/bundles the files on the node.
   - `manage_ssl => false` → you deploy the files yourself; the server config will use them.

If `ssl` is `true` and `static_sslprefix` is empty, the catalog fails on purpose.

> **Redirection:** `redirect_to_https` can **only** be `true` when `ssl` is `true`.  
> **Default/IP access:** `redirect_default => true` makes IP requests redirect to your chosen server. If `ssl` is true, this implies HTTP→HTTPS even if `redirect_to_https` is `false`.


## What `static_sslprefix` Means

`static_sslprefix` is the name used to **find** your certificate/key on the Puppet master (when `manage_ssl => true`) and the name used for the **bundled** files on the node.

- Typical case: `static_sslprefix => 'files.example.com'` (same as the domain).
- Reusing a wildcard/multi-domain cert: set `static_sslprefix` to the cert’s base, e.g. `'example.com'`, even if your `domain` is `specialfiles.example.com`.


## Who Deploys the Certs

- **`manage_ssl => true`**  
  The module deploys and bundles the certificate/key on the node and restarts NGINX if they change.
- **`manage_ssl => false`**  
  You pre-place the files on the node at the expected paths (below). The module only references them.

> This module does not request or renew certificates automatically. If you use Let’s Encrypt, the module only expects the Let’s Encrypt file **format**; acquisition/renewal is external.


## If You Set `letsencrypt_certificate => true`

Turn this on only if your artifacts follow Let’s Encrypt naming (PEM). It changes the expected file names and the bundle extension. Everything else works the same.


## Where Files Come From (when `manage_ssl => true`)

On the Puppet master, the module expects these paths under `puppet:///extra_files/ssl/`:

**Regular certs**
- key: `${static_sslprefix}.key`
- cert: `${static_sslprefix}.crt`
- chain: `${static_sslprefix}.intermediate.crt`

**Let’s Encrypt**
- key: `${static_sslprefix}-key.pem`
- cert: `${static_sslprefix}.pem`
- chain: `${static_sslprefix}-chain.pem`


## Where Files End Up on the Node

**Debian/Ubuntu**
- key (regular): `/etc/ssl/private/${static_sslprefix}.key`
- bundle (regular): `/etc/ssl/certs/${static_sslprefix}.nginx.bundle.crt`
- key (LE): `/etc/ssl/private/${static_sslprefix}-key.pem`
- bundle (LE): `/etc/ssl/certs/${static_sslprefix}.nginx.bundle.pem`

**RedHat family**
- key dir: `/etc/pki/tls/private`
- bundle dir: `/etc/ssl/certs` (symlinked to `/etc/pki/tls/certs`)

> The bundle name always includes `.nginx.bundle.(crt|pem)` — both Static and Frontend use the same naming.


## Minimal Examples (Static)

### HTTPS only (no redirect)

```puppet
class { 'puppet_infrastructure::nginx_static':
  domain           => 'files.example.com',
  www_root         => '/var/www/html',
  ssl              => true,
  static_sslprefix => 'files.example.com',
  manage_ssl       => true,
}
```

### HTTPS with HTTP→HTTPS redirect

```puppet
class { 'puppet_infrastructure::nginx_static':
  domain            => 'files.example.com',
  www_root          => '/var/www/html',
  ssl               => true,
  static_sslprefix  => 'files.example.com',
  redirect_to_https => true,
  manage_ssl        => true,
}
```

### Reusing a wildcard/multi-domain cert

```puppet
puppet_infrastructure::nginx_static_domain { 'specialfiles.example.com':
  domain            => 'specialfiles.example.com',
  www_root          => '/var/www/html/specialfiles',
  ssl               => true,
  static_sslprefix  => 'example.com',   # note: base prefix, not the full host
  manage_ssl        => true,
  redirect_to_https => false,
}
```

***

> Frontend uses the same SSL parameters and file layout. Follow its page for the server layout; use this page for SSL specifics.

## Common Pitfalls

  * Empty `static_sslprefix` with `ssl => true` → catalog fails (by design).

  * `redirect_to_https => true` with `ssl => false` → catalog fails (by design).

  * Forgetting IP behavior → `redirect_default => true` redirects IP requests; with `ssl => true` that implies HTTP→HTTPS.