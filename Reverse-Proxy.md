## Apache
Reverse proxy configuration for Radarr is as simple as most other applications. If you've set `url_base` to something like `/radarr`, you'll need to include it here of course as well.
```
  <Location /radarr>
    ProxyPass http://10.0.1.2:7878
    ProxyPassReverse http://10.0.1.2:7878
  </Location>
```

## nginx

location /radarr {
	proxy_pass http://127.0.0.1:7878;
	proxy_set_header Host $host;
	proxy_set_header X-Real-IP $remote_addr;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}