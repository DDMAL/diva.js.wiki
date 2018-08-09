<table><tr><td>
<h5>Contents</h5>
<ol>
<li><a href="#plugins">Plugins</a></li>
<ol>
    <li><a href="#the-download-plugin">The download plugin</a></li>
    <li><a href="#the-canvas-plugin">The canvas plugin</a></li>
    <li><a href="#the-metadata-plugin">The metadata plugin</a></li>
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

Diva.js has a modular plugin system that allows developers to easily add page (and now instance) level functionality. There are three included plugins that are enabled by default: the download plugin, the manipulation plugin, and the metadata plugin. This wiki page contains documentation on configuring or disabling the existing plugins as well as a tutorial on how to create a new plugin.

Starting from Diva version 6, plugins are enabled in the following way in the `index.html` file:  
First, start by declaring the path
```
<script src="build/plugins/download.js"></script>
<script src="build/plugins/manipulation.js"></script>
<script src="build/plugins/metadata.js"></script>
```
Then, add each plugin when instantiating Diva
```
<script>
    document.addEventListener('DOMContentLoaded', function ()
    {
        let diva = new Diva('diva-wrapper', {
            objectData: "manifest.json",
            plugins: [Diva.DownloadPlugin, Diva.ManipulationPlugin, Diva.MetadataPlugin]
        });
    }, false)
</script>
```
# Plugins

## The download plugin

This plugin allows users to download the image for a page, in JPEG format, at the current resolution. The most basic version results in a new tab or window opened containing the image rather than the image actually being downloaded, due to limitations in client-side scripts. It is, however, possible to route it through another service, for instance a PHP script, which can send the `Content-disposition` header. This header tells the browser to download the file rather than displaying it, i.e. `Content-Disposition: attachment; filename="<image.jpg>`.

The Javascript part of the plugin does not need any configuration.

## The manipulation plugin

This plugin allows users to adjust the settings for a page by applying and altering varying image filters, such as brightness and contrast, in a popup pane.

## The metadata plugin

This plugin allows users to see the metadata of a IIIF manifest, by displaying it in a modal on top of the viewer. The modal can be dragged around to prevent it from obstructing the viewer while being open. 

## Disabling a plugin

To temporarily disable a plugin for testing or because you have no need of that functionality for a particular instance of Diva, simply exclude it from the list of plugins under the `plugins` setting when instantiating Diva.  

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
* `init`: a function executed near the beginning of the initialisation process, usually before the first AJAX request has completed. The Diva settings object and diva instance are both passed to this function automatically.

<a name="plugins-events"></a>
You may wish to subscribe a function to the [`ObjectDidLoad`](https://github.com/DDMAL/diva.js/wiki/Events-System#objectdidload) event to run after the AJAX request to the URL specified in [`objectData`](https://github.com/DDMAL/diva.js/wiki/Settings#objectdata) has completed.

The `ViewerWillTerminate` event is triggered when the Diva instance's [destroy() method](https://github.com/DDMAL/diva.js/wiki/Public-Methods#destroy) is called. Every plugin should have a method subscribed to `ViewerWillTerminate` that cleans up any data or DOM elements introduced by the plugin.

Now, to register the plugin with diva, we must pass the plugin object as an argument to `diva.registerPlugin`.  If we have a very simple plugin that does not require local variables, we could add the object directly, using object literal syntax:

```js
diva.registerPlugin({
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
diva.registerPlugin((function () {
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

Save the page tool icon (the one that appears above each page) as `source/img/plugins/info.png`. It is suggested that the icon be approximately 20 by 20 pixels with a predominantly dark grey background (the default plugin icons use #424242). In order to minify the build size, the images are included in the CSS through `data-URI`s. To do so in LESS, use the data-uri() function to generate such links when building the source. In this case, the icon should be included in the CSS with `background: data-uri('../img/plugins/info.png');`.

Here's an example of an info icon (feel free to use it for any purpose): ![Example info icon](img/info-icon.png)