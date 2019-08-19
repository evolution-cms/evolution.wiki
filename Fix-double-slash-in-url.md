For .htaccess

```
RewriteCond %{THE_REQUEST} ([^\s]*)\/{2,}(\?[^\s]*)?
RewriteRule . %1/%2 [R,L]
```

For Nginx

```
if ($request_uri ~* "\/\/") {
  rewrite ^/(.*) $scheme://$server_name/ permanent;
}
```
