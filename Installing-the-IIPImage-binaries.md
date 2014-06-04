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
