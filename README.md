# personal-nginx

Nginx configuration for rp5-1 (Raspberry Pi 5) serving as reverse proxy and web server.

## Structure

- `nginx.conf` - Main Nginx configuration
- `sites-available/` - Virtual host configurations

## Deployment

Config files are deployed to `/etc/nginx/` on rp5-1-eth (192.168.0.126).

Sites are enabled by symlinking from `/etc/nginx/sites-enabled/` to `/etc/nginx/sites-available/`.

SSL certificates are managed by certbot with auto-renewal.
