# Caching

## Application cache

The EvilFlowers server uses Redis as cache backend. The table bellow shows us what kind of data are cached with all required information such as validation, configuration settings etc.

## Reverse proxy cache

It's a good idea to cache `/data/v1/` endpoints because they serve generated content such as book content and covers. Lucky for us `ngx_http_proxy_module` covers our backs in this.

First you have to configure a fastcgi_cache_path for a EVILFLOWERS zone. The code example bellow will configure a fastcgi_cache_path in `/var/cache/nginx/evilflowers` called `EVILFLOWERS` with two level directory hierarchy (`levels=1:2`), 2GB size (`max_size=2g`) and expiration in 4 weeks (`inactive=4w`).

```nginx
http {
   ...

   proxy_cache_path /var/cache/nginx/evilflowers levels=1:2 keys_zone=EVILFLOWERS:200m max_size=2g inactive=4w use_temp_path=off;

   ...
}
```

Now you can configure your virtualhost as bellow

```nginx
server {
   ...

   location ~ ^/data/v1/ {
       proxy_pass http://evilflowers_backend;
       proxy_cache_methods GET HEAD;
       proxy_cache EVILFLOWERS;
       proxy_cache_valid 200 201 303 4w;
    }

   ...
}
```