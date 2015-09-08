Diva.js comes with three plugins that are enabled by default. The canvas and download plugins add small icons to the top left of every page in document view which, when clicked, activate their respective plugins:

[[img/plugin-icons.png]]

These icons are for the canvas plugin and the download plugin respectively. You
can find an explanation of what they do below. Note that one or both may be
disabled for a particular document viewer, or could be configured with
different settings. Instructions on configuring the default plugins is
available [here](https://github.com/DDMAL/diva.js/wiki/The-API-and-Plugins#existing-plugins). See also the [Autoscroll plugin](#the-autoscroll-plugin), the [IIIF Highlight plugin](#the-iiif-highlight-plugin) and the [IIIF Metadata plugin](#the-iiif-metadata-plugin).

To enable or disable a given plugin, add `settings.enable[PluginName]: true` when instantiating Diva in your HTML. For example:
```html
<script type="text/javascript">
    $(document).ready(function() {
        $('#diva-wrapper').diva({
            // ... other settings ...
            enableCanvas: true,
            enableDownload: false,
            enableIIIFMetadata: true,
            enableAutoscroll: true
        });
    });
</script>
```

Additionally, site administrators can create custom plugins. More information
on that is available [here](https://github.com/DDMAL/diva.js/wiki/The-API-and-Plugins#tutorial-writing-your-own-plugin).

If you are interested in using the Highlight plugin's API to highlight regions of pages in Diva or the Page Alias plugin's API to create new page number schemas, see the API documentation [here](https://github.com/DDMAL/diva.js/wiki/The-API-and-Plugins).

## The canvas plugin

[[img/canvas-icon.png]]

This plugin provides a way to perform basic image manipulation. Clicking on the
icon will open a pane that takes over the browser window (in a similar manner
to fullscreen mode). On the left side of the screen is a small "tools" window
containing a miniature preview of the image and several sliders that can adjust
to modify the image.

The sliders you can adjust are as follows:

* Contrast. Default range: -1.00 to 3.00. Initial value: 1.00.
* Brightness. Default range: -100 to 150. Initial value: 0.
* Rotation (clockwise). Default range: 0 to 359&deg;. Initial value: 0&deg;.
* Zoom level. Default range: the minimum zoom level to the maximum zoom level
  (less on touch devices; see the last paragraph). Initial value: the current
  zoom level.

To adjust a particular slider, click on the relevant icon. When you move the
slider, the preview image will be updated immediately, but the larger image is
only updated when you click the "Apply" button, for performance reasons. For
especially large images, applying changes can take a very long time (locking
the browser in the process), so it's a good idea to be cautious about viewing
images at high zoom levels, especially if you're on a low-powered computer.

To navigate the image, you can click-and-drag (one-finger scroll on a touch
device), use the scroll wheel, arrow keys, or scrollbars, or click on the preview (the blue
box shows you where you currently are). You can see a screenshot of this
feature in action below.

[[img/canvas-demo.jpg]]

Diva.js will remember any changes you've applied, so that the next time you
activate the canvas plugin for the same image, the changes that you last applied will
be reapplied. You can tell if a page has had changes applied to it by looking
at the colour of the plugin icon in document view &mdash; if it is blue, then
changes have been applied:

[[img/modified-canvas-icon.png]]

To restore the default view and tell diva.js to stop remembering your changes,
simply click "Reset all" then "Apply". Note that diva.js can only remember
changes that you've made with the same computer and browser that you are
currently using, and while it does persist between browser/computer restarts
you can force it to forget any stored changes by clearing your localStorage.

This plugin will work in all browsers that support the HTML5 `canvas` element,
including IE9+, Firefox 2+, Safari 3.1+, Chrome 4+, and Opera 9+.

If you are viewing the plugin on a touch device (e.g., an iPad), then there are
some limitations to using this plugin due to hardware constraints.

## The download plugin

[[img/download-icon.png]]

This plugin allows you to download an image for the page, at the current zoom
level, in JPEG format. Click on the icon and a new tab or window will be
opened to a page containing only the image. To download it to your computer,
right-click the image and save it.

## The Autoscroll plugin

[[img/autoscroll-plugin.png]]

This plugin, activated by clicking the play button in the toolbar, automatically scrolls the page at a variable rate. This may be helpful if you have an image of sheet music and wish to sing or play along hands-free.

## The IIIF Highlight plugin

This plugin displays annotations embedded in the manifest specified in the [`objectData`](https://github.com/DDMAL/diva.js/wiki/Settings#objectdata) setting. It draws highlights according to the page region specified by each annotation, and when the mouse hovers over the region, a tooltip with the annotation text is displayed. [See the demo](http://ddmal.github.io/diva.js/try/iiif-highlight-pages/).

For Diva to display an annotation, it must be embedded in the [canvas `otherContent` property](http://iiif.io/api/presentation/2.0/#canvas). Diva will display a JSON annotation list with `"@type":"sc:AnnotationList"`. See details below.

Here is an example of a canvas with an annotation list embedded in the `otherContent` property:

```js
{
    @id: "http://www.e-codices.unifr.ch/metadata/iiif/csg-0390/canvas/csg-0390_027.json",
    @type: "sc:Canvas",
    label: "27",
    height: 8176,
    width: 6132,
    images: [
        // ...
    ],
    otherContent: [
        {
            @id: "http://dev.simssa.ca/iiif/csg-0390_027/list.json",
            @type: "sc:AnnotationList"
        }
    ]
}
```

And an annotation within `csg-0390_027/list.json`:

```js
[
    {
        on: "http://www.e-codices.unifr.ch/metadata/iiif/csg-0390/canvas/csg-390_027.json#xywh=836,674,38,59",
        motivation: "oa:classifying",
        resource:
        {
            chars: "Clivis Simple",
            @type: "cnt:ContentAsText",
            language: "en",
            format: "text/plain"
        },
        @context: "http://iiif.io/api/presentation/2/context.json",
        @id: "http://dev.simssa.ca/iiif/csg-390_027/2",
        @type: "oa:Annotation"
    },
    // ...
]
```

## The IIIF Metadata plugin

[[img/iiif-metadata.png]]

This plugin shows a 'Details' link underneath the document title, centered above the viewer pane. When clicked, an overlay containing the document metadata read from the [IIIF Manifest](http://iiif.io/api/presentation/2.0/#presentation-resource-properties) is displayed. Click 'Details' again to hide the overlay.