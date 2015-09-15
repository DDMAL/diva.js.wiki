<table><tr><td>
<h5>Contents</h5>
<ol>
<li><a href="#existing-plugins">Existing plugins</a></li>
<ol>
    <li><a href="#configuring-the-download-plugin">Configuring the download plugin</a></li>
    <li><a href="#configuring-the-canvas-plugin">Configuring the canvas plugin</a></li>
    <li><a href="#using-the-highlight-plugin">Using the highlight plugin</a></li>
    <li><a href="#using-the-pagealias-plugin">Using the pagealias plugin</a></li>
</ol>
<li><a href="#disabling-a-plugin">Disabling a plugin</a></li>
<li><a href="#tutorial-writing-your-own-plugin">Tutorial: Writing your own plugin</a></li>
<ol>
    <li><a href="#the-javascript">The Javascript</a></li>
    <li><a href="#the-css">The CSS</a></li>
    <li><a href="#the-images">The images</a></li>
</ol>
</ol>
</td></tr></table>

Despite being a jQuery plugin itself, Diva.js has a modular plugin system that allows developers to easily add page-level functionality. There are two included plugins, the download plugin and the canvas plugin, both of which are enabled by default in the single-viewer demo. This wiki page contains documentation on configuring or disabling the existing plugins as well as a tutorial on how to create a new plugin.

To enable or disable a given plugin, add `settings.enable[PLUGIN_NAME]: true` when instantiating Diva in your HTML. For example:
```html
<script type="text/javascript">
    $(document).ready(function() {
        $('#diva-wrapper').diva({
            // ... other settings ...
            enableCanvas: true,
            enableDownload: true
        });
    });
</script>
```

# Existing plugins

## Configuring the download plugin

This plugin allows users to download the image for a page, in JPEG format, at the current resolution. The most basic version results in a new tab or window opened containing the image rather than the image actually being downloaded, due to limitations in client-side scripts. It is, however, possible to route it through another service, for instance a PHP script, which can send the `Content-disposition` header. This header tells the browser to download the file rather than displaying it, i.e. `Content-Disposition: attachment; filename="<image.jpg>`.

The Javascript part of the plugin does not need any configuration.

## Configuring the canvas plugin

This plugin allows users to adjust the settings for a page, namely its brightness, contrast, and rotation, in a popup pane that makes use of the HTML5 canvas element. Canvas support is lacking in some older browsers, most notably Internet Explorer 8.0 and lower, and so this functionality is simply not available to those using certain browsers.

#### A note about `<canvas>` and cross-site data

There are security features built into modern browsers (the "Same-origin policy") that prevent image data from a server other than that serving the HTML to be loaded into a `<canvas>` element (as used by the canvas plugin). These features prevent the possibility of an attacker hijacking a page and serving users malicious image data. They also prevent legitimate cross-site data (such as images requested from a separate IIPImage Server by Diva) from passing through. For further details, see http://en.wikipedia.org/wiki/Cross-origin_resource_sharing and http://enable-cors.org/

The best solution is to configure your webserver to send `Access-Control-Allow-Origin` along with HTTP headers as below:

