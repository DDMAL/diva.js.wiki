<table><tr><td>
<h5>Contents</h5>
<ol>
<li><a href="#what-youll-need">What You'll Need</a></li>
<li><a href="#setting-up-the-backend-iipimage">Setting up the Backend (IIPImage)</a></li>
<li><a href="#configuring-the-frontend-divajs">Configuring the Frontend (Diva.js)</a></li>
<ol>
    <li><a href="#the-html-file">The HTML File</a></li>
    <li><a href="#the-css">The CSS</a></li>
</ol>
<li><a href="#building-from-source">Building From Source</a></li>
<li><a href="#advanced-topics">Advanced Topics</a></li>
<ol>
    <li><a href="#load-balancing">Load Balancing</a></li>
    <li><a href="#memcached">Memcached</a></li>
</ol>
</ol>
</td></tr></table>

Here you'll find instructions on how to install and set up the document viewer on your own server. It can then be easily integrated into an existing website.


## What you'll need
This guide assumes that you already have a website set up on a server and that the images you want to display can be stored on a server capable of running the [IIPImage server](http://iipimage.sourceforge.net).

*    [IIPImage server](http://iipimage.sourceforge.net) installation package ([download](http://iipimage.sourceforge.net/download/#software))
*    Some images that you want to display using Diva.js
*    The [ImageMagick](http://www.imagemagick.org/script/binary-releases.php) and [Kakadu](http://www.kakadusoftware.com/index.php?option=com_content&task=view&id=26&Itemid=22) libraries to process your images
*    The installation package for Diva.js

## Setting up the Backend (IIPImage)
1. Download the IIPImage Server installation package from the [IIPImage website](http://iipimage.sourceforge.net/download/#software). Ensure you download the package compatible with your server's operating system.

2. Install the IIPImage Server as a FastCGI module ([instructions here](http://iipimage.sourceforge.net/documentation/server/)). If you wish to serve JPEG2000 and install from the binaries, see [[our installation instructions|Installing the IIPImage binaries]].
    * *If you wish to serve JPEG2000 images with IIP, it's a bit trickier. You will need to download the pre-compiled IIP binaries from [Old Maps Online](http://help.oldmapsonline.org/jpeg2000), since they require the Kakadu JPEG2000 library. Alternatively, you can purchase the [source code to the Kakadu libraries](http://www.kakadusoftware.com) and compile your own version.*

3. Convert your page images into one of two options: Pyramid TIFF or JPEG2000. We ship Diva with a script for processing these files, [[process.py|Preparing your images]]. It can be used on the command line to convert an entire directory of image files into Pyramid TIFF or JPEG2000 files. See [the image processing documentation](https://github.com/DDMAL/diva.js/wiki/Preparing-Your-Images) for how to use. If you wish to use other utilities to convert your images, please see our [documentation on image processing](https://github.com/DDMAL/diva.js/wiki/Preparing-Your-Images#image-processing).

4. To test your IIPImage server installation, transfer your image files onto the server running IIPImage. Ensure the images are in a directory accessible by the user of the server process (`www-data` for instance). Then try to load each image by going to this URL:<br />```
http://www.your-domain.com/fcgi-bin/iipsrv.fcgi?FIF=/path/to/images/image.tif&CVT=JPG
```<br />

5. As part of the processing script in step 3, the system will generate a `.json` file containing the measurement information for your image collection. This file may be served using any web server, but it must be accessible to the front-end.

### A note about Cross-site Requests

You may receive an error that looks something like this:

```
XMLHttpRequest cannot load http://example.com/demo/imagefiles.json. No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'http://localhost:8000' is therefore not allowed access.
```

This is a security precaution that all browsers use to prevent cross-site request forgeries. If you receive this message it is because your `objectData` parameter and the server used to serve the Diva page are not at the same server address.

To fix this you must ensure that the Diva HTML page, and the location pointed to by the `objectData` page are being served by the same server, or you must create an exception using the `Access-Control-Allow-Origin` header on your server to explicitly white-list the `objectData` location.

## Configuring the Frontend (Diva.js)

First, you must [download the release package](http://ddmal.github.io/diva.js/download/).

### The HTML file

Create an HTML file that will contain the document viewer. For an example, see [`demo/diva/single.html`](https://github.com/DDMAL/diva.js/blob/develop/demo/diva/single.html). The important elements in the head of your document are as follows:
```html
<head>
    <link rel="stylesheet" href="/css/diva.min.css" />
    <script src="http://ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js" type="text/javascript"></script>
    <script src="/js/diva.min.js" type="text/javascript"></script>
    <script>
    $(document).ready(function() {
        $('#diva-wrapper').diva({
            iipServerURL: "http://www.mydomain.com/fcgi-bin/iipsrv.fcgi",
            objectData: "http://www.mydomain.com/data/image_collection.json",
            imageDir: "/path/to/images/on/your/server"
            // Other options can be set here as well
        });
    });
    </script>
</head>
```

The body element should contain a block-level element, generally a `div`, with the ID specified above (`diva-wrapper` in this case, although any unique ID is valid, as long as the same one is used within the script tags above). For instance:

```html
<body>
    <div id="diva-wrapper"></div>
</body>
```

If you load up the HTML document, you should see Diva loaded with your images! If not, try opening your browser's Javascript console to display any errors.

To see the other options that can be set upon instantiation in the `<script>` tag, see the [[Settings]] page. Such options include setting a fixed (as opposed to adaptive) interpage padding, enabling the use of the space key to scroll down, and changing the location of the toolbar to fit within your existing website or application.

For deployment to your website, include `diva.min.js` to include all default plugins (see [[Using the Plugins]] and [[The API and Plugins]]). If you wish to develop Diva or write plugins for it, you may wish to instead include `diva.js`, which consists of only the Diva core (for more on this, see the [[development notes|Development notes#debugging-setup]]).

It is not recommended to use a DOCTYPE of strict for your HTML document, as that causes problems with support for Apple touch devices.

### The CSS

If you wish to style your Diva front-end you can hand-edit the `css/diva.css` file and include it in your `<head>`. If, however, you wish to perform more extensive modifications, it may be easier to instead edit the LESS source and re-compile the CSS. More information on this is available in the section on [[development for Diva|Development notes]].

# Building From Source

If you wish to install from source, you can check out the code from [our GitHub repository](http://github.com/DDMAL/diva.js), or use Bower (`bower install diva.js`). To fully build Diva you will need the following dependencies:

 * the [LESS stylesheet compiler](http://lesscss.org)
 * the [Closure Javascript compiler](https://github.com/google/closure-compiler#google-closure-compiler)

To streamline the compilation process, you can copy Closure compiler to your `$PATH`, or install on Mac OS X using `brew install closure-compiler`.

To test Diva you will need [PhantomJS](http://phantomjs.org/).

All other dependencies are listed above.

The full installation gives you access to the un-minified JavaScript source, the plugins, the documentation, and our unit-tests. We use a build script (`build.sh`) for basic development tasks:

 * `./build.sh less`: Compiles and minifies the LESS files into CSS.
 * `./build.sh minify`: Minifies the JavaScript files using the Closure compiler.
 * `./build.sh all`: Performs both less and minify. (Also copies relevant source files to the build directory.)
 * `./build.sh test`: Runs Diva's unit tests with [PhantomJS](http://phantomjs.org/).
 * `./build.sh release VERSION`: Builds the release package. `VERSION` is the release name, so `./build.sh release 3.0.0` will create `diva-3.0.0.tar.gz`. 

You may need to specify the path to Closure compiler by changing the `CLOSURE_COMPILER_PATH` variable within the script.

See the Code Documentation section of the [wiki sidebar](#) for more information about developing Diva.

## Advanced Topics
If you are expecting to serve up many images, we have found that using load balancing across multiple IIP FastCGI instances, along with multiple Memcached stores, dramatically improves the performance of Diva. 

### Load Balancing
We use the NginX webserver for a front-end to the IIP Image Server. The following is a snippet from an NginX configuration file that load balances across five IIP Image Servers.

```nginx
upstream iip {
	server 127.0.0.1:9010;
	server 127.0.0.1:9011;
	server 127.0.0.1:9012;
	server 127.0.0.1:9013;
	server 127.0.0.1:9014;
}

server {
       	listen 9000;
	server_name example.com;

	location /fcgi-bin/iipsrv.fcgi {
		fastcgi_pass 	iip;
		fastcgi_param   PATH_INFO $fastcgi_script_name;
                fastcgi_param   REQUEST_METHOD $request_method;
                fastcgi_param   QUERY_STRING $query_string;
                fastcgi_param   CONTENT_TYPE $content_type;
                fastcgi_param   CONTENT_LENGTH $content_length;
	}
}
```

The `listen` port in the server block can be any preferred port (default 80). You would configure this setup by initializing Diva with settings resembling these:
```
iipServerURL: "http://example.com:9000/fcgi-bin/iipsrv.fcgi",
imageDir: "/server/path/to/images/"
```

### Memcached

The 0.9.9 release of the IIP Image Server supports the definition of multiple memcached instances for caching pre-processed images. This dramatically reduces the response time of the tile server, and is especially useful for often-consulted books. Notes on how to set this up are available on the [IIP website](http://iipimage.sourceforge.net/documentation/server/) (see Server Configuration).