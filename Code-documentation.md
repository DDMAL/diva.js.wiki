A more thorough documentation of the individual functions and sections of the code.

* [Javascript](#javascript)
    * [Settings](#js-settings)
    * [Private functions](#js-private-functions)
    * [Public functions](#js-public-functions)
    * [Utility functions](#js-utility-functions)
    * [Hash parameters](#js-hash-parameters)
    * [Code execution process](#js-code-execution)
* [Stylesheets](#stylesheets)
    * [Organisation](#css-organisation)
    * [Variables](#css-variables)
    * [Mixins](#css-mixins)
* [Divaserve](#divaserve)
    * [PHP](#divaserve-php)
    * [Python](#divaserve-python)

<a name="javascript"></a>
Javascript
==========

<a name="js-settings"></a>
Settings
--------

These are settings that can be specified by the user when creating the Diva.js instance. They are found in the `defaults` array. All of them have values that they default to if they are not specified by the user; however, some settings need to be configured in order for the document viewer to function properly. Must be set upon instantiation, in the following format:

```javascript
$('#documentpanel').diva({
    // ...
    settingName: 'Blah blah',
    anotherSettingName: 'Blah blah blah',
    // ...
});
```

These settings are all referenced in the form `settings.variableName`; for instance, to access or change the `fixedPadding` while in `diva.js`, use `settings.fixedPadding`.

The list of available settings is below - click on any setting to find out more about it.

<a name="js-settings-list"></a>

* [adaptivePadding](#adaptive-padding)
* [contained](#contained)
* [divaserveURL](#divaserve-url)
* [enableAutoHeight](#enable-auto-height)
* [enableAutoTitle](#enable-auto-title)
* [enableAutoWidth](#enable-auto-width)
* [enableFilename](#enable-filename)
* [enableGotoPage](#enable-goto-page)
* [enableGrid](#enable-grid)
* [enableGridSlider](#enable-grid-slider)
* [enableKeyScroll](#enable-key-scroll)
* [enableLink](#enable-link)
* [enableSpaceScroll](#enable-space-scroll)
* [enableZoomSlider](#enable-zoom-slider)
* [fixedPadding](#fixed-padding)
* [fixedHeightGrid](#fixed-height-grid)
* [goDirectlyTo](#go-directly-to)
* [iipServerURL](#iip-server-url)
* [inFullscreen](#in-fullscreen)
* [inGrid](#in-grid)
* [imageDir](#image-dir)
* [maxPagesPerRow](#max-pages-per-row)
* [maxZoomLevel](#max-zoom-level)
* [minPagesPerRow](#min-pages-per-row)
* [minZoomLevel](#min-zoom-level)
* [onModeToggle](#on-mode-toggle)
* [onViewToggle](#on-view-toggle)
* [onJump](#on-jump)
* [onReady](#on-ready)
* [onScroll](#on-scroll)
* [onScrollDown](#on-scroll-down)
* [onScrollUp](#on-scroll-up)
* [onZoom](#on-zoom)
* [onZoomIn](#on-zoom-in)
* [onZoomOut](#on-zoom-out)
* [pagesPerRow](#pages-per-row)
* [tileFadeSpeed](#tile-fade-speed)
* [tileHeight](#tile-height)
* [tileWidth](#tile-width)
* [viewportMargin](#viewport-margin)
* [zoomLevel](#zoom-level)

<a name="adaptive-padding"></a>
### adaptivePadding

* **Type**: float
* **Mandatory**: No (defaults to 0.05)

A decimal, between 0 and 1, that determines the padding between pages (vertically) and around the edges of pages (horizontally) based on the average height and width of the pages in the document. For instance, if set to 0.05, horizontal padding will be 5% of the average width and vertical padding will be 5% of the average height. Note that if there are any plugins enabled, the vertical padding will be at least 40 pixels to make room for the icons above each page. 

To disable adaptive padding and instead used a fixed padding per page, set this to 0; the fixed padding per page can then be set in [`settings.fixedPadding`](#fixedPadding). [Back to settings list](#js-settings-list)

<a name="contained"></a>
### contained

* **Type**: boolean
* **Mandatory**: No (defaults to false)

This setting controls the position of the fullscreen icon. If set to true, as in `demo/integrated-demo.html`, then the `relative-position` class will be added to the container element, and the slider section of the toolbar will be moved over slightly to make room for the fullscreen icon. Otherwise, the fullscreen icon will simply appear at the top left corner of the page. [Back to settings list](#js-settings-list)

<a name="divaserve-url"></a>
### divaserveURL

*   **Type**: string
*   **Mandatory**: Yes

The address to the script serving up the JSON data. Note that this URL must be on the same domain (including subdomain and port) as the frontend. If the divaserve script is located on a different server, it's possible to use a proxy - for instance, in the demos, `divaserveURL` is set to use the `demo.php` file in the `demo/` directory, which acts as a proxy to the divaserve script on ddmal.music.mcgill.ca (for demonstration purposes only). Proxying can also be done by the web server itself; with nginx, for example, one could use `proxy_pass`.

Format:
```javascript
    backendServer: "http://www.yourdomain.com/divaserve.php",
```
[Back to settings list](#js-settings-list)

<a name="enable-auto-height"></a>
### enableAutoHeight

* **Type**: boolean
* **Mandatory**: No (defaults to false)

This setting controls automatic height detection. If set to false, the document viewer will not dynamically resize based on the height of the window (only outside of fullscreen mode; the document viewer will always dynamically resize in fullscreen mode). Enabling automatic height detection only recommended if the viewer is the only element on the page, or if there is nothing beneath it. Consequently, this is disabled by default. [Back to settings list](#js-settings-list)

<a name="enable-auto-title"></a>
### enableAutoTitle

* **Type**: boolean
* **Mandatory**: No (defaults to true)

If set to true, a div element with id `?-diva-title` (where ? is the number of the document viewer, 1-indexed) will be created as the first child of the wrapper element (the element that the document viewer is created upon), and that div will contain the title of the document. This probably only needs to be set to false if you don't want the title to appear at all, or want it to appear somewhere completely different in the document, or want to add something before or after the title; for the latter cases, you can get the title of the document using the [`getItemTitle()`](#getItemTitle) method. If you just want to change the appearance of the title you can easily do so through CSS, by targeting the 'diva-title' class. [Back to settings list](#js-settings-list)

<a name="enable-auto-width"></a>
### enableAutoWidth

* **Type**: boolean
* **Mandatory**: No (defaults to true)

If set to false, the document viewer will not dynamically resize based on the width of the window (only outside of fullscreen mode; the document viewer will always dynamically resize in fullscreen mode). To ensure that the viewer is always horizontally centred, set the horizontal margins to `auto` in the CSS (e.g. `margin: 0 auto`). [Back to settings list](#js-settings-list)

<a name="enable-filename"></a>
### enableFilename

* **Type**: boolean
* **Mandatory**: No (defaults to true)

If set to true, the `p` hash parameter will be disabled and the viewer will instead make use of the `i` [hash parameter](#js-hash-parameters), which uses the filename. For instance, to go to the second page, one would have to specify `i=bm_002.tif` instead of `p=2`. [Back to settings list](#js-settings-list)

<a name="enable-fullscreen"></a>
### enableFullscreen

* **Type**: boolean
* **Mandatory**: No (defaults to true)

Enable or disable the appearance of the fullscreen icon, which toggles fullscreen mode. If set to false, the icon will not appear, but it will still be possible to toggle fullscreen mode through the [public functions](#CHANGEME) and the `f` [hash parameter](#js-hash-parameters). [Back to settings list](#js-settings-list)

<a name="enable-goto-page"></a>
### enableGotoPage

* **Type**: boolean
* **Mandatory**: No (defaults to true)

Set to true if you want a "Go to page" input field, where the user can enter the page number they want to jump directly to. [Back to settings list](#js-settings-list)

<a name="enable-grid"></a>
### enableGrid

* **Type**: boolean
* **Mandatory**: No (defaults to true)

Set to true if you want to enable the icon for toggling grid view. If this is set to false, the icon will not appear but it will still be possible to toggle grid view using the [public functions](#CHANGEME) and the `g` [hash parameter](#js-hash-parameters). [Back to settings list](#js-settings-list)

<a name="enable-grid-slider"></a>
### enableGridSlider

* **Type**: boolean
* **Mandatory**: No (defaults to true)

Controls the "pages per row" slider in grid view. If this is disabled, then it's not possible to change the number of pages per row except through the `n` [hash parameter](#js-hash-parameters) or the [`setPagesPerRow()`](#this-set-pages-per-row) public function. [Back to settings list](#js-settings-list)

<a name="enable-key-scroll"></a>
### enableKeyScroll

* **Type**: boolean
* **Mandatory**: No (defaults to true)

If set to true, the user can scroll down through the document by pressing the page up and page down keys anywhere on the page. This overrides the default page up/down key behaviour of scrolling the page (as opposed to the document viewer), and can be disabled if desired. [Back to settings list](#js-settings-list)

<a name="enable-link"></a>
### enableLink

* **Type**: boolean
* **Mandatory**: No (defaults to true)

Controls the presence of the link icon, in the top right corner. If set to false, the icon will no longer appear but the  [hash parameters](#js-hash-parameters) will still work. [Back to settings list](#js-settings-list)

<a name="enable-space-scroll"></a>
### enableSpaceScroll

* **Type**: boolean
* **Mandatory**: No (defaults to false)

If set to true, the user can scroll down through the document by pressing the space key anywhere on the page. Set to false initially to prevent interference with possible search bars or input boxes. [Back to settings list](#js-settings-list)

<a name="enable-zoom-slider"></a>
### enableZoomSlider

* **Type**: boolean
* **Mandatory**: No (defaults to true)

Controls the zoom slider in document viewer. If there is no zoom slider, then the user can still zoom in and out, but can only do it through double-clicking (or pinch-zooming on a touch device). [Back to settings list](#js-settings-list)

<a name="fixed-padding"></a>
### fixedPadding

* **Type**: integer
* **Mandatory**: No (defaults to 0)

The number of pixels of padding between pages and on the left and right sides of pages. Only used if [`settings.adaptivePadding`](#adaptive-padding) is set to 0. If the width of the pages is sufficiently smaller than the width of the document viewer, then the width will vary; however, this setting will always dictate the minimum width when adaptive padding is set to 0. [Back to settings list](#js-settings-list)

<a name="fixed-height-grid"></a>
### fixedHeightGrid

* **Type**: boolean
* **Mandatory**: No (defaults to true)

If set to true, all images will have the same height in grid view. If set to false, they will all have the same width. If you know that all of your images have the exact same dimensions, then this setting doesn't matter and they will all have the same width and height. If one or more of the images is significantly wider than the rest, then you may wish to set this to false; otherwise, keep it at true. [Back to settings list](#js-settings-list)

<a name="go-directly-to"></a>
### goDirectlyTo

* **Type**: integer
* **Mandatory**: No (defaults to 0)

This determines the first page that is shown when loading the document viewer. Zero-indexed, so to load page 10, set this to 9. Overridden by the `p` or `i` [hash parameters](#js-hash-parameters) (see [`settings.enableFilename`](#enable-filename)). [Back to settings list](#js-settings-list)

<a name="iip-server-url"></a>
### iipServerURL

* **Type**: string
* **Mandatory: Yes

The address to the IIPImage server script, along with the absolute path to the directory the images are stored in. Format:

```javascript
    iipServerURL: "http://www.yourdomain.com/path-to-cgi-directory/iipsrv-script-name?FIF=/path/to/images/",
```
[Back to settings list](#js-settings-list)

<a name="in-fullscreen"></a>
### inFullscreen

* **Type**: boolean
* **Mandatory**: No (defaults to false)

Set to true to enter fullscreen mode initially (upon page load). Can be overridden if the `f` [hash parameter](#js-hash-parameters) is set to false. [Back to settings list](#js-settings-list)

<a name="in-grid"></a>
### inGrid

* **Type**: boolean
* **Mandatory**: No (defaults to false)

Set to true to enter grid view initially (upon page load). Can be overridden if the `g` [hash parameter](#js-hash-parameters) is set to false. [Back to settings list](#js-settings-list)

<a name="image-dir">
### imageDir

* **Type**: string
* **Mandatory**: Yes

The image directory, relative to the root defined in divaserve.php. No trailing or leading slashes necessary. Format:

```javascript
    imageDir: "beromunster",
```
[Back to settings list](#js-settings-list)

<a name="max-pages-per-row"></a>
### maxPagesPerRow

* **Type**: integer
* **Mandatory**: No (defaults to 8)

Controls the maximum number of pages per row to display in grid view. Should be equal to or greater than [`settings.minPagesPerRow`](#min-pages-per-row) (if not, will be set to `settings.minPagesPerRow`). This value is used by the grid slider and when validating the `n` [hash parameter](#js-hash-parameter). [Back to settings list](#js-settings-list)

<a name="max-zoom-level"></a>
### maxZoomLevel

* **Type**: integer
* **Mandatory**: No (defaults to the document-wide max zoom level returned by the divaserve script)

Controls the maximum zoom level in document view. Should be equal to or less than the actual lowest max zoom level of the document, as determined by the divaserve script (if not, will be set to it). This value is used by the zoom slider and when validating the `z` [hash parameter](#js-hash-parameters). [Back to settings list](#js-settings-list)

<a name="min-pages-per-row"></a>
### minPagesPerRow

* **Type**: integer
* **Mandatory**: No (defaults to 2)

Controls the minimum number of pages per row to display in grid view. Should be at least 2 (if not, will be set to 2). This value is used by the slider and when validating the `n` [hash parameter](#js-hash-parameters). [Back to settings list](#js-settings-list)

<a name="min-zoom-level"></a>
### minZoomLevel

* **Type**: integer
* **Mandatory**: No (defaults to 0)

Controls the minimum zoom level in document view. This must be greater than or equal to 0 and less than [`settings.maxZoomLevel`](#max-zoom-level) (or equal to it, if you wish to disable zooming entirely). [Back to settings list](#js-settings-list)

<a name="on-mode-toggle"></a>
### onModeToggle

* **Type**: function
* **Mandatory**: No (defaults to null)

Callback function, executed when the user enters or exits fullscreen mode. [Back to settings list](#js-settings-list)

<a name="on-view-toggle"></a>
### onViewToggle

* **Type**: function
* **Mandatory**: No (defaults to null)

Callback function, executed when the user enters or exits grid view. [Back to settings list](#js-settings-list)

<a name="on-jump"></a>
### onJump

* **Type**: function
* **Mandatory**: No (defaults to null)

A callback function that will be executed each time the user attempts to go straight to a page using the "Go to page" box. Can be wrapped in an anonymous function that takes the desired page number as the parameter (optional). Will only be used if [`settings.enableGotoPage`](#enable-goto-page) is set to true. Format:

```javascript
    onJump: function(desiredPageNumber) {
        doSomething(desiredPageNumber);
        doSomethingElse();
    },
```
[Back to settings list](#js-settings-list)

<a name="on-ready"></a>
### onReady

* **Type**: function
* **Mandatory**: No (defaults to null)

Callback function, executed when (and only when) the initial load is complete. Takes the `settings` object as an optional parameter (passed by reference, so any changes made to this object will affect the document viewer's settings). [Back to settings list](#js-settings-list)

<a name="on-scroll"></a>
### onScroll

* **Type**: function
* **Mandatory**: No (defaults to null)

A callback function, taking the index of the new current page as a parameter, that will be executed whenever a scroll event is fired within the document viewer. Scroll events occur when the user scrolls through the documents by any method, including the page up/down keys (if [`settings.enableKeyScroll`](#enable-key-scroll) is enabled), the scrollbar, and the mousewheel; a scroll event is also fired after each zoom and when the user attempts to jump to a specific page. Note that this function will be executed for every scroll event, regardless of whether the user is scrolling up or down; if it is necessary to distinguish between the two, you can assign callback functions to [`settings.onScrollUp`](#on-scroll-up) and [`settings.onScrollDown`](#on-scroll-down) instead.

Wrap the function call(s) and/or steps in an anonymous function, in the following format:

```javascript
    onScroll: function(newPageIndex) {
        doSomething(newPageIndex);
        doSomethingElse();
    },
```
[Back to settings list](#js-settings-list)

<a name="on-scroll-down"></a>
### onScrollDown

* **Type**: function
* **Mandatory**: No (defaults to null)

A callback function that is only executed when a user scrolls down. Format:

```javascript
    onScrollDown: function(newPageIndex) {
        doSomething();
        doSomethingElse();
    },
```
[Back to settings list](#js-settings-list)

<a name="on-scroll-up"></a>
### onScrollUp

* **Type**: function
* **Mandatory**: No (defaults to null)

A callback function that is only executed when a user scrolls up. Format:

```javascript
    onScrollUp: function(newPageIndex) {
        doSomething();
        doSomethingElse();
    },
```
[Back to settings list](#js-settings-list)

<a name="on-zoom"></a>
### onZoom

* **Type**: function
* **Mandatory**: no (defaults to null)

A callback function that is executed whenever a zoom event is fired on the document viewer. Such an event will be fired whenever the user moves the zoom slider, double-clicks to zoom in or out, or pinch-zooms on a touch device. The callback function should be wrapped in an anonymous function that takes the new zoom level as a parameter (if desired). If you need to distinguish between zooming in and zooming out, you can make use of [`settings.onZoomIn`](#on-zoom-in) and [`settings.onZoomOut`](#on-zoom-out) instead.

Format:

```javascript
    onZoom: function(newZoomLevel) {
        doSomething(newZoomLevel);
        doSomethingElse();
    },
```
[Back to settings list](#js-settings-list)

<a name="on-zoom-in"></a>
### onZoomIn

* **Type**: function
* **Mandatory**: no (defaults to null)

A callback function that is only executed when the user zooms in. Should be wrapped in an anonymous function that takes the new zoom level as a parameter (optional). Format:

```javascript
    onZoomIn: function(newZoomLevel) {
        doSomething(newZoomLevel);
        doSomethingElse();
    },
```
[Back to settings list](#js-settings-list)

<a name="on-zoom-out"></a>
### onZoomOut

* **Type**: function
* **Mandatory**: no (defaults to null)

A callback function that is only executed when the user zooms out. Should be wrapped in an anonymous function that takes the new zoom level as a parameter (optional). Format:

```javascript
    onZoomOut: function(newZoomLevel) {
        doSomething(newZoomLevel);
        doSomethingElse();
    },
```
[Back to settings list](#js-settings-list)

<a name="pages-per-row"></a>
### pagesPerRow

* **Type**: integer
* **Mandatory**: no (defaults to 5)

The default number of pages to display per row in grid view. The width of each page is calculated based on this figure as well as the width of the document viewer's outer panel. [Back to settings list](#js-settings-list)

<a name="tile-fade-speed"></a>
### tileFadeSpeed

* **Type**: integer or string
* **Mandatory**: No (defaults to 0)

Used in conjunction with the jQuery [`fadeIn()`](http://api.jquery.com/fadein/) method. Sets the duration of the animation, in milliseconds. The strings 'fast' and 'slow' can also be used to indicate durations of 200 and 600 milliseconds, respectively. This is set to 0 initially to disable this feature, which results in slightly faster loading times. [Back to settings list](#js-settings-list)

<a name="tile-height"></a>
### tileHeight

* **Type**: integer
* **Mandatory**: No (defaults to 256)

The height of the tiles, in pixels. Usually tiles are 256x256, but if you have nonstandard tile sizes then you can change this. [Back to settings list](#js-settings-list)

<a name="tile-width"></a>
### tileWidth

* **Type**: integer
* **Mandatory**: No (defaults to 256)

The width of the tiles, in pixels. Same as above. [Back to settings list](#js-settings-list)

<a name="viewport-margin"></a>
### viewportMargin

* **Type**: integer
* **Mandatory**: No (defaults to 200)

The distance beyond the edge of the viewport to be counted as "within for the viewport". Increasing this value results in slightly smoother scrolling, but can increase the amount of data transferred (and thus result in image loading delays when scrolling through the document). The default value of 200 was chosen because it provided a good balance between smooth scrolling and preventing unnecessary data transfer. [Back to settings list](#js-settings-list)

<a name="zoom-level"></a>
### zoomLevel

* **Type**: integer
* **Mandatory**: No (defaults to 2)

The initial zoom level. If the zoom slider has been enabled, then this is the value the zoom slider will show. If this value does not lie between [`settings.minZoomLevel`](#min-zoom-level) and [`settings.maxZoomLevel`](#max-zoom-level), then `settings.minZoomLevel` will be used for the initial zoom level. [Back to settings list](#js-settings-list)

<a name="js-private-functions"></a>
Private functions
-----------------

<a name="js-private-list"></a>
* [executeCallback](#execute-callback)
* [getPageData](#get-page-data)
* [getPageIndex](#get-page-index)
* [horizontallyInViewport](#horizontally-in-viewport)
* [verticallyInViewport](#vertically-in-viewport)
* [isTileVisible](#is-tile-visible)
* [isTileLoaded](#is-tile-loaded)
* [isPageValid](#is-page-valid)
* [isPageVisible](#is-page-visible)
* [isPageLoaded](#is-page-loaded)
* [loadPage](#load-page)
* [deletePage](#delete-page)
* [pageAboveViewport](#page-above-viewport)
* [pageBelowViewport](#page-below-viewport)
* [attemptPageShow](#attempt-page-show)
* [attemptPageHide](#attempt-page-hide)
* [adjustPages](#adjust-pages)
* [isRowValid](#is-row-valid)
* [isRowVisible](#is-row-visible)
* [isRowLoaded](#is-row-loaded)
* [loadRow](#load-row)
* [deleteRow](#delete-row)
* [rowAboveViewport](#row-above-viewport)
* [rowBelowViewport](#row-below-viewport)
* [attemptRowShow](#attempt-row-show)
* [attemptRowHide](#attempt-row-hide)
* [adjustRows](#adjust-rows)
* [addPageToQueue](#add-page-to-queue)
* [setCurrentPage](#set-current-page)
* [setCurrentRow](#set-current-row)
* [gotoPage](#goto-page)
* [gotoRow](#goto-row)
* [documentScroll](#document-scroll)
* [gridScroll](#grid-scroll)
* [getValidZoomLevel](#get-valid-zoom-level)
* [getValidPagesPerRow](#get-valid-pages-per-row)
* [clearViewer](#clear-viewer)
* [loadViewer](#load-viewer)
* [loadDocument](#load-document)
* [loadGrid](#load-grid)
* [handleDocumentScroll](#handleDocumentScroll)
* [handleGridScroll](#handle-grid-scroll)
* [handleModeChange](#handle-mode-change)
* [handleViewChange](#handle-view-change)
* [toggleFullscreenIcon](#toggle-fullscreen-icon)
* [toggleGridIcon](#toggle-grid-icon)
* [handleDocumentDoubleClick](#handle-document-double-click)
* [handleGridDoubleClick](#handle-grid-double-click)
* [handlePinchZoom](#handle-pinch-zoom)
* [handleZoom](#handle-zoom)
* [handleGrid](#handle-grid)
* [getYOffset](#get-y-offset)
* [getXOffset](#get-x-offset)
* [getState](#get-state)
* [getURLHash](#get-url-hash)
* [getCurrentURL](#get-current-url)
* [adjustMobileWebkitDims](#adjust-mobile-webkit-dims)
* [adjustBrowserDims](#adjust-browser-dims)
* [adjustFullscreenDims](#adjust-fullscreen-dims)
* [resizeViewer](#resize-viewer)
* [handleEvents](#handle-events)
* [createToolbar](#create-toolbar)
* [initPlugins](#init-plugins)
* [setupViewer](#setup-viewer)
* [init](#init)

<a name="execute-callback"></a>
### executeCallback

* **Parameters**: 1 or more
  * **callback**: a callback function
  * other arguments: arguments to pass to the callback function (0 or more)
* **Return type**: boolean
* **Called by**: [`adjustPages()`](#adjust-pages), [`adjustRows()`](#adjust-rows), [`loadDocument()`](#load-document), [`handleModeChange()`](#handle-mode-change), [`handleViewChange()`](#handle-view-change), [`initPlugins()`](#init-plugins), [`setupViewer()`](#setup-viewer), [`this.destroy()`](#this-destroy)

Executes the callback with the document viewer instance as context (so referring to `this` within the callback function will give the diva instance). Any arguments following the callback function will be passed directly to the callback function.

<a name="get-page-data"></a>
### getPageData

* **Parameters**: 2
  * **pageIndex**: the index of the page to get data about
  * **attribute**: the name of the attribute, as returned by the divaserve script. Limited to the attributes that depend on the current zoom level ([`settings.zoomLevel`](#zoom-level)) - can be `c` (number of columns), `r` (number of rows), `h` (height), `w` (width)
* **Return type**: integer or float (depending on the requested attribute, and on the divaserve script)
* **Called by**: [`isPageVisible()`](#is-page-visible), [`loadPage()`](#load-page), [`pageAboveViewport()`](#page-above-viewport), [`loadoadRow()`](#load-row), [`setCurrentPage()`](#set-current-page), [`loadDocument()`](#load-document), [`handleModeChange()`](#handle-mode-change)

A shortcut for accessing `settings.pages[pageIndex]['d'][settings.zoomLevel][attribute]`.

<a name="get-page-index"></a>
### getPageIndex

* **Parameters**: 1
  * **filename**: the filename corresponding to the page whose index we need (e.g. `bm_001.tif`)
* **Return type**: integer
* **Called by**: [`setupViewer()`](#setup-viewer), [`this.gotoPageByName()`](#this-goto-page-by-name), [`this.setState`](#this-set-state)

Returns the index of the page whose filename is equal to the filename parameter. If no page is found, returns -1.

<a name="horizontally-in-viewport"></a>
### horizontallyInViewport

* **Parameters**: 2
  * **left**: the distance between the left edge of the inner panel and the left edge of the tile in question
  * **right**: the distance between the left edge of the inner panel and the right edge of the tile in question
* **Return type**: boolean
* **Called by**: [`isTileVisible()`](#is-tile-visible)

Checks if the tile whose left and right edge coordinates are given is horizontally within the viewport or not.

<a name="vertically-in-viewport"></a>
### verticallyInViewport

* **Parameters**: 2
  * **top**: the distance between the top of the inner panel and the top edge of the item in question
  * **bottom**: the distance between the top of the inner panel and the bottom edge of the item in question
* **Return type**: boolean
* **Called by**: [`isTileVisible()`](#is-tile-visible), [`isPageVisible()`](#is-page-visible), [`isRowVisible()`](#is-row-visible), [`this.inViewport()`](#in-viewport)

Checks if the item (tile, page, row, etc) whose top and bottom coordinates are given is vertically within the viewport or not.

<a name="is-tile-visible"></a>
### isTileVisible

* **Parameters**: 3
  * **pageIndex**: index of the page this tile is part of
  * **tileRow**: index of this tile's row (starts from 0)
  * **tileCol**: index of this tile's col (starts from 0)
* **Return type**: boolean
* **Called by**: [`loadPage()`](#load-page)

Checks if the specified tile is both horizontally and vertically in the viewport.

<a name="is-tile-loaded"></a>
### isTileLoaded

* **Parameters**: 2
  * **pageIndex**: index of the page this tile is part of
  * **tileIndex**: index of this tile (starts from 0)
* **Return type**: boolean
* **Called by**: [`loadPage()`](#load-page)

<a name="is-page-valid"></a>
### isPageValid

* **Parameters**: 1
  * **pageIndex**: the page index whose validity we want to check
* **Return type**: boolean
* **Called by**: [`attemptPageShow()`](#attempt-page-show), [`attemptPageHide()`](#attempt-page-hide), [`loadRow()`](#load-row), [`createToolbar()`](#create-toolbar), [`setupViewer()`](#setup-viewer), [`this.gotoPage()`](#this-goto-page), [`this.gotoPageByName()`](#this-goto-page-by-name), [`this.setState()`](#this-set-state)

Returns true if the page index is valid (between 0, inclusive, and the number of pages, exclusive).

<a name="is-page-visible"></a>
### isPageVisible

* **Parameters**: 1
  * **pageIndex**: the index of the page whose visibility we want to check
* **Return type**: boolean
* **Called by**: [`loadPage()`](#load-page), [`attemptPageShow()`](#attempt-page-show), [`adjustPages()`](#adjust-pages), [`loadDocument()`](#load-document)

Returns true if the page is in or near the viewport (and thus should be loaded).

<a name="is-page-loaded"></a>
### isPageLoaded

* **Parameters**: 1
  * **pageIndex**: the index of the page whose presence we want to check
* **Return type**: boolean
* **Called by**: [`loadPage()`](#load-page)

Checks if a page is present in the DOM (i.e. if there is a div with the id `?-diva-page-#` where ? is the number of the document viewer and # is `pageIndex`). Used to prevent a page from being inserted multiple times.

<a name="load-page"></a>
### loadPage

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to load
* **Return type**: none (`undefined`)
* **Called by**: [`attemptPageShow()`](#attempt-page-show), [`adjustPages()`](#adjust-pages), [`loadDocument()`](#load-document)

If a page is not present in the DOM (as determined by [`isPageLoaded()`](#is-page-loaded)), then this function will create a div for the page and load all of its tiles that are in the viewport (or near it - see [`settings.viewportMargin`](#viewport-margin)). The div for the page is appended first, and the tiles are appended after a timeout (specified in [`settings.pageLoadTimeout`](#page-load-timeout) to prevent excessive unnecessary tile loading when scrolling quickly through the document.

If a page has already been inserted into the DOM (as determined by [`isPageLoaded()`](#is-page-loaded)) but not all of its tiles have been loaded, then this function will attempt to load the remaining tiles (depending on whether or not they are in or near the viewport).

<a name="delete-page"></a>
### deletePage

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to delete
* **Return type**: none (`undefined`)
* **Called by**: [`attemptPageHide()`](#attempt-page-hide)

Deletes the div for a page from the DOM. The child elements of the container are removed (using jQuery's [`empty()`](http://api.jquery.com/empty/)) before the container itself is removed (using jQuery's [`remove()`](http://api.jquery.com/remove/)) for performance reasons.

<a name="page-above-viewport"></a>

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to check
* **Return type**: boolean
* **Called by**: [`attemptPageShow()`](#attempt-page-show), [`attemptPageHide()`](#attempt-page-hide)

Checks if the bottom of a page is above the viewport. This is used when we're scrolling through a document and we want to determine if we should keep looping through the pages or if we've reached the last page that we need to show (or hide).

<a name="js-public-functions"></a>
Public functions
----------------

* [getItemTitle](#this-get-item-title)
* [gotoPage](#this-goto-page)
* [getCurrentPage](#this-get-current-page)
* [getZoomLevel](#this-get-zoom-level)
* [setZoomLevel](#this-set-zoom-level)
* [zoomIn](#this-zoom-in)
* [zoomOut](#this-zoom-out)
* [inViewport](#this-in-viewport)
* [toggleMode](#this-toggle-mode)
* [enterFullscreen](#this-enter-fullscreen)
* [leaveFullscreen](#this-leave-fullscreen)
* [toggleView](#this-toggle-view)
* [enterGrid](#this-enter-grid)
* [leaveGrid](#this-leave-grid)
* [gotoPageByName](#this-goto-page-by-name)
* [getCurrentURL](#this-get-current-url)
* [getURLHash](#this-get-url-hash)
* [getState](#this-get-state)
* [setState](#this-set-state)
* [resize](#this-resize)
* [destroy](#this-destroy)

<a name="js-utility-functions"></a>
Utility functions
-----------------

<a name="js-hash-parameters"></a>
Hash parameters
---------------

* `f` - set to true to load fullscreen mode initially, false to load regular mode (if specified, will override `settings.inFullscreen`)
* `g` - set to true to load grid view initially, false to load regular view (if specified, will override `settings.inGrid`)
* `z` - determines the initial zoom level in document view (if specified, will override `settings.zoomLevel`)
* `n` - determines the initial number of pages per row in grid view (if specified, will override `settings.pagesPerRow`)
* `i` - the filename of the page to load initially; only used if `settings.enableFilename` is set to true
* `p` - the page number (1-indexed) of the page to load initially; only used if `settings.enableFilename` is set to false
* `y` - the vertical offset, in pixels, from the top of the current page to the top of the viewport; can be negative (not used in grid view)
* `x` - the horizontal offset, in pixels, from the centre of the current page to the left edge of the viewport; can be negative (not used in grid view)
* `h` - the height of the document viewer, in pixels; must be larger than the `min-height` CSS property of the `.diva-outer` element
* `w` - the width of the document viewer, in pixels; much be larger than the `min-width` CSS property of the `.diva-outer` element

<a name="js-code-execution"></a>
Code execution process
----------------------

(ALSO MENTION THAT IS MINIFIED, SO IF YOU WANT TO EDIT, EDIT DIVA.JS AND RE-MINIFY LATER - LINK TO DEV NOTES)

<a name="stylesheets"></a>
Stylesheets
===========

The stylesheets are all written with [LESS](http://lesscss.org/), a dynamic stylesheet language that compiles to CSS. Although LESS can be compiled either client-side or server-side, we choose to use server-side compilation to reduce loading times.

<a name="css-organisation"></a>
Organisation
------------

(INCLUDES A DESCRIPTION OF WHAT THE MAJOR CLASSES/IDS ARE)

<a name="css-variables"></a>
Variables
---------

LESS adds variables to CSS, which can be referenced using `@variableName`. String interpolation is done like this: `url("@{variableName}")`

### Hard-coded colours

These define the colour scheme. Change something here if you want to change the colour of all components with a particular colour.

* `@white`
* `@mediumGrey`
* `@grey`
* `@lightGrey`
* `@lighterGrey`
* `@lightBlue`

### Location to the images

Change `@iconPath` to point to the directory where the default diva.js icons are stored. This is `../img/` by default (this assumes that the minified CSS files are located under a `css/` directory, which is in the same root as the `img/` directory containing the icons).

### Colour-scheme customisation

* `@viewerBg` - the background colour of the document viewer (the region surrounding the page images)
* `@viewerFrame` - the outline of the document viewer (by default, light blue)
* `@toolsBg` - the background colour of the tools dialog that appears in the upper right-hand corner of fullscreen mode
* `@toolsFrame` - the outline of the above tools dialog
* `@buttonBg` - the background colour of the grid and link buttons
* `@buttonFrame` - the outline of the above buttons
* `@buttonHover` - the background colour of the above buttons when the mouse hovers over them
* `@linkBg` - the background colour of the dialog that appears after clicking the link icon (in fullscreen or regular mode)
* `@linkFrame` - the outline of the above dialog
* `@sliderBg` - the background of the grid and zoom sliders (the part that is not the handle)
* `@sliderFrame` - the outline of the above sliders (the part that is not the handle)
* `@handleBg` - the background of the handle of the grid and zoom sliders
* `@handleFrame` - the outline of the above handle
* `@handleHoverBg` - the background of the above handle when the mouse hovers over it
* `@handleHoverFrame` - the outline of the above handle when the mouse hovers over it
* `@handleActiveBg` - the background of the above handle when it is being clicked on
* `@handleActiveFrame` - the outline of the above handle when it is being clicked on

<a name="css-mixins"></a>
Mixins
------

* `.border-radius(@radius)` - vendor-prefixed border radius (i.e. rounded corners), takes in the radius (must specify the units, no default) as a parameter
* `.box-shadow(@shadow)` - vendor-prefixed box shadow; specify the shadow as a parameter (no default)
* `.size(@height, @width)` - shortcut for setting the height and width of block element (no defaults)
* `.square(@size)` - shortcut for setting the size of a square element (no default)
* `.hidden` - shortcut for hiding an element from view (also used as a class)
* `.frame(@colour)` - shortcut for a 1px solid border, takes in the colour (no default) as a parameter
* `.plugin-icon(@plugin)` - shortcut to set the background image for a plugin icon; takes in the plugin name (no default) as a parameter
* `.grab` - for setting the cursor to the open hand; used by the `.diva-grab` class as well as in the canvas plugin
* `.grabbing` - for setting the cursor to the closed hand; used by the `.diva-grabbing` class as well as in the canvas plugin
* `.pretty-shadow` - shortcut for a particular translucent shadow (used by the dialogs in fullscreen mode)
* `.full-width` - shortcut for setting the width and max-width properties to 100% (used in fullscreen mode)
* `.full-height` - shortcut for setting the height and max-height properties to 100% (used in fullscreen mode)

<a name="divaserve"></a>
Divaserve
=========

<a name="divaserve-php"></a>
PHP
---

<a name="divaserve-python"></a>
Python
------