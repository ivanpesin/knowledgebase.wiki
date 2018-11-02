# Let's encrypt SSL certificate setup for nginx/centos7

- install epel repo: `yum -y install epel-release`
- install nginx: `yum -y install nginx && systemctl enable nginx --now`
- create `/etc/nginx/conf.d/letsencrypt.snippet`:
```
location ^~ /.well-known/acme-challenge/ {
        default_type "text/plain";
        root         /var/lib/letsencrypt;
}
```

>NOTE: directory should already be there, the selinux context is such that the directory can be accessed by `nginx`.

- include the snippet to all virtual host config files which need the certificate (or symlink it as `.conf` to `/etc/nginx/default.d`):
```
  include /etc/nginx/conf.d/letsencrypt.snippet;
```
- reload nginx: `nginx -t && nginx -s reload`
- configure DNS records
- request certificates: 
```
certbot certonly --webroot --agree-tos --no-eff-email --email <notification-email> -w /var/lib/letsencrypt -d <comma-separated-domain-list>
```

- configure SSL host in nginx:
- allow https port in firewall: `firewall-cmd --add-service=https --permanent && firewall-cmd --reload`
- modify `POST_HOOK="--post-hook 'systemctl reload nginx'"` in `/etc/sysconfig/certbot`

## Renewing certificates

To renew certificates manually: `certbot renew  -n --no-self-upgrade --deploy-hook "systemctl reload nginx"`

For automatic renew, enable the certbot timer service: `systemctl enable certbot-renew.timer --now`

## Adding more domain names into existing certificate:

