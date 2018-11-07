`/etc/nginx/conf.d/ssl.snippet`:

```
#       openssl dhparam -out dhparam.pem 4096
# quick: openssl dhparam -rand /dev/urandom -dsaparam -out dhparam.pem 2048
        ssl_dhparam /etc/ssl/certs/dhparams.pem;
        ssl_prefer_server_ciphers on;
        ssl_session_timeout  5m;
        ssl_session_cache shared:SSL:10m;
        ssl_protocols TLSv1.1 TLSv1.2;
        ssl_ciphers "EECDH+ECDSA+AESGCM EECDH+aRSA+AESGCM EECDH+ECDSA+SHA384 EECDH+ECDSA+SHA256 EECDH+aRSA+SHA384 EECDH+aRSA+SHA256 EECDH+aRSA+RC4 EECDH EDH+aRSA HIGH !RC4 !aNULL !eNULL !LOW !3DES !MD5 !EXP !PSK !SRP !DSS";

        add_header Strict-Transport-Security "max-age=31536000; includeSubdomains; preload";
```

config
```
        ssl  on;
        ssl_certificate  /etc/pki/tls/certs/cert.crt;
        ssl_certificate_key  /etc/pki/tls/private/priv.key;
        include /etc/nginx/conf.d/ssl.snippet;
```

testing SSL: testssl.sh

https://raymii.org/s/tutorials/Strong_SSL_Security_On_nginx.html