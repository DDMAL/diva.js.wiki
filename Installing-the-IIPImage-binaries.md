The following instructions detail how to install and configure the [IIPImage server binary](http://sourceforge.net/projects/iipimage/files/IIP%20Server/iipsrv-0.9.9/) as an fcgi module with [nginx](http://wiki.nginx.org/) under Mac OS X 10.9. Even if you are not using OS X, included below are useful default configurations for getting IIPImage up and running with nginx.

This guide assumes you have [Homebrew](http://brew.sh/) installed.

1. Install nginx using your package manager.

        $ brew install nginx

2. Make a file called `iipserver.conf` in the `sites-available` directory within your nginx configuration directory. The default nginx configuration directory when installed with Homebrew is `/usr/local/etc/nginx`.

        $ cd /usr/local/etc/nginx
        $ mkdir -p sites-available
        $ touch sites-available/iipserver.conf

    Use your favorite text editor to insert the following into `iipserver.conf`:

        upstream iip {
            server unix:/var/run/supervisor/iipserver.sock fail_timeout=0;
        }
        server {
            listen         8001;
            server_name  localhost;
            root /usr/local/var/www;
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

3. We now must create a symbolic link to this file from the sites-enabled directory (using an absolute path for the link target is important!):

        $ mkdir sites-enabled
        $ ln -s /usr/local/etc/nginx/sites-available/iipserver.conf /usr/local/etc/nginx/sites-enabled/iipserver.conf


4. Now edit the main nginx configuration file at `/usr/local/etc/nginx` and insert the following (the important bit being the inclusion of the sites-enabled directory):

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

5. We'll be using [Supervisor](http://supervisord.org/) to manage IIPImage. To install Supervisor, run

        $ pip install supervisor

    If you do not have `pip` installed, first install it using `$ brew install pip`.

    If running `$ supervisorctl` returns `command not found`, you may need to include `/usr/local/share/python` in your `$PATH`.

6. To configure supervisor, we'll be using the default configuration file.
    The shortcut to create the default configuration is:

        $ echo_supervisord_conf > /usr/local/etc/supervisord.conf

    We must replace the last line of the file (the `files` option of the `[include]` block) with the following:

        files=/usr/local/etc/supervisor/conf.d/*.conf

    Now we need to configure IIPImage to work with supervisor, in `/usr/local/etc/supervisor/conf.d/iipserver.conf`:

        $ mkdir -p /usr/local/etc/supervisor/conf.d
        $ touch /usr/local/etc/supervisor/conf.d/iipserver.conf

    In iipserver.conf, insert the following, replacing `YOURUSERNAMEHERE` with your short username:

        [fcgi-program:iipserver]
        command=/usr/local/share/iipimage/iipsrv.fcgi
        socket=unix:///var/run/supervisor/iipserver.sock
        user=YOURUSERNAMEHERE
        autostart=true
        autorestart=unexpected
        redirect_stderr=true
        redirect_stdout=true

7. We must install fcgi.

        $ brew install fcgi

8. Because the binaries point to libraries that are not in their default location, issue the following command to point IIPImage at the fcgi library on our system:

        $ install_name_tool -change /usr/lib/libfcgi.0.dylib /usr/local/lib/libfcgi.0.dylib iipsrv.fcgi

    To test that this worked, we can do

        otool -L iipsrv.fcgi

9. We must download the IIPImage JPEG2000 binaries and move `iipsrv.fcgi` into a location where it can be accessed by supervisor. First download `iipsrv-0.9.9-j2k-OSX.zip` from https://code.google.com/p/oldmapsonline/downloads/list. Then:

        $ cd ~/Downloads/iipsrv-0.9.9-j2k-OSX # cd to the location where you downloaded the binaries
        $ mkdir -p /usr/local/share/iipimage
        $ cp iipsrv.fcgi /usr/local/share/iipimage

10. We must make a socket to enable supervisor to run.

        $ sudo mkdir -p /var/run/supervisor
        $ sudo touch /var/run/supervisor/iipserver.sock
        $ sudo chmod +x /var/run/supervisor/iipserver.sock
        $ sudo chown YOURUSERNAME /var/run/supervisor/iipserver.sock
        $ sudo chown YOURUSERNAME /var/run/supervisor/

11. We can finally run our services!

        $ supervisord
        $ nginx

In your browser, navigate to `http://localhost:8001/fcgi-bin/iipserver.fcgi`. You should now see the IIPImage splash page!