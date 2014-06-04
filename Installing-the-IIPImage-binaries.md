The following instructions detail how to install and configure [the IIPImage server binaries](http://sourceforge.net/projects/iipimage/files/IIP%20Server/iipsrv-0.9.9/) with the [nginx](http://wiki.nginx.org/) webserver under Mac OS X 10.9. This guide assumes you have [Homebrew](http://brew.sh/) installed.

1. Install nginx.
```
$ brew install nginx
```

2. Make a file called `iipserver.conf` in the `sites-available` directory within your nginx configuration directory. The default nginx configuration directory when installed with Homebrew is `/usr/local/etc/nginx`.
```
$ cd /usr/local/etc/nginx
$ mkdir -p sites-available
$ touch sites-available/iipserver.conf
```
Use your favorite text editor to insert the following into `iipserver.conf`:
```
upstream iip {
    server unix:/var/run/supervisor/iipserver.sock fail_timeout=0;
}
server {
    listen         8001;
    server_name  localhost;
    root /html/;
    location /fcgi-bin/iipserver.fcgi {
        fastcgi_pass    iip;
        fastcgi_param   PATH_INFO $fastcgi_script_name;
        fastcgi_param   REQUEST_METHOD $request_method;
        fastcgi_param   QUERY_STRING $query_string;
        fastcgi_param   CONTENT_TYPE $content_type;
        fastcgi_param   CONTENT_LENGTH $content_length;
        add_header 'Access-Control-Allow-Origin' '*';
    }
}
```

3. We now must create a symbolic link to this file from the sites-enabled directory:
```
$ mkdir sites-enabled
$ ln -s sites-available/iipserver.conf /usr/local/etc/nginx/sites-enabled/iipserver.conf
```

4. Now edit the main nginx configuration file at `/usr/local/etc/nginx` and insert the following (the important bit being the inclusion of the sites-enabled directory):
```
worker_processes  1;
events {
    worker_connections  1024;
}
http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;
    include /usr/local/etc/nginx/sites-enabled/*.conf;
}
```

5. We'll be using [Supervisor](http://supervisord.org/) to manage nginx. To install Supervisor, run
```
$ pip install supervisor
```
If you do not have `pip` installed, first install it using `$ brew install pip`.

6. 