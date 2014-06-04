> **This documentation is outdated and in need of review.**

Despite being a jQuery plugin itself, Diva.js has a modular plugin system that allows developers to easily add page-level functionality. There are two included plugins, the download plugin and the canvas plugin, both of which are enabled by default in the single-viewer demo. This wiki page contains documentation on configuring or disabling the existing plugins as well as a tutorial on how to create a new plugin.

This page is still under construction, and will be updated when changes are made to the plugin system.

# Existing plugins

## Configuring the download plugin

This plugin allows users to download the image for a page, in JPEG format, at the current resolution. The most basic version results in a new tab or window opened containing the image rather than the image actually being downloaded, due to limitations in client-side scripts. It is, however, possible to route it through another service, for instance a PHP script, which can send the `Content-disposition` header. This header tells the browser to download the file rather than displaying it, i.e. `Content-Disposition: attachment; filename="<image.jpg>`.

The Javascript part of the plugin does not need any configuration.

## Configuring the canvas plugin

This plugin allows users to adjust the settings for a page, namely its brightness, contrast, and rotation, in a popup pane that makes use of the HTML5 canvas element. Canvas support is lacking in some older browsers, most notably Internet Explorer 8.0 and lower, and so this functionality is simply not available to those using certain browsers.

#### A note about `<canvas>` and cross-site data

There are security features built into modern browsers that prevent image data from a server other than that serving the HTML to be loaded into a <canvas> element (as used by the canvas plugin). These features prevent the possibility of an attacker hijacking a page and serving users malicious image data. They also prevent legitimate cross-site data (such as images requested from a separate IIPImage Server by Diva) from passing through.

There are a few options for serving image data to a `<canvas>` from another server:
* The best solution is to configure your webserver to send `Access-Control-Allow-Origin` along with HTTP headers. For further details, see http://en.wikipedia.org/wiki/Cross-origin_resource_sharing and http://enable-cors.org/

