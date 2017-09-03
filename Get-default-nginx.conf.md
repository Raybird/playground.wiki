# Default

## config

* `docker run nginx ls -al /etc/nginx/`
```
total 44
drwxr-xr-x  3 root root 4096 Apr  6 16:28 .
drwxr-xr-x 59 root root 4096 Apr 16 01:41 ..
drwxr-xr-x  2 root root 4096 Apr  6 16:28 conf.d
-rw-r--r--  1 root root 1007 Apr  4 15:01 fastcgi_params
-rw-r--r--  1 root root 2837 Apr  4 15:01 koi-utf
-rw-r--r--  1 root root 2223 Apr  4 15:01 koi-win
-rw-r--r--  1 root root 3957 Apr  4 15:01 mime.types
lrwxrwxrwx  1 root root   22 Apr  4 15:30 modules -> /usr/lib/nginx/modules
-rw-r--r--  1 root root  643 Apr  4 15:28 nginx.conf
-rw-r--r--  1 root root  636 Apr  4 15:01 scgi_params
-rw-r--r--  1 root root  664 Apr  4 15:01 uwsgi_params
-rw-r--r--  1 root root 3610 Apr  4 15:01 win-utf
```

* `docker run nginx cat /etc/nginx/nginx.conf`
```
user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```
