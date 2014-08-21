Diva.js uses a number of variables that behave like instance variables but are instead stored in a private `settings` object. Some can be set by the user, as explained in the User-configurable settings section below. Others cannot be modified by the user when creating the document viewer, as their default values may be necessary for the document viewer for work; these settings are listed in the [Other settings](#other-settings) section.

These settings are all referenced in the form `settings.variableName` within the actual code. For instance, to access or change the fixedPadding while in diva.js (or from a plugin), use `settings.fixedPadding`.

These are settings that can be specified by the user when creating the diva.js instance. They are found in the `defaults` array. All of them have values that they default to if they are not specified by the user; however, some settings need to be configured for the document viewer to function properly.

These settings can be set upon instantiating the document viewer, in the following format:

```javascript
$('#diva-wrapper').diva({
    // ...
    settingName: 'Some string',
    anotherSettingName: false,
    // ...
});
```

Required settings:
* [`objectData`](#objectdata)
* [`iipServerURL`](#iipserverurl)
* [`imageDir`](#imagedir)

Find the full list of such settings below.

# User-configurable Settings

* [adaptivePadding](#adaptivepadding)
* [arrowScrollAmount](#arrowscrollamount)
* [blockMobileMove](#blockmobilemove)
* [objectData](#objectdata)
* [enableAutoHeight](#enableautoheight)
* [enableAutoTitle](#enableautotitle)
* [enableAutoWidth](#enableautowidth)
* [enableCanvas](#enablecanvas)
* [enableDownload](#enabledownload)
* [enableFilename](#enablefilename)
* [enableFullscreen](#enablefullscreen)
* [enableGotoPage](#enablegotopage)
* [enableGridIcon](#enablegridicon)
* [enableGridControls](#enablegridcontrols)
* [enableKeyScroll](#enablekeyscroll)
* [enableSpaceScroll](#enablespacescroll)
* [enableLinkIcon](#enablelinkicon)
* [enableSpaceScroll](#enablespacescroll)
* [enableToolbar](#enabletoolbar)
* [enableZoomControls](#enablezoomcontrols)
* [fixedPadding](#fixedpadding)
* [fixedHeightGrid](#fixedheightgrid)
* [goDirectlyTo](#godirectlyto)
* [iipServerURL](#iipserverurl)
* [inFullscreen](#infullscreen)
* [inGrid](#ingrid)
* [imageDir](#imagedir)
* [maxPagesPerRow](#maxpagesperrow)
* [maxZoomLevel](#maxzoomlevel)
* [minPagesPerRow](#minpagesperrow)
* [minZoomLevel](#minzoomlevel)
* [onModeToggle](#onmodetoggle)
* [onViewToggle](#onviewtoggle)
* [onJump](#onjump)
* [onPageLoad](#onpageload)
* [onReady](#onready)
* [onScroll](#onscroll)
* [onScrollDown](#onscrolldown)
* [onScrollUp](#onscrollup)
* [onZoom](#onzoom)
* [onZoomIn](#onzoomin)
* [onZoomOut](#onzoomout)
* [pageLoadTimeout](#pageloadtimeout)
* [pagesPerRow](#pagesperrow)
* [rowLoadTimeout](#rowloadtimeout)
* [throbberTimeout](#throbbertimeout)
* [tileHeight](#tileheight)
* [tileWidth](#tilewidth)
* [toolbarParentSelector](#toolbarparentselector)
* [verticallyOriented](#verticallyoriented)
* [viewerHeightPadding](#viewerheightpadding)
* [viewerWidthPadding](#viewerwidthpadding)
* [viewportMargin](#viewportmargin)
* [zoomLevel](#zoomlevel)

### adaptivePadding

*   **Required:** No
*   **Default value:** 0.05
*   **Comment (in the code):** The ratio of padding to the page dimension

A float, between 0 and 1, that determines the padding between pages (vertically) and around the edges of pages (horizontally) based on the average height and width of the pages in the document. For instance, if set to 0.05, horizontal padding will be 5% of the average width and vertical padding will be 5% of the average height. Note that if there are any plugins with icons enabled, the vertical padding will be at least 40 pixels to make room for the icons above each page. 

To disable adaptive padding and instead used a fixed padding per page, set this to 0; the fixed padding per page can then be set in [`settings.fixedPadding`](#fixedpadding).

### arrowScrollAmount

*   **Required:** No
*   **Default value:** 40
*   **Comment (in the code):** The amount (in pixels) to scroll by when using the arrow keys

An integer that specifies the scroll amount when [`settings.enableKeyScroll`](#enablekeyscroll) is set to true. If `enableKeyScroll` is false, the arrow keys defer to default browser behavior and this setting has no effect.

### blockMobileMove

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Prevent moving or scrolling the page on mobile devices

By default, users viewing the document from a touch device (e.g. an iPad) are unable to move the webpage, to give it more of an app-like feel. This also results in users being unable to scroll the page, which is fine if the document viewer is the only element on the page; if this is not the case, then this behaviour is undesired, in which case it can be disabled by setting `blockMobileMove` to false.

### objectData

*   **Required:** Yes
*   **Default value:** none
*   **Comment (in the code):** URL to the JSON file that provides the object dimension data

The address to the script serving up the JSON data. Note that this URL must be on the same domain (including subdomain and port) as the frontend. If the document viewer is located on a different server than the JSON file, the webserver serving the JSON should be configured for CORS. See more about this issue in our [setup documentation](https://github.com/DDMAL/diva.js/wiki/Installation#a-note-about-cross-site-requests).

`objectData` can be specified as either a relative or absolute path. There is ordinarily no need to include the domain name and port as they will be the same as the domain name and port of the document viewer page.

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    objectData: '/diva.js/try/demo/beromunster.json',
    // ...
});
```

### enableAutoHeight

*   **Required:** No
*   **Default value:** false
*   **Comment (in the code):** Automatically adjust height based on the window size

This setting controls automatic height detection. If set to false, the document viewer will not dynamically resize based on the height of the window if you use a pixel dimension in your CSS. You can use a pixel measurement or percentage measurement in your CSS; if you use a percentage, make sure that the Diva element's parent element has a determinate height. Enabling automatic height detection is only recommended if the viewer is the only element on the page, or if there is nothing beneath it. Consequently, this is disabled by default.

Regardless of this setting, the document viewer will always fill the window in fullscreen mode.

### enableAutoTitle

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Shows the title within a div of id diva-title

If set to true, Diva displays the title (the name of the unprocessed input image directory) above the document viewer. The title is a div element with id `?-diva-title` (where ? is the number of the document viewer, 1-indexed). This probably only needs to be set to false if you don't want the title to appear at all, or want it to appear somewhere completely different in the document, or want to add something before or after the title; for the latter cases, you can get the title of the document using the `getItemTitle()` method. If you just want to change the appearance of the title you can easily do so through CSS, by targeting the 'diva-title' class.

### enableAutoWidth

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Automatically adjust width based on the window size

This setting controls automatic width detection. When **enableAutoWidth** is set to true, Diva dynamically resizes to maintain its initial proportion relative to the browser window size. If the outer container has no `width` CSS property, this means the Diva element will fill the browser window width, with a margin determined by [viewerWidthPadding](#viewerwidthpadding).

When **enableAutoWidth** is set to false, Diva simply fills its parent element. You can then control Diva's width easily by setting the `width` CSS property on the Diva element. See an example [here](https://github.com/DDMAL/diva.js/wiki/Integrating-Diva#enableautowidth).

### enableCanvas

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Used for the canvas plugin

Set this to false to disable the canvas plugin. A user's guide to the canvas plugin can be found [here](https://github.com/DDMAL/diva.js/wiki/Using-the-Plugins#the-canvas-plugin). You can also configure certain settings used by the canvas plugin; more information on that can be found [here](https://github.com/DDMAL/diva.js/wiki/The-API-and-Plugins#configuring-the-canvas-plugin).

### enableDownload

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Used for the download plugin

Set this to false to disable the download plugin. A user's guide to the download plugin can be found [here](https://github.com/DDMAL/diva.js/wiki/Using-the-Plugins#the-download-plugin)).

### enableFilename

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Uses filenames and not page numbers for links (i=bm_001.tif, not p=1)

If set to true, the `p` hash parameter will be disabled and the viewer will instead make use of the `i` [hash parameter](#enablelinkicon), which uses the filename. For instance, to go to the second page, one would have to specify `i=bm_002.tif` instead of `p=2`.

### enableFullscreen

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Enable or disable fullscreen icon (mode still available)

Enable or disable the appearance of the fullscreen icon, which toggles fullscreen mode. If set to false, the icon will not appear, but it will still be possible to toggle fullscreen mode through the [public functions](https://github.com/DDMAL/diva.js/wiki/Public-Methods#togglefullscreenmode) and the `f` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash).

### enableGotoPage

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** A "go to page" jump box

When true, a "Go to page" input field is displayed in the upper right corner. It can be used can enter a page number to jump to (shown in the screenshot below):

![img/jumping-to-a-page.png]

### enableGridIcon

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** A grid view of all the pages

Set to true if you want to enable the icon for toggling grid view. If this is set to false, the icon will not appear but it will still be possible to toggle grid view using the [public functions](https://github.com/DDMAL/diva.js/wiki/Public-Methods#togglegridview) and the `g` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash).

### enableGridControls

*   **Required:** No
*   **Default value:** 'buttons'
*   **Comment (in the code):** Specify control of pages per grid row in Grid view. Possible values: 'buttons' (+/-), 'slider'. Any other value disables the controls.

Sets the type of (or deactivates) the "pages per row" control in grid view. Can be set to 'buttons' to display plus and minus buttons, 'slider' to display a pages-per-row slider, or 'none' to not display any control. If set to 'none', then it's not possible to change the number of pages per row except through the `n` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash).

### enableKeyScroll

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Captures scrolling using the arrow and page up/down keys regardless of page focus. When off, defers to default browser scrolling behavior.

When set to true, the user can scroll through the document by using the arrow, page up, and page down keys anywhere on the page. This overrides the default arrow and page up/down keys behaviour of scrolling the page (as opposed to the document viewer), and can be disabled if desired (i.e. if there is other content on the webpage that the user may wish to scroll).

### enableSpaceScroll

*   **Required:** No
*   **Default value:** false
*   **Comment (in the code):** Scrolling down by pressing the space key

When set to true, pressing the spacebar scrolls the document viewer rather than the entire webpage.

### enableLinkIcon

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Controls the visibility of the link icon

Controls the presence of the link icon, in the top right corner. If set to false, the icon will no longer appear but the [hash parameters](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash) will still work. 

### enableSpaceScroll

*   **Required:** No
*   **Default value:** false
*   **Comment (in the code):** Scrolling down by pressing the space key

If set to true, the user can scroll down through the document by pressing the space key anywhere on the page. Set to false initially to prevent interference with search bars or input boxes.

### enableToolbar

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Enables the toolbar. Note that disabling this means you have to handle all controls yourself by using Diva's [Public Methods].

When set to true, shows the toolbar.

### enableZoomControls

*   **Required:** No
*   **Default value:** 'buttons'
*   **Comment (in the code):** Specify controls for zooming in and out. Possible values: 'buttons' (+/-), 'slider'. Any other value disables the controls.

Sets the type of (or deactivates) the zoom control in document view. Can be set to 'buttons' to display plus and minus buttons, 'slider' to display a zoom slider, or 'none' to not display any zoom control. If set to 'none', then the user can still zoom in and out, but can only do it through double-clicking (or pinch-zooming on a touch device).

### fixedPadding

*   **Required:** No
*   **Default value:** 10
*   **Comment (in the code):** Fallback if adaptive padding is set to 0

The number of pixels of padding between pages and on the left and right sides of pages. Only used if [`settings.adaptivePadding`](#adaptivepadding) is set to 0. If the width of the pages is sufficiently smaller than the width of the document viewer, then the width will vary; however, this setting will always dictate the minimum width when adaptive padding is set to 0.

### fixedHeightGrid

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** So each page in grid view has the same height (only widths differ)

If set to true, all images will have the same height in grid view. If set to false, they will all have the same width. If you know that all of your images have the exact same dimensions, then this setting doesn't matter and they will all have the same width and height. If one or more of the images is significantly wider than the rest, then you may wish to set this to false; otherwise, keep it at true.

Here is an example of a document with one page significantly wider than the rest, with `fixedHeightGrid` set to false:

![Screenshot](img/fixed-width-grid.png)

The alternative for this document would be to set it to true, resulting in the following sparse-looking grid:

![Screenshot](img/fixed-height-grid.png)

### goDirectlyTo

*   **Required:** No
*   **Default value:** 0
*   **Comment (in the code):** Default initial page to show (0-indexed)

This determines the first page that is shown when loading the document viewer. It is zero-indexed, so to load page number 10 (as seen in the page number label on Diva), set this to 9. Overridden by the `p` or `i` [hash parameters](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash) (see [`settings.enableFilename`](#enablefilename)).

### iipServerURL

*   **Required:** Yes
*   **Default value:** 0
*   **Comment (in the code):** The URL to the IIPImage installation, including the `?FIF=`

The address to the IIPImage server script serving the image. Example:

```javascript
$('#diva-wrapper').diva({
    // ...
    iipServerURL: "http://www.example.com/fcgi-bin/iipsrv.fcgi",
    // ...
});
```

See [our documentation on setting up IIP Image Server](https://github.com/DDMAL/diva.js/wiki/Installation#setting-up-the-backend-iipimage).

### inFullscreen

*   **Required:** No
*   **Default value:** false
*   **Comment (in the code):** Set to true to load fullscreen mode initially

Set to true to enter fullscreen mode initially (upon page load). Can be overridden if the `f` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash) is set to false.

### inGrid

*   **Required:** No
*   **Default value:** false
*   **Comment (in the code):** Set to true to load grid view initially

Set to true to enter grid view initially (upon page load). Can be overridden if the `g` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash) is set to false. 

### imageDir

*   **Required:** Yes
*   **Default value:** null

The absolute path of the directory that contains the images on the IIP Image Server if you don't have the `FILESYSTEM_PREFIX` variable set for IIP; otherwise, the path of the images relative to `FILESYSTEM_PREFIX`. 

Example:

```javascript
$('#diva-wrapper').diva({
    // ...
    imageDir: "/mnt/images/beromunster",
    // ...
});
```

> Compatibility note: Previous versions of Diva appended this to the end of the `iipImageServer` setting. As of 2.2.1 this is a separate setting.

### maxPagesPerRow

*   **Required:** No
*   **Default value:** 8
*   **Comment (in the code):** Maximum number of pages per row, grid view

Controls the maximum number of pages per row to display in grid view. Should be equal to or greater than [`settings.minPagesPerRow`](#minpagesperrow). If it is not, it will be set to `settings.minPagesPerRow`(#minpagesperrow). This value is used by the grid slider and when validating the `n` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash).

### maxZoomLevel

*   **Required:** No
*   **Default value:** -1
*   **Comment (in the code):** Optional; defaults to the max zoom returned in the JSON response

Controls the maximum zoom level in document view. Should be equal to or less than the actual largest zoom level of the document as determined by IIP Image Server. If it is not, it will be set to this level. This value is used by the zoom controls and when validating the `z` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash).

### minPagesPerRow

*   **Required:** No
*   **Default value:** 2
*   **Comment (in the code):** 2 for the spread view. Recommended to leave it

Controls the minimum number of pages per row to display in grid view. Should be at least 2 (if not, will be set to 2). This value is used by the pages-per-row control in grid view and when validating the `n` [hash parameter](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash).

### minZoomLevel

*   **Required:** No
*   **Default value:** 0
*   **Comment (in the code):** Defaults to 0 (the minimum zoom)

Controls the minimum zoom level in document view. This must be greater than or equal to 0 and less than [`settings.maxZoomLevel`](#maxzoomlevel) (or equal to it, if you wish to disable zooming entirely).

> ### onModeToggle (deprecated)

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback for toggling fullscreen mode

Callback function, executed when the user enters or exits fullscreen mode. Receives one parameter: a boolean representing whether the user is now in fullscreen mode (if it is true, then yes).

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onModeToggle: function (inFullscreen) {
        // Write your code here
    },
    // ...
});
``` 

> ### onViewToggle

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback for switching between grid and document view

Callback function, executed when the user enters or exits grid view. Receives one parameter: a boolean representing whether the user is now in grid view (if it is true, then yes).

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onViewToggle: function (inGrid) {
        // Write your code here
    },
    // ...
});
```

> ### onJump

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for jumping to a specific page (using the gotoPage feature)

A callback function that will be executed each time the user attempts to go straight to a page using the "Go to page" box. Can be wrapped in an anonymous function that takes the desired page number (0-indexed) as the parameter (optional). Will only be used if [`settings.enableGotoPage`](#enablegotopage) is set to true.

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onJump: function (pageIndex) {
        // Write your code here
    },
    // ...
});
```

> ### onPageLoad

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for loading pages

A callback function that will be executed any time a page is loaded (i.e. the page div is appended to the DOM). Takes three parameters: the page index (0-indexed), the page filename, and a string that can be used to select the page div using jQuery (`$(pageSelector)`) where `pageSelector` is the name of the parameter).

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onPageLoad: function (pageIndex, filename, pageSelector) {
        // Write your code here
    },
    // 
});
```

> ### onReady

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for initial load

Callback function, executed when (and only when) the initial load is complete. Takes the `settings` object as an optional parameter (passed by reference, so any changes made to this object will affect the document viewer's settings).

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onReady: function (settings) {
        // Write your code here
    },
    // ...
});
```

> ### onScroll

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for scrolling

A callback function that will be executed whenever any vertical or horizontal scroll event is fired within the document viewer. Scroll events occur when the user scrolls through the documents by any method, including the page up/down keys (if [`settings.enableKeyScroll`](#enablekeyscroll) is enabled), the scrollbar, dragging the viewer pane, and the mousewheel; a scroll event is also fired after each zoom and when the user attempts to jump to a specific page. Note that this function will be executed for *every* scroll event, regardless of whether the user is scrolling up or down; if it is necessary to distinguish between the two, you can assign callback functions to [`settings.onScrollUp`](#onscrollup) and [`settings.onScrollDown`](#onscrolldown) instead.

This callback takes one parameter: the current page number (0-indexed), after having scrolled. 

There are currently no callbacks for exclusively handling horizontal scrolling.

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onScroll: function (newPageIndex) {
        // Write your code here
    },
    // ...
});
```
    
> ### onScrollDown

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for scrolling down, only

A callback function that is only executed when a user scrolls down. Takes the new page number (0-based indexing) as a parameter.

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onScrollDown: function (newPageIndex) {
        // Write your code here
    },
    // ...
});
```
    
> ### onScrollUp

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for scrolling up only

A callback function that is only executed when a user scrolls up. Takes the new page number (0-based indexing) as a parameter.

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onScrollUp: function (newPageIndex) {
        // Write your code here
    },
    // ...
});
```
    
> ### onZoom

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for zooming in general

A callback function that is executed whenever a zoom event is fired on the document viewer. Such an event will be fired whenever the user moves the zoom slider, double-clicks to zoom in or out, or pinch-zooms on a touch device. The new zoom level is passed as a parameter.

If you need to distinguish between zooming in and zooming out, you can make use of [`settings.onZoomIn`](#onzoomin) and [`settings.onZoomOut`](#onzoomout) instead.

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onZoom: function (newZoomLevel) {
        // Write your code here
    },
    // ...
});
```
    
> ### onZoomIn

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for zooming in only

A callback function that is executed when a user zooms in. The new zoom level is passed as a parameter.

Format:

    $('#diva-wrapper').diva({
        // ...
        onZoomIn: function (newZoomLevel) {
            // Write your code here
        },
        // ...
    });

> ### onZoomOut

> Note: Callbacks are deprecated. Use the [Events system](https://github.com/DDMAL/diva.js/wiki/Events-System) instead.

*   **Required:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for zooming out only

A callback function that is executed when a user zooms out. The new zoom level is passed as a parameter.

Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    onZoomOut: function (newZoomLevel) {
        // Write your code here
    },
    // ...
});
```

### pageLoadTimeout

*   **Required:** No
*   **Default value:** 200
*   **Comment (in the code):** Number of milliseconds to wait before loading pages

The number of milliseconds to wait before loading a page after first determining that the page should be loaded. This timeout is useful in preventing unnecessary page loads, such as when a user is scrolling quickly through a document and doesn't wish to load all the intermediate pages that are being scrolled past.

A longer timeout results in fewer pages unnecessarily loaded, but can result in scrolling that feels less smooth and pages taking longer to load (from the user's point of view). A shorter timeout results in pages loading more immediately, but scrolling through the document can lead to many more images being downloaded than is necessary. Since the downloads are enqueued, subsequent page loads can be significantly slower. The default value has been tested on faster connections and seems to be a good middle ground, but it may not be optimal for slower connections, or for particular documents; in that case, you may wish to play around with the value until you can find one that is optimal.

### pagesPerRow

*   **Required:** No
*   **Default value:** 5
*   **Comment (in the code):** The default number of pages per row in grid view

The default number of pages to display per row in grid view. The width of each page in grid view is equal to the width of the document viewer's outer panel divided by `pagesPerRow`.

### rowLoadTimeout

*   **Required:** No
*   **Default value:** 50
*   **Comment (in the code):** Number of milliseconds to wait before loading a row

Similar to [`settings.pageLoadTimeout`](#pageloadtimeout), but for each row in grid view.

### throbberTimeout

*   **Required:** No
*   **Default value:** 100
*   **Comment (in the code):** Number of milliseconds to wait before showing throbber

The number of milliseconds to wait for the AJAX request (for the information about the document, specifically the [`objectData`](#objectdata) JSON) to be returned before showing a throbber (loading indicator icon) in the middle of the document viewer pane, as in the following screenshot:

![Screenshot](img/throbber.png)

This is useful if a user is on a slow network connection or if the image server is slow to respond.

### tileHeight

*   **Required:** No
*   **Default value:** 256
*   **Comment (in the code):** The height of each tile, in pixels; usually 256

The height of the individual tiles that make up page images, in pixels. This is configured when processing the images into tiled images using either [`process.py`](https://github.com/DDMAL/diva.js/wiki/Preparing-Your-Images) or other image processing tools. Usually tiles are 256x256, but if you have nonstandard tile sizes then you can change this. 

### tileWidth

*   **Required:** No
*   **Default value:** 256
*   **Comment (in the code):** The width of each tile, in pixels; usually 256

The width of the tiles, in pixels. See [`settings.tileHeight`](#tileheight).

### toolbarParentSelector

*   **Required:** No
*   **Default value:** null

The toolbar parent selector. If you wish the toolbar to be located in a separate element from the document viewer, set this value to the desired element. If set to `null`, it defaults to the primary Diva element.

This must be a jQuery selector, complete with a leading '#'. Format:

```javascript
$('#diva-wrapper').diva({
    // ...
    toolbarParentSelector: '#myToolbarDiv',
    // ...
});
```

### verticallyOriented

*   **Required:** No
*   **Default value:** true
*   **Comment (in the code):** Determines vertical vs. horizontal orientation

This setting indicates whether pages in document view are layed out vertically or horizontally. When set to true, the user scrolls downwards to view the next page in document view. When set to false, the user scrolls to the right to view the next page.

### viewerHeightPadding

*   **Required:** No
*   **Default value:** 15
*   **Comment (in the code):** Vertical padding when resizing the viewer, if enableAutoHeight is set

When [`enableAutoHeight`](#enableautoheight) is true, this setting determines the amount of vertical padding on the bottom of the viewer pane.

### viewerWidthPadding

*   **Required:** No
*   **Default value:** 30
*   **Comment (in the code):** Horizontal padding when resizing the viewer, if enableAutoHeight is set

When [`enableAutoWidth`](#enableautowidth) is true, this setting determines the amount of horizontal padding on either side of the viewer pane.

### viewportMargin

*   **Required:** No
*   **Default value:** 200
*   **Comment (in the code):** Pretend tiles +/- 200px away from viewport are in

The distance beyond the edge of the viewport to be counted as "within for the viewport" when loading images. Increasing this value results in slightly smoother scrolling, but can increase the amount of data transferred unnecessarily (and thus result in image loading delays when scrolling through the document). The default value of 200 was chosen because it provides a good balance between smooth scrolling and preventing unnecessary data transfer.

### zoomLevel

*   **Required:** No
*   **Default value:** 2
*   **Comment (in the code):** The initial zoom level (used to store the current zoom level)

The initial zoom level. If the zoom controls have been enabled, then this is the value the controls label will show. If this value does not lie between [`settings.minZoomLevel`](#minzoomlevel) and [`settings.maxZoomLevel`](#maxzoomlevel), then `settings.minZoomLevel` will be used for the initial zoom level.

> ** Note: The documentation below this point is currently a work in progress. **

# Other Settings
These are members of the `settings` object that can't be changed when initialising a viewer. They can, however, be changed from within a plugin.

### allTilesLoaded

*   **Initial value:** []
*   **Comment (in the code):** A boolean for each page, indicating if all tiles have been loaded

Used in [`loadPage`](#loadpage) for determining whether or not a page needs more tiles loaded.

### averageHeights

*   **Initial value:** []
*   **Comment (in the code):** The average page height for each zoom level

Used for calculating the vertical padding (stored in [`settings.verticalPadding`](#verticalpadding) if adaptive padding is enabled (i.e., if [`settings.adaptivePadding`](#adaptivepadding) is greater than 0). The vertical padding at a particular zoom level is then the product of the average height of each page at that zoom level and the adaptive padding.

If adaptive padding is disabled, this setting is not used.

### averageWidths

*   **Initial value:** []
*   **Comment (in the code):** The average page width for each zoom level

Used for calculating the horizontal padding (stored in [`settings.horizontalPadding`](#horizontalpadding) if adaptive padding is enabled. See [`settings.averageHeights`](#averageheights).

### currentPageIndex

*   **Initial value:** 0
*   **Comment (in the code):** The current page in the viewport (center-most page)

This is used to store the number (with 0-based indexing) of the page considered the "current" page, so that it can be displayed to the user. If more than one page is visible at a given time, then the current page is determined according to the scroll direction; see [`setCurrentPage()`] for more information.

### divaIsFullWindow

*   **Initial value:** false
*   **Comment (in the code):** Set to true when the parent of diva-wrapper is the body tag. Used for resizing.

When [`enableAutoWidth`](#enableautowidth) or [`enableAutoHeight`](#enableautoheight) is enabled, this setting determines whether the automatic sizing is based off of the window or of the parent element. It is automatically set to true if there are no elements other than Diva's parent element in the DOM at load time.

### doubleClickZoom

*   **Initial value:** false
*   **Comment (in the code):** Flag to determine whether handleZoom was called from a double-click

Set in [`handleDocumentDoubleClick`](#handledocumentdoubleclick). Used by `handleZoom()` to determine whether it should zoom in centered to certain coordinates on the page (if set to true), or whether the zoom should use the center of the viewport (when false).

### firstPageLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The ID of the first page loaded (value set later)

Used by `attemptPageShow()` and `attemptPageHide()` to determine the next page to load.

### firstRowLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The index of the first row loaded

See [`firstPageLoaded`](#firstpageloaded), but applicable to grid view (called by `attemptRowShow()` and `attemptRowHide()`).

### gridPageWidth

*   **Initial value:** 0
*   **Comment (in the code):** Holds the max width of each row in grid view. Calculated in `loadGrid()`

Stores the page width of pages to be loaded in grid view.

### hashParamSuffix

*   **Initial value:** ''
*   **Comment (in the code):** Used when there are multiple document viewers on a page

If there is only one document viewer on the page, this will be empty, and you can set the [hash parameters](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash) for the document viewer in the standard way (e.g. with `#z=2&f=true`). However, if there is more than one document viewer, then it becomes necessary to use a suffix for each parameter for all but the first document viewer. In this case, the first diva.js instance created will have no suffix; the second will have a suffix of '2', and the third will have a suffix of '3', etc. To target only the second document viewer, you can set the hash parameters using, e.g., `#z2=2&f2=true`.

The generated link for each document viewer takes this into account, so there is no need to worry about this when using the [`getCurrentURL`](https://github.com/DDMAL/diva.js/wiki/Public-Methods#getcurrenturl) or [`getURLHash`](https://github.com/DDMAL/diva.js/wiki/Public-Methods#geturlhash) public methods (or the link icon).

### heightProportion

*   **Initial value:** 0
*   **Comment (in the code):** Stores the original proportion between parentSelector.height and window.height

When `enableAutoHeight`(#enableautoheight) is enabled, `heightProportion` is used in [`adjustBrowserDims()`](https://github.com/DDMAL/diva.js/wiki/Public-Methods#adjustbrowserdims) to determine the proportion of the element containing the document viewer to the page.

### horizontalOffset

*   **Initial value:** 0
*   **Comment (in the code):** Used in documentScroll for scrolling more precisely

Used by `gotoPage`: if, upon reload, the document viewer needs to display a certain page at a certain horizontal position (i.e. the user has double-clicked to zoom into a certain area or has been sent a link to that section of the page), horizontalOffset determines that offset. It is relative to the page (i.e. not including content to the left or right of the current page). If you need to translate a horizontal offset into an offset that includes content other than the current page, use [`pageLeftOffsets`](#pageleftoffsets) or [`horizontalPadding`](#horizontalpadding) depending on whether you are in [vertical or horizontal orientation].

### horizontalPadding

*   **Initial value:** 0
*   **Comment (in the code):** Either the fixed padding or adaptive padding

See [`settings.fixedPadding`](#fixedpadding) and [`settings.adaptivePadding`](#adaptivepadding) for details on how this is calculated.

### ID

*   **Initial value:** null
*   **Comment (in the code):** The prefix of the IDs of the elements (usually 1-diva-)

This is used to accommodate multiple document viewers on a page. The first (or only) document viewer on the page will have a prefix of `1-diva`; subsequent document viewers will have prefixes of `2-diva`, `3-diva`, etc. This means that any element created in the DOM will look something like this (replacing 1 with the actual document viewer number):

```html
<div id="1-diva-something"></div>
```

This is to ensure that all the elements have unique IDs (as is required for the HTML to be valid), even if there are multiple instances of diva.js on the page.

See also [`settings.selector`](#selector).

### innerSelector

*   **Initial value:** ''
*   **Comment (in the code):** settings.selector + 'inner', for selecting the .diva-inner element

Used with jQuery: `$(settings.innerSelector)`.

### itemTitle

*   **Initial value:** ''
*   **Comment (in the code):** The title of the document

The title is determined from the name of the directory containing the images, with all dashes and underscores converted to spaces and title-case applied. For example, `some-folder` and `some_folder` would both become "Some Folder".

If [`settings.enableAutoTitle`](#enableautotitle) is enabled, then this title is shown on the page within a div with class `.diva-title`. To prevent it from showing up, simply set `settings.enableAutoTitle` to false.

### lastPageLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The ID of the last page loaded (value set later)

See [`firstPageLoaded`](#firstpageloaded).

### lastRowLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The index of the last row loaded

See [`firstPageLoaded`](#firstpageloaded), but applicable to grid view (called by `attemptRowShow()` and `attemptRowHide()`).

### loaded

*   **Initial value:** -1
*   **Comment (in the code):** A flag for when everything is loaded and ready to go.

True once all initial viewer loading and setup is complete. Used by the `checkLoaded()` function to prevent public functions from being called when there is not yet any corresponding data to return.

### maxWidths

*   **Initial value:** []
*   **Comment (in the code):** The width of the widest page for each zoom level

Used for determining the width of the `.diva-inner` element when the viewer is in [horizontal orientation](#verticallyoriented). At lower zoom levels, the widest page is usually less wide than the document viewer itself, in which case the width of the `.diva-inner` element will just be set to the width of the document viewer. Otherwise, the width of the widest page (plus the horizontal padding on either side, if any) will be the width of the inner element.

### maxHeights

*   **Initial value:** []
*   **Comment (in the code):** The height of the tallest page for each zoom level

Used for determining the height of the `.diva-inner` element when the viewer is in [vertical orientation](#verticallyoriented). At lower zoom levels, the tallest page is usually less tall than the document viewer itself, in which case the height of the `.diva-inner` element will just be set to the height of the document viewer. Otherwise, the height of the tallest page (plus the vertical padding above and below, if any) will be the height of the inner element.

### maxRatio

*   **Initial value:** 0
*   **Comment (in the code):** The max height/width ratio (for grid view)

This ratio is used only when [`settings.fixedHeightGrid`](#fixedheightgrid) is set to false; i.e., when all the pages are supposed to have the same width. In this case, the row height is calculated using this ratio (to accommodate the tallest page for a fixed page width).

### minHeight

*   **Initial value:** 0
*   **Comment (in the code):** Minimum height of the .diva-outer element, as defined in the CSS

If the `.diva-outer` element has a `min-height` attribute (as defined in the stylesheet, or programmatically using Javascript prior to the instantiation of the document viewer) then `settings.minHeight` will be set to that. The height of the document viewer cannot be made any smaller than this when the window is resized.

### minRatio

*   **Initial value:** 0
*   **Comment (in the code):** The minimum height/width ratio for a page

This ratio is used only when [`settings.fixedHeightGrid`](#fixedheightgrid) is set to true; i.e., when all the pages are supposed to have the same height in grid view. In this case, the row height is calculated using this ratio (to accommodate the widest page for a fixed page height).

### minWidth

*   **Initial value:** 0
*   **Comment (in the code):** Minimum width of the .diva-outer element, as defined in the CSS

If the `.diva-outer` element has a `min-width` attribute (as defined in the stylesheet, or programmatically using Javascript prior to the instantiation of the document viewer) then `settings.minWidth` will be set to that. The width of the document viewer cannot be made any smaller than this when the window is resized.

### mobileWebkit

*   **Initial value:** false
*   **Comment (in the code):** Checks if the user is on a touch device (iPad/iPod/iPhone/Android)

This setting is determined by checking if `window.orientation` is defined. If so, then the device is probably some sort of mobile or tablet device. The name `mobileWebkit` was chosen because all of the testing was done on iOS and Android, but this setting should cover those using other mobile/tablet devices as well.

### numPages

*   **Initial value:** 0
*   **Comment (in the code):** Number of pages in the array

Taken from the generated JSON [`objectData`](#objectdata). The total number of pages in the document.

### numRows

*   **Initial value:** 0
*   **Comment (in the code):** Number of rows

Calculated in loadGrid. Equal to `settings.numPages / settings.pagesPerRow`.

### oldPagesPerRow

*   **Initial value:** 0
*   **Comment (in the code):** Holds the previous number of pages per row after it is changed

### oldZoomLevel

*   **Initial value:** -1
*   **Comment (in the code):** Holds the previous zoom level after zooming in or out

### orientationChange

*   **Initial value:** false
*   **Comment (in the code):** For handling device orientation changes for touch devices

Used in `adjustMobileWebkitDims()` to resize the window upon orientation change.

### outerSelector

*   **Initial value:** ''
*   **Comment (in the code):** settings.selector + 'outer', for selecting the .diva-outer element

Used with jQuery: `$(settings.outerSelector)`.

### pages

*   **Initial value:** []
*   **Comment (in the code):** An array containing the data for all the pages

The format of this array is identical to the format of the `pgs` array returned in the `objectData` JSON response. The data for each page is stored in an object, and all the zoom-level-specific data is stored under the `d` key, with one object per zoom level. The `getPageData()` function is a shortcut for looking up an attribute in the `d` object of a given page at the current zoom level.

The format is given below (only the first page is shown, and only the data for the first two zoom levels):

```javascript
[
    {
        "d": [
            {
                "c": 1,
                "r": 2,
                "h": 300,
                "w": 200
            },
            {
                "c": 2,
                "r": 3,
                "h": 600,
                "w": 400
            }
        ],
        "m": 5,
        "f": "1.tif"
    }
]
```

### pageLeftOffsets

*   **Initial value:** []
*   **Comment (in the code):** Offset from the left side of the pane to the edge of the page

Used for positioning pages (and tiles) in `loadPage()`, and for checking if a tile is horizontally in the viewport (`isTileVisible()`). Used to determine scroll amount in jumping to a page or zooming and for creating page elements in [horizontal orientation](#verticallyoriented). Consists of an array of `n` elements, where `n` is the number of pages in the document; each element is the width to the left of the corresponding page.

### pageTopOffsets

*   **Initial value:** []
*   **Comment (in the code):** The height above each page at the current zoom level

Used when determining the amount to scroll when jumping to a page or changing the zoom level when in document view in [vertical orientation](#verticallyoriented). Also used to determine the top offset when creating a page div (as they are absolutely-positioned). Consists of an array of `n` elements, where `n` is the number of pages in the document; each element is the height above the corresponding page.

### pageTimeouts

*   **Initial value:** []
*   **Comment (in the code):** Stack to hold the loadPage timeouts

This is useful because there may be more than one page load timeout (set using `setTimeout`) at any given time, and all these timeout IDs need to be stored so that they can be cleared if it becomes necessary to stop loading a page (for instance, if the zoom level changes).

### pageTools

*   **Initial value:** ''
*   **Comment (in the code):** The string for page tools

More specifically, this holds the HTML (as a string) of the `.diva-page-tools` div. If no plugins with a `handleClick()` method are enabled, then this will be an empty string. Otherwise, it will contain the HTML necessary to create an icon for that plugin.

For example, if exactly one plugin (called `info`) were enabled, then `settings.pageTools` would look like this:

```html
<div class="diva-page-tools"><div class="diva-info-icon" title="Title"></div></div>
```

The above would be appended to each page div, immediately before the first tile div.

### panelHeight

*   **Initial value:** 0
*   **Comment (in the code):** Height of the document viewer pane

What exactly constitutes the "document viewer pane" is illustrated in the diagram below:

![Screenshot](img/document-viewer-pane.png)

In fullscreen mode, this is the entire screen, minus the vertical scrollbar on the right.

The height and width of this pane are stored as a means of determining whether or not certain pages should be loaded. Pages outside the area delimited by `panelHeight` and `panelWidth` are not loaded until they are scrolled into view.

### panelWidth

*   **Initial value:** 0
*   **Comment (in the code):** Width of the document viewer pane

See [`settings.panelHeight`](#panelheight).

### plugins

*   **Initial value:** []
*   **Comment (in the code):** Filled with the enabled plugins from window.divaPlugins

This array of objects holds all initialized plugins. Diva uses it to run plugins' `init` methods on the initial load, and to bind click event handlers to plugin buttons from a given plugin's `handleClick` function.

### previousLeftScroll

*   **Initial value:** 0
*   **Comment (in the code):** Used to determine horizontal scroll direction

Within `scrollFunction`, stores the horizontal scroll and is compared against the current scroll to determine whether the user is scrolling left or right, in order to eventually determine which pages/tiles should be loaded.

### previousTopScroll

*   **Initial value:** 0
*   **Comment (in the code):** Used to determine vertical scroll direction

Within `scrollFunction`, stores the vertical scroll and is compared against the current scroll to determine whether the user is scrolling up or down, in order to eventually determine which pages/tiles should be loaded.

### realMaxZoom

*   **Initial value:** -1
*   **Comment (in the code):** To hold the true max zoom level of the document (needed for calculations)

This is assigned the value of `max_zoom` as contained in the [`objectData`](#objectdata) JSON file. This is necessary in cases where [`settings.maxZoomLevel`](#maxzoomlevel) is set to something less than the true maximum zoom level of the document. In that case, the user should be limited to the maximum zoom level specified by the site administrator, but the true maximum zoom level of the document is still needed for calculating the zoom level to pass to IIPImage for each individual image.

### resizeTimer

*   **Initial value:** -1
*   **Comment (in the code):** Holds the ID of the timeout used when resizing the window (for clearing)

Used for holding the timeout set before loading when the user resizes the window (resize timeout is set in `handleEvents()`).

### rowHeight

*   **Initial value:** 0
*   **Comment (in the code):** Holds the max height of each row in grid view. Calculated in loadGrid()

Used to determine the height of pages in grid view.

### scaleWait

*   **Initial value:** false
*   **Comment (in the code):** For preventing double-zoom on touch devices (iPad, etc)

Ensures that loading due to a scale event completes before another scale event is called.

### scrollbarWidth

*   **Initial value:** 0
*   **Comment (in the code):** Set to the actual scrollbar width in init()

Stores the scrollbar width to be used in viewer pane size calculations.

### selector

*   **Initial value:** ''
*   **Comment (in the code):** Uses the generated ID prefix to easily select elements

For example, to select an element with ID `1-diva-foo`, and given that there is only one document viewer on the page, one would do `$(settings.selector + 'foo')`.

See [`settings.ID`](#id).

### singleClick

*   **Initial value:** false
*   **Comment (in the code):** Used for catching ctrl + double-click events in Firefox in Mac OS

This is a workaround to get control + double-click events to work in Firefox on Macs. More information about the issue can be found in the issue tracker: [Ctrl + zooming doesn't work in Firefox on Mac](https://github.com/DDMAL/diva.js/issues/19).

### singleTap

*   **Initial value:** false
*   **Comment (in the code):** Used for caching double-tap events in mobile browsers

Used in `handleEvents()` in a timeout to determine whether a tap is the second in a quick succession of taps (for double-tap zooming).

### initialKeyScroll:

*   **Initial value:** false
*   **Comment (in the code):** Holds the initial state of enableKeyScroll

Used in `enableScrollable()` and `disableScrollable()` to ensure the `enableKeyScroll` setting is persistent.

### initialSpaceScroll

*   **Initial value:** false
*   **Comment (in the code):** Holds the initial state of enableSpaceScroll

Used in `enableScrollable()` and `disableScrollable()` to ensure the `enableSpaceScroll` setting is persistent.

### isScrollable

*   **Initial value:** true
*   **Comment (in the code):** Used in enable/disableScrollable public methods

### throbberTimeoutID

*   **Initial value:** -1
*   **Comment (in the code):** Holds the ID of the throbber loading timeout

Used to clear the timeout (with `clearTimeout()`) if the request completes before the timeout ends. See also [`settings.throbberTimeout`](#throbbertimeout).

### toolbar

*   **Initial value:** null
*   **Comment (in the code):** Holds an object with some toolbar-related functions

Holds functions for updating the toolbar display (see `createToolbar()`).

### totalHeights

*   **Initial value:** []
*   **Comment (in the code):** The total height of all pages (stacked together) for each zoom level

This is set to the value returned as `t_hei` in the [`objectData`](#objectdata) JSON response, so it does not include vertical padding.

### totalHeight

*   **Initial value:** 0
*   **Comment (in the code):** The total height for the current zoom level (including padding)

The value from the appropriate zoom level from [`totalHeights`](#totalheights).

### totalWidths

*   **Initial value:** []
*   **Comment (in the code):** The total width of all pages (stacked together) for each zoom level

This is set to the value returned as `t_hei` in the JSON response from the divaserve script, so it does not include vertical padding.

### totalWidth

*   **Initial value:** 0
*   **Comment (in the code):** The total width for the current zoom level (including padding)

The value from the appropriate zoom level from [`totalWidths`](#totalwidths).

### verticallyOriented

*   **Initial value:** 0
*   **Comment (in the code):** Determines vertical vs. horizontal orientation

When set to true, the viewer will be initialized with pages layed out vertically, i.e. the user scrolls down to view the next page. When false, pages are layed out horizontally from left to right, such that the user scrolls to the right to view the next page.

### verticalOffset

*   **Initial value:** 0
*   **Comment (in the code):** See horizontalOffset

See [`settings.horizontalOffset`](#horizontaloffset).

### verticalPadding

*   **Initial value:** 0
*   **Comment (in the code):** Either the fixed padding or adaptive padding

See [`settings.fixedPadding`](#fixedpadding) and [`settings.adaptivePadding`](#adaptivepadding) for details on how this is calculated.

### viewerXOffset

*   **Initial value:** 0
*   **Comment (in the code):** Distance between left edge of window and viewer left edge (used for double-click zooming)

Used for determining the selected page when double-clicking in grid view. See `handleGridDoubleClick()`.

### viewerYOffset

*   **Initial value:** 0
*   **Comment (in the code):** Like viewerXOffset but for the top edges

See [`settings.viewerXOffset`](#viewerxoffset).