For the nginx webserver, a configuration that would allow you to use the canvas plugin cross-origin looks like this (taken from http://enable-cors.org/server_nginx.html):

```
location / {

    # if the request included an Origin: header with an origin on the whitelist,
    # then it is some kind of CORS request.

    # specifically, this example allow CORS requests from
    #  scheme    : http or https
    #  authority : any authority ending in ".mckinsey.com"
    #  port      : nothing, or :
    if ($http_origin ~* (https?://[^/]*\.mckinsey\.com(:[0-9]+)?)) {
        set $cors "true";
    }

    # OPTIONS indicates a CORS pre-flight request
    if ($request_method = 'OPTIONS') {
        set $cors "${cors}options";  
    }

    # non-OPTIONS indicates a normal CORS request
    if ($request_method = 'GET') {
        set $cors "${cors}get";  
    }
    if ($request_method = 'POST') {
        set $cors "${cors}post";
    }

    # if it's a GET or POST, set the standard CORS responses header
    if ($cors = "trueget") {
        # Tells the browser this origin may make cross-origin requests
        # (Here, we echo the requesting origin, which matched the whitelist.)
        add_header 'Access-Control-Allow-Origin' "$http_origin";
        # Tells the browser it may show the response, when XmlHttpRequest.withCredentials=true.
        add_header 'Access-Control-Allow-Credentials' 'true';
        # # Tell the browser which response headers the JS can see, besides the "simple response headers"
        # add_header 'Access-Control-Expose-Headers' 'myresponseheader';
    }

    if ($cors = "truepost") {
        # Tells the browser this origin may make cross-origin requests
        # (Here, we echo the requesting origin, which matched the whitelist.)
        add_header 'Access-Control-Allow-Origin' "$http_origin";
        # Tells the browser it may show the response, when XmlHttpRequest.withCredentials=true.
        add_header 'Access-Control-Allow-Credentials' 'true';
        # # Tell the browser which response headers the JS can see, besides the "simple response headers"
        # add_header 'Access-Control-Expose-Headers' 'myresponseheader';
    }

    # if it's OPTIONS, then it's a CORS preflight request so respond immediately with no response body
    if ($cors = "trueoptions") {
        # Tells the browser this origin may make cross-origin requests
        # (Here, we echo the requesting origin, which matched the whitelist.)
        add_header 'Access-Control-Allow-Origin' "$http_origin";
        # in a preflight response, tells browser the subsequent actual request can include user credentials (e.g., cookies)
        add_header 'Access-Control-Allow-Credentials' 'true';

        #
        # Return special preflight info
        #
        
        # Tell browser to cache this pre-flight info for 20 days
        add_header 'Access-Control-Max-Age' 1728000;

        # Tell browser we respond to GET,POST,OPTIONS in normal CORS requests.

        # We should only need this header for non-simple requests
        # methods (e.g., DELETE), or custom request methods (e.g., XMODIFY)
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        
        # Tell browser we accept these headers in the actual request
        # 

        add_header 'Access-Control-Allow-Headers' 'Authorization,Content-Type,Accept,Origin,User-Agent,DNT,Cache-Control,X-Mx-ReqToken,Keep-Alive,X-Requested-With,If-Modified-Since';

        # build entire response to the preflight request
        # no body in this response
        add_header 'Content-Length' 0;
        # (should not be necessary, but included for non-conforming browsers)
        add_header 'Content-Type' 'text/plain charset=UTF-8';
        # indicate successful return with no content
        return 204;
    }
    # --PUT YOUR REGULAR NGINX CODE HERE--
}
```

Here is a Cross-Origin image configuration for Apache (see https://developer.mozilla.org/en-US/docs/Web/HTML/CORS_enabled_image for full details):

```
<IfModule mod_setenvif.c>
    <IfModule mod_headers.c>
        <FilesMatch "\.(cur|gif|ico|jpe?g|png|svgz?|webp)$">
            SetEnvIf Origin ":" IS_CORS
            Header set Access-Control-Allow-Origin "*" env=IS_CORS
        </FilesMatch>
    </IfModule>
</IfModule>
```

## Disabling a plugin

To temporarily disable a plugin for testing or because you have no need of that functionality for a particular instance of Diva, set `enablePluginName` to false when instantiating the viewer. For instance, to disable the download plugin, the viewer instantiation might look something like this:

```js
        $('#diva-wrapper').diva({
            // ...
            enableDownload: false,
            // ...
        });
```

For the canvas plugin, set `enableCanvas` to false. For custom plugins, if the plugin's name is `something`, the relevant setting would be `enableSomething` (note the camelCase).

### Removing a plugin

Additionally, if you have no need for a specific plugin for all instances of Diva and don't anticipate ever needing it, you can remove all components related to that plugin to reduce bandwidth use. There are three things you should look at:

**The CSS**

If you are using `diva.css`, the rules that are used for the included plugins are clearly demarcated with comments, so it suffices the remove the lines from `/* Begin [plugin name] plugin */` to the `/* End [plugin name] plugin */`. The minified file, `diva.min.css`, does not contain any comments, but it should still be easy to see which rules are used for which plugin; if not, refer to `diva.css`.

If you're compiling the CSS from the LESS files, delete the `[pluginname].less` file from `source/css/plugins/` and remove the import line in `source/css/imports.less`.

**The Javascript**

If you're using the minified version, it's recommended that you re-minify from the source files rather than modifying `diva.min.js` directly. Simply exclude the relevant `source/js/plugins/pluginname.js` file from the compilation command, or, if you're using the `minify` command in the provided fabfile, just delete the Javascript file for the plugin.

**Images**

The plugin icon should be found in `build/img/plugins/pluginname.png`, which can be safely deleted if you wish to remove that plugin. If the plugin comes with other images, they will be found under the `build/img/plugins/pluginname/` directory. The default plugins don't make use of any other images.

# Writing your own plugin

Tutorial on how to write your own plugin. Based on a simple "info" plugin. This plugin is left as a tutorial instead of being included in the codebase because it's highly dependent on what is being served etc (depends on the needs of the user).

## The Javascript

First, we create a file named `info.js` under `source/js/plugins`. At the top of the file, we add a multi-line comment giving a brief description of the plugin:

```js
/*
Custom info plugin for diva.js
Opens a window with more information about the page.
*/
```

The plugin object we're about to create must contain, at a minimum, the following attributes:

* `pluginName`: the name of the plugin
* `handleClick`: a function executed whenever the plugin icon above each page is clicked. Within this function, `$(this)` can be used to refer to the icon that was clicked, and `$(this).parent().parent()` to refer to the page div (the one with class `page` which contains all the tile images). Takes in the event object and the (current) settings object as arguments

Optional attributes are:

* `titleText`: The mouseover text for the plugin icon above each page, like this:

  ![Mouseover text screenshot](http://i.imgur.com/V3JsS.png "Also this")
* `init`: a function executed near the beginning of the initialisation process, usually before the first AJAX request has completed; takes in one parameter, the settings object
* `setupHook`: a function executed after the first AJAX request has completed

Now, to register the plugin with diva, we must add it to the `window.divaPlugins` array. This can be done using `window.divaPlugins.push()`. If we have a very simple plugin that does not require local variables, we could add the object directly, using object literal syntax:

```js
window.divaPlugins.push({
    pluginName: 'info',
    handleClick: function(event) {
        // Get the page div and figure out the page's filename
        var pageDiv = $(this).parent().parent();
        var filename = $(pageDiv).attr('data-filename');

        // Show an alert box containing the filename
        alert("This page's filename is: " + filename);
    }
});
```

(Note the lack of semicolon after the `handleClick` attribute. This is because extra semicolons can cause problems in Internet Explorer. Also, using `data('filename')` instead of `attr('data-filename')` would also have worked, but the former attempts to convert the string to a Javascript value, which didn't seem necessary in this case.)

Now, although using the object literal syntax worked for the above case, it doesn't work for more complex scenarios where we might want to create a local variable in one function, say the `init` function, and use it in the `handleClick` function. For instance, if we wanted to send an AJAX request to a data server to GET data about this document, then use that data every time `handleClick` is called, we could do it like this:

```js
window.divaPlugins.push((function () {
    var documentData;
    var dataURL = "http://www.example.com/divadata.php";

    return {
        pluginName: 'info',
        init: function(settings) {
            // Send off an AJAX request to retrieve data for this document
            $.ajax({
                url: dataURL,
                data: {
                    d: settings.imageDir
                },
                success: function(data) {
                    documentData = data;
                }
            });

            // Create an empty but visible div to use as the info pane
            // We don't need to use settings.ID as we only need one info pane per page
            $('body').prepend('<div id="diva-info-pane"><h2>Info pane</h2><div id="diva-info-content"></div></div>');
        },
        handleClick: function(event, settings) {
            // Get the page div and figure out the page's filename
            var pageDiv = $(this).parent().parent();
            var filename = $(pageDiv).attr('data-filename');

            // Look up the relevant data and display it in the info pane
            // (Assuming `pageData` holds the HTML that is meant to be displayed)
            var pageData = documentData[filename];
            $('#diva-info-content').html(pageData);
        }
    };
})());
```

An anonymous function was used in this case, with a function that returns the plugin object defined and called immediately afterwards. This allows the local variable `documentData` to be truly local, as Javascript uses function scope for local variables.

## The CSS

We'll continue with the last example involving the `#diva-info-pane` div. Let's say we want a small window on the bottom right of the screen to be visible. First, we would create a LESS file called `info.less` under `source/css/plugins/`, with the following content:

```css
/* Begin info plugin */
.info-icon {
    .plugin-icon("info");
}

#diva-info-pane {
    position: absolute;
    bottom: 10px;
    right: 10px;
    .frame(@toolsFrame);
    background: @toolsBg;
    .pretty-shadow;
    height: 50px;
    width: 200px;
    padding: 10px;
    z-index: 9050; // So it'll work even in fullscreen mode
}
/* End info plugin */
```

Then, we add this line to `source/css/imports.less`, to the end of the file:

```css
@import "plugins/info.less";
```

Then we would simply need to compile the LESS (`lessc source/css/imports.less > build/css/diva.css`, with the optional `-x` flag for minifying, or just `fab less` if fabric is installed). One of the benefits of writing in LESS rather than CSS is that you can use any of the mixins and variables defined for other components of Diva (the `.pretty-shadow` mixin used above is one example).

## The images

Save the page tool icon (the one that appears above each page) as `build/img/plugins/info.png`. It is suggested that the icon be approximately 20 by 20 pixels with a predominantly dark grey background (the default plugin icons use #424242).

Here's an example of an info icon (feel free to use it for any purpose): ![Example info icon](http://i.imgur.com/Y9dEq.png)

If other images are needed for this plugin, they should be placed in a directory called `info/` under `build/img/plugins`.