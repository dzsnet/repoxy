# Ubuntu APT via Repoxy

Repoxy mirrors `archive.ubuntu.com` on demand. Packages (`/ubuntu/pool/`) are cached for 365 days, metadata (`dists/`, indices) for 5 minutes.

Repoxy is a path-based reverse proxy, **not** a forward proxy, so do not use `Acquire::http::Proxy`. Instead, point the APT sources at `http://<repoxy-host>/archive.ubuntu.com/ubuntu/`.

## Files

| File | Use for |
|------|---------|
| [ubuntu.sources](./ubuntu.sources) | Ubuntu 24.04+ (deb822), install as `/etc/apt/sources.list.d/ubuntu.sources` |
| [sources.list](./sources.list) | Ubuntu 22.04 and older, install as `/etc/apt/sources.list` |

## Configure a client (Ubuntu 24.04+)

```bash
# Back up the stock file
sudo cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak

# Point it at Repoxy (replace repoxy.example.lan with your host)
sudo sed -i -E \
  -e 's#https?://([a-z]{2}\.)?(archive|security)\.ubuntu\.com/ubuntu/?#http://repoxy.example.lan/archive.ubuntu.com/ubuntu/#' \
  /etc/apt/sources.list.d/ubuntu.sources

sudo apt update
```

Or copy [ubuntu.sources](./ubuntu.sources) over the file and edit the host and release name.

The `sed` also rewrites `security.ubuntu.com`; this works because the `<release>-security` pocket is also published on `archive.ubuntu.com`, so only `archive.ubuntu.com` needs to be whitelisted.

## Configure a client (Ubuntu 22.04 and older)

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

sudo sed -i -E \
  -e 's#https?://([a-z]{2}\.)?(archive|security)\.ubuntu\.com/ubuntu/?#http://repoxy.example.lan/archive.ubuntu.com/ubuntu/#' \
  /etc/apt/sources.list

sudo apt update
```

## Cloud-init / autoinstall

```yaml
apt:
  primary:
    - arches: [default]
      uri: http://repoxy.example.lan/archive.ubuntu.com/ubuntu/
  security:
    - arches: [default]
      uri: http://repoxy.example.lan/archive.ubuntu.com/ubuntu/
```

## Verify

```bash
# From any machine
curl -I http://repoxy.example.lan/archive.ubuntu.com/ubuntu/dists/noble/InRelease
# 200 OK, X-Cache-Status: MISS, then HIT on the second request

# On the Repoxy host
docker exec repoxy tail -f /var/log/nginx/access.log | grep "cache:"
```

## Notes

- Only `archive.ubuntu.com` is proxied. `ports.ubuntu.com` (arm64, armhf, etc.) and `ppa.launchpadcontent.net` are not whitelisted; add them to `nginx.conf` as described in the main README if needed.
- Package integrity is still verified by APT with the Ubuntu archive keys, so the proxy needs no extra trust.
- The cache is capped at 5 GB by default (`max_size` in `nginx.conf`). A full Ubuntu archive is far larger, but a typical fleet uses only a small part of it. Raise `max_size` if packages are evicted too often.
- Revert by restoring the backup file and running `sudo apt update`.