For the nginx webserver, a configuration block that would allow you to use the canvas plugin cross-origin with IIPImage looks like this (notice the `add_header` line) (source: https://gist.github.com/michiel/1064640):

```
location /fcgi-bin/iipserver.fcgi {
    fastcgi_pass    iip;
    fastcgi_param   PATH_INFO $fastcgi_script_name;
    fastcgi_param   REQUEST_METHOD $request_method;
    fastcgi_param   QUERY_STRING $query_string;
    fastcgi_param   CONTENT_TYPE $content_type;
    fastcgi_param   CONTENT_LENGTH $content_length;
    add_header 'Access-Control-Allow-Origin' '*';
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

Once you have changed your server configuration, the canvas plugin should be able to manipulate images properly.

## Using the highlight plugin

The highlight plugin allows you to highlight regions on a page. This is useful for annotating certain parts of a document, or for displaying search results with specific regions in mind.

First, you need to set `enableHighlight` when instantiating Diva:
```html
<script type="text/javascript">
    $(document).ready(function() {
        $('#diva-wrapper').diva({
            enableAutoHeight: true,
            fixedHeightGrid: false,
            iipServerURL: "http://coltrane.music.mcgill.ca/fcgi-bin/iipsrv.fcgi",
            objectData: "/demo/beromunster.json",
            imageDir: "/mnt/images/beromunster",
            enableHighlight: true
        });
    });
</script>
```

Now, you can use the highlight plugin's methods on a Diva instance to highlight regions on a page. For example:
```javascript
// Instantiate Diva
var diva = $('#diva-wrapper').data('diva');
// Define a page region to be highlighted
var region = {'width': 350, 'height': 100, 'ulx': 500, 'uly': 200, 'divID': highlight};
// Apply the highlight to the first page
diva.highlightOnPage(0, [region]);
```

The available methods you can use to highlight using the highlight plugin are as follows:

##### highlightOnPage (pageIndex, regions, colour, divClass, callback)

parameters:
* `pageIndex` - The page index of the page to be highlighted
* `regions` - An array of regions to highlight on the page. Each region is specified as an object of the following format:
```javascript
{
    'width': 350,
    'height': 100,
    'ulx': 500,
    'uly': 200,
    'divID': 'highlight'
}
```

The `divID` attribute of the regions object is useful, as it can be passed into the `goToHighlight` function to navigate to a particular highlight.

Where 'ulx' is the x-coordinate of the upper-left corner of the box to be highlighted, and 'uly' is the y-coordinate. This example would highlight a box of width 350 pixels and height 100 pixels, starting at the coordinate (500, 200). The coordinates, width, and height of highlights are specified at the maximum zoom level (original size of the images).
* `colour` (optional) - A colour for the highlighted boxes, specified in RGBA CSS format (i.e. `(255, 0, 0, 0.5)` for 50% transparent red)
* `divClass` (optional)- The CSS class name that will be applied to new highlight boxes

##### highlightOnPages (pageIndexes, regions, colour, divClass)
parameters:
* `pageIndexes` - An array of the page indexes to be highlighted
* `regions` - An array of regions to be highlighted
* `colour` (optional) - A colour for the highlighted boxes, specified in RGBA CSS format (i.e. `(255, 0, 0, 0.5)` for 50% transparent red)
* `divClass` (optional)- The CSS class name that will be applied to new highlight boxes

Highlights regions on multiple pages. See `highlightOnPage()`.

##### removeHighlightsOnPage (pageIndex)

Resets the highlights for a single page. Note that page index refers to the 0-indexed page number, so that page index is one less than the page number visible in Diva.

##### gotoHighlight (divID)
parameters:
* `divID` - The ID of the highlight div to jump to. This ID must be attached to the div using .highlightOnPage(s) as the highlight may not be currently appended to the DOM.

Jumps to an existing highlight in the document and centres the viewer pane on the highlight. The `divID` should be added to highlights upon their creation using the regions object parameter of `highlightOnPage()`.

##### gotoNextHighlight()

Jumps to the next highlight in the document and centres the viewer pane on the highlight.

##### gotoPreviousHighlight()

Jumps to the previous highlight in the document and centres the viewer pane on the highlight.

##### resetHighlights()

Reset the highlights object and removes all highlights from the document.

See `source/js/plugins/highlight.js` for technical details of how and when the highlights are drawn.

## Using the pagealias plugin

The pagealias plugin allows page numbers to be set up with custom aliases for different numbering schemas. This plugin is purely cosmetic and will only change the "Page __ of __" display and create functions that run in parallel with their non-aliased equivalents.

### Necessary settings

Diva needs to be instantiated with one or both of the following settings:

1) a pageAliases dictionary attribute, structured as {(0-indexed page index): (aliased page index)}. For example, a document with three "forward" pages may be constructed as:

    {0: 'i', 1: 'ii', 2: 'iii'}

This object does not need to have a complete list of possible page indices.

2) a pageAliasFunction function that takes in a 0-indexed integer value (the original page index) and returns either the aliased page index or the boolean value "false". For example, the default mapping from 0-index to 1-index may be constructed as:

    pageAliasFunction: function(originalPageIndex)
    {
        return originalPageIndex + 1;
    }

When an aliased function is called, the plugin will first try to find the page alias in the pageAliases dictionary attribute. If this fails, the plugin will then pass the original page index into the pageAliasFunction function. If this function returns a boolean "false" (NOT a number 0 or an undefined), the plugin will revert to the default page index.

### Public functions

#### getAliasForPageIndex(originalPageIndex)
Will return the first of the following three values that is not "undefined" or boolean "false" for a given original index originalPageIndex:
* Explicit alias as defined in pageAliases dictionary
* Result of pageAliasFunction
* originalPageIndex + 1 (to simulate the original mapping)

Else the function will return false.

#### getPageIndexForAlias(aliasedNumber) and getPageIndicesForAlias(aliasedNumber)
Returns the first page index found for a given aliased number or false if not found. This may cause issues if a specific alias is found for multiple page indices; use getPageIndicesForAlias if this is the case.

Former returns a number or "false", latter returns an array of values found. Array may be empty.

#### getCurrentAliasedPageIndex
Returns the aliased page index for the current page.

#### gotoPageByAliasedNumber(aliasedNumber, xAnchor, yAnchor)
Serves as an aliased wrapper for https://github.com/DDMAL/diva.js/wiki/Public-Methods#gotopagebynumber.

See source/js/plugins/pagealias.js for technical details of how this plugin works.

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

If you're using the minified version, it's recommended that you re-minify from the source files rather than modifying `diva.min.js` directly. Simply exclude the relevant `source/js/plugins/pluginname.js` file from the compilation command, or, if you're using `gulp develop:compile`, just delete the Javascript file for the plugin.

**Images**

The plugin icon should be found in `build/img/plugins/pluginname.png`, which can be safely deleted if you wish to remove that plugin. If the plugin comes with other images, they will be found under the `build/img/plugins/pluginname/` directory. The default plugins don't make use of any other images.

# Tutorial: Writing your own plugin

For this tutorial, we will write a simple "info" plugin. This plugin is left as a tutorial instead of being included in the codebase because it's highly dependent on what is being served, etc. (depends on the needs of the user).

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

  ![Mouseover text screenshot](img/download-plugin.png "Also this")
* `init`: a function executed near the beginning of the initialisation process, usually before the first AJAX request has completed. The Diva settings object is passed to this function automatically.

<a name="plugins-events"></a>
You may wish to subscribe a function to the [`ObjectDidLoad`](https://github.com/DDMAL/diva.js/wiki/Events-System#objectdidload) event to run after the AJAX request to the URL specified in [`objectData`](https://github.com/DDMAL/diva.js/wiki/Settings#objectdata) has completed.

The [`ViewerDidTerminate`](https://github.com/DDMAL/diva.js/wiki/Events-System#viewerdidterminate) event is triggered when the Diva instance's [destroy() method](https://github.com/DDMAL/diva.js/wiki/Public-Methods#destroy) is called. Every plugin should have a method subscribed to `ViewerDidTerminate` that cleans up any data or DOM elements introduced by the plugin.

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

### To enable your plugin
When the Diva instance is initialized, Diva only loads plugins for which there is a corresponding `enable[PluginName]` setting. To load your new plugin, you should include this setting. For example, if we wish to use the download plugin, our [Diva initialization block](https://github.com/DDMAL/diva.js/wiki/Installation#the-html-file) should contain `enableDownload: true` in the options section.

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

Then we would simply need to compile the LESS (`lessc source/css/imports.less > build/css/diva.css`, with the optional `-x` flag for minifying, or just `gulp develop:styles`). One of the benefits of writing in LESS rather than CSS is that you can use any of the mixins and variables defined for other components of Diva (the `.pretty-shadow` mixin used above is one example).

## The images

Save the page tool icon (the one that appears above each page) as `build/img/plugins/info.png`. It is suggested that the icon be approximately 20 by 20 pixels with a predominantly dark grey background (the default plugin icons use #424242).

Here's an example of an info icon (feel free to use it for any purpose): ![Example info icon](img/info-icon.png)

If other images are needed for this plugin, they should be placed in a directory called `info/` under `build/img/plugins`.