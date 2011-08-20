A more thorough documentation of the individual functions and sections of the code.

*    [Overrideable settings](#overrideable-settings)
    *    [`adaptivePadding`](#adaptivePadding)
    *    [`backendServer`](#backendServer)
    *    [`enableAutoTitle`](#enableAutoTitle)
    *    [`enableFullscreen`](#enableFullscreen)
    *    [`enableGotoPage`](#enableGotoPage)
    *    [`enableGrid`](#enableGrid)
    *    [`enableKeyScroll`](#enableKeyScroll)
    *    [`enableSpaceScroll`](#enableSpaceScroll)
    *    [`enableZoomSlider`](#enableZoomSlider)
    *    [`fixedPadding`](#fixedPadding)
    *    [`iipServerBaseUrl`](#iipServerBaseUrl)
    *    [`maxZoomLevel`](#maxZoomLevel)
    *    [`minZoomLevel`](#minZoomLevel)
    *    [`onFullscreen`](#onFullscreen)
    *    [`onFullscreenEnter`](#onFullscreenEnter)
    *    [`onFullscreenExit`](#onFullscreenExit)
    *    [`onJump`](#onJump)
    *    [`onReady`](#onReady)
    *    [`onScroll`](#onScroll)
    *    [`onScrollDown`](#onScrollDown)
    *    [`onScrollUp`](#onScrollUp)
    *    [`onZoom`](#onZoom)
    *    [`onZoomIn`](#onZoomIn)
    *    [`onZoomOut`](#onZoomOut)
    *    [`pagesPerGridRow`](#pagesPerGridRow)
    *    [`tileFadeSpeed`](#tileFadeSpeed)
    *    [`tileHeight`](#tileHeight)
    *    [`tileWidth`](#tileWidth)
    *    [`viewportMargin`](#viewportMargin)
    *    [`zoomLevel`](#zoomLevel)
*    [Non-overrideable settings](#non-overrideable-settings)
    *    [`centerX`](#centerX)
    *    [`centerY`](#centerY)
    *    [`currentPageIndex`](#currentPageIndex)
    *    [`dimAfterZoom`](#dimAfterZoom)
    *    [`dimBeforeZoom`](#dimBeforeZoom)
    *    [`doubleClick`](#doubleClick)
    *    [`elementSelector`](#elementSelector)
    *    [`firstAjaxRequest`](#firstAjaxRequest)
    *    [`firstPageLoaded`](#firstPageLoaded)
    *    [`firstRowLoaded`](#firstRowLoaded)
    *    [`fullscreenStatusbar`](#fullscreenStatusbar)
    *    [`goDirectlyTo`](#goDirectlyTo)
    *    [`heightAbovePages`](#heightAbovePages)
    *    [`horizontalOffset`](#horizontalOffset)
    *    [`horizontalPadding`](#horizontalPadding)
    *    [`inFullScreen`](#inFullScreen)
    *    [`inGrid`](#inGrid)
    *    [`itemTitle`](#itemTitle)
    *    [`lastPageLoaded`](#lastPageLoaded)
    *    [`lastRowLoaded`](#lastRowLoaded)
    *    [`maxHeight`](#maxHeight)
    *    [`maxWidth`](#maxWidth)
    *    [`mobileSafari`](#mobileSafari)
    *    [`numPages`](#numPages)
    *    [`pages`](#pages)
    *    [`panelHeight`](#panelHeight)
    *    [`panelWidth`](#panelWidth)
    *    [`prevVptTop`](#prevVptTop)
    *    [`scaleWait`](#scaleWait)
    *    [`selector`](#selector)
    *    [`scrollSoFar`](#scrollSoFar)
    *    [`totalHeight`](#totalHeight)
    *    [`verticalOffset`](#verticalOffset)
    *    [`verticalPadding`](#verticalPadding)
    *    [`viewerXOffset`](#viewerXOffset)
    *    [`viewerYOffset`](#viewerYOffset)
    *    [`zoomInCallback`](#zoomInCallback)
    *    [`zoomOutCallback`](#zoomOutCallback)
*    [Private functions](#private-functions)
    *    [`verticallyInViewport()`](#verticallyInViewport)
    *    [`isTileVisible()`](#isTileVisible)
    *    [`isPageVisible()`](#isPageVisible)
    *    [`isRowVisible()`](#isRowVisible)
    *    [`isTileLoaded()`](#isTileLoaded)
    *    [`isPageLoaded()`](#isPageLoaded)
    *    [`isRowLoaded()`](#isRowLoaded)
    *    [`loadPage()`](#loadPage)
    *    [`loadRow()`](#loadRow)
    *    [`deletePage()`](#deletePage)
    *    [`deleteRow()`](#deleteRow)
    *    [`pageInRange()`](#pageInRange)
    *    [`rowInRange()`](#rowInRange)
    *    [`pageAboveViewport()`](#pageAboveViewport)
    *    [`rowAboveViewport()`](#rowAboveViewport)
    *    [`pageBelowViewport()`](#pageBelowViewport)
    *    [`rowBelowViewport()`](#rowBelowViewport)
    *    [`attemptPageShow()`](#attemptPageShow)
    *    [`attemptRowShow()`](#attemptRowShow)
    *    [`attemptPageHide()`](#attemptPageHide)
    *    [`attemptRowHide()`](#attemptRowHide)
    *    [`adjustPages()`](#adjustPages)
    *    [`adjustRows()`](#adjustRows)
    *    [`scrollAfterRequest()`](#scrollAfterRequest)
    *    [`ajaxRequest()`](#ajaxRequest)
    *    [`setupInitialLoad()`](#setupInitialLoad)
    *    [`clearDocument()`](#clearDocument)
    *    [`loadDocument()`](#loadDocument)
    *    [`loadGrid()`](#loadGrid)
    *    [`setCurrentPage()`](#setCurrentPage)
    *    [`handleScroll()`](#handleScroll)
    *    [`handleGridScroll()`](#handleGridScroll)
    *    [`handleZoom()`](#handleZoom)
    *    [`handleZoomSlide()`](#handleZoomSlide)
    *    [`gotoPage()`](#gotoPage)
    *    [`handleDoubleClick()`](#handleDoubleClick)
    *    [`blockMove()`](#blockMove)
    *    [`scale()`](#scale)
    *    [`toggleFullscreen()`](#toggleFullscreen)
    *    [`enterFullscreen()`](#enterFullscreen)
    *    [`leaveFullscreen()`](#leaveFullscreen)
    *    [`toggleGrid()`](#toggleGrid)
    *    [`enterGrid()`](#enterGrid)
    *    [`leaveGrid()`](#leaveGrid)
    *    [`handleEvents()`](#handleEvents)
    *    [`createFullscreenStatusbar`](#createFullscreenStatusbar)
    *    [`createZoomSlider()`](#createZoomSlider)
    *    [`createGridIcon()`](#createGridIcon)
    *    [`createGotoPage()`](#createGotoPage)
    *    [`init()`](#init)
*    [Public functions](#public-functions)
    *    [`getItemTitle()`](#getItemTitle)
    *    [`gotoPage()`](#gotoPage)
    *    [`getCurrentPage()`](#getCurrentPage)
    *    [`getZoomLevel()`](#getZoomLevel)
    *    [`zoomIn()`](#zoomIn2)
    *    [`zoomOut()`](#zoomOut2)
    *    [`inViewport()`](#inViewport)
*   [Utility functions](#utility-functions)
    *   [`generateId()`](#generateId)
    *   [`executeCallback()`](#executeCallback)
    *   [`getHashParam()`](#getHashParam)
    *   [`updateHashParam()`](#updateHashParam)
    *   [`oneFingerScroll()`](#oneFingerScroll)
    *   [`dragScrollable()`](#dragScrollable)
    *   [`pnotify()`](#pnotify)
*   [Order in which functions are called](#order)

<a name="wiki-overrideable-settings"></a>

Overrideable settings
---------------------

These are settings that can be specified by the user in the file (HTML, PHP, etc) where the document viewer is to appear. They are found in the `defaults` array. All of them have values that they default to if they are not specified by the user; however, some settings need to be configured in order for the document viewer to function properly. Must be set upon instantiation, in the following format:

```javascript
$('#documentpanel').diva({
    // ...
    settingName: 'Blah blah',
    anotherSettingName: 'Blah blah blah',
    // ...
});
```

These settings are all referenced in the form `settings.variableName`; for instance, to access or change the `fixedPadding`, use `settings.fixedPadding`.
<a name="wiki-adaptivePadding"></a>
###adaptivePadding###

*   **Type**: float
*   **Mandatory**: no (defaults to 0.05)

A decimal, between 0 and 1, that determines the padding between pages (vertically) and around the edges of pages (horizontally) based on the average height and width of the pages in the document. For instance, if set to 0.05, horizontal padding will be 5% of the average width and vertical padding will be 5% of the average height. To disabled adaptive padding and instead used a fixed padding per page, set this to 0; the fixed padding per page can then be set in [`settings.fixedPadding`](#fixedPadding).
<a name="wiki-backendServer"></a>
###backendServer###

*   **Type**: string
*   **Mandatory**: Yes

The address to the script serving up the JSON data. Format:
```javascript
    backendServer: "http://www.yourdomain.com/divaserve.php?d=[image directory]",
```
<a name="wiki-enableAutoTitle"></a>
###enableAutoTitle###

*   **Type**: boolean
*   **Mandatory**: no (defaults to true)

If set to true, a div element with id `1-diva-title` (assuming there is only one document viewer on the page) will be created as the first child of the wrapper element (the element that the document viewer is created upon), and that div will contain the title of the document. This probably only needs to be set to false if you don't want the title to appear at all, or want it to appear somewhere completely different in the document, or want to add something before or after the title; for the latter cases, you can get the title of the document using the [`getItemTitle()`](#getItemTitle) method. If you just want to change the appearance of the title you can easily do so through CSS, by targeting `#1-diva-title`.
<a name="wiki-enableFullscreen"></a>
###enableFullscreen###

*   **Type**: boolean
*   **Mandatory**: no (defaults to true)

Enable or disable fullscreen mode. Fullscreen mode can be toggled using an icon that appears, by default, in the top left corner of the document.
<a name="wiki-enableGotoPage"></a>
###enableGotoPage###

*    **Type**: boolean
*    **Mandatory**: No (defaults to true)

Set to true if you want a "Go to page" input field, where the user can enter the page number they want to jump directly to.
<a name="wiki-enableGrid"></a>
###enableGrid###

*   **Type**: boolean
*   **Mandatory**: No (defaults to true)

Set to true if you want to enable grid mode, wherein the user can see multiple pages in one row. See issue #24 for background.
<a name="wiki-enableKeyScroll"></a>
###enableKeyScroll###

*   **Type**: boolean
*   **Mandatory**: No (defaults to true)

If set to true, the user can scroll down through the document by pressing the page up and page down keys anywhere on the page. This overrides the default page up/down key behaviour of scrolling the entire document, and can be disabled if desired.
<a name="wiki-enableSpaceScroll"></a>
###enableSpaceScroll###

*   **Type**: boolean
*   **Mandatory**: No (defaults to false)

If set to true, the user can scroll down through the document by pressing the space key anywhere on the page. Set to false initially to prevent interference with possible search bars or input boxes.
<a name="wiki-enableZoomSlider"></a>
###enableZoomSlider###

*    **Type**: boolean
*    **Mandatory**: No (defaults to true)

Set to true if you want a zoom slider, set to false if you don't. If there is no zoom slider, then the user can still zoom in and out, but can only do it through double-clicking (or pinch-zooming on a touch device).
<a name="wiki-fixedPadding"></a>
###fixedPadding###

*   **Type**: integer
*   **Mandatory**: No (defaults to 0)

The number of pixels of padding between pages and on the left and right sides of pages. Only used if [`settings.adaptivePadding`](#adaptivePadding) is set to 0. If the width of the pages is sufficiently smaller than the width of the document viewer, then the width will vary; however, this setting will always dictate the minimum width.
<a name="wiki-iipServerBaseUrl"></a>
###iipServerBaseUrl###

*    **Type**: string
*    **Mandatory**: Yes

The address to the IIPImage server script, along with the absolute path to the directory the images are stored in. Format:

```javascript
    iipServerBaseUrl: "http://www.yourdomain.com/path-to-cgi-directory/iipsrv-script-name?FIF=/path/to/images/",
```

<a name="wiki-maxZoomLevel"></a>
###maxZoomLevel###

*    **Type**: integer
*    **Mandatory**: No (defaults to the max zoom of the images, as obtained through the AJAX request)

You only need to change this if you want to limit the number of times users can zoom in. It is not recommended that you change this unless you know what the maximum zoom level is for the document you will be showing, as setting to above the maximum zoom level will have undesired results.
<a name="wiki-minZoomLevel"></a>
###minZoomLevel###

*    **Type**: integer
*    **Mandatory**: No (defaults to 0)

You only need to change this if you want to limit the number of times users can zoom out. Make sure that this value is lower than (or equal to, if you want to prevent zooming entirely) that for [`settings.maxZoomLevel`](#maxZoomLevel).
<a name="wiki-onFullscreen"></a>
###onFullscreen###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

Callback function, executed when the user enters or exits fullscreen mode. Not executed during the initial load.
<a name="wiki-onFullscreenEnter"></a>
###onFullscreenEnter###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

Callback function, executed whenever the user enters fullscreen mode. Not executed during the initial load, if the initial load happens to be in fullscreen mode.
<a name="wiki-onFullscreenExit"></a>
###onFullscreenExit###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

Callback function, executed whenever the user exits fullscreen mode.
<a name="wiki-onJump"></a>
###onJump###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

A callback function that will be executed each time the user attempts to go straight to a page using the "Go to page" box. Should be wrapped in an anonymous function that takes the desired page number as the parameter (optional). Will only be used if [`settings.enableGotoPage`](#enableGotoPage) is set to true. Format:

```javascript
    onJump: function(desiredPageNumber) {
        doSomething(desiredPageNumber);
        doSomethingElse();
    },
```

<a name="wiki-onReady"></a>
###onReady###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

Callback function, executed when (and only when) the initial load is complete. Defined near the end of [`loadDocument()`](#loadDocument).
<a name="wiki-onScroll"></a>
###onScroll###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

A callback function, taking the index of the new current page as a parameter, that will be executed whenever a scroll event is fired within the document viewer. Scroll events occur when the user scrolls through the documents by any method, including the page up/down keys (if [`settings.enableKeyScroll`](#enableKeyScroll) is enabled), the scrollbar, and the mousewheel; a scroll event is also fired after each zoom and when the user attempts to jump to a specific page. Note that this function will be executed for every scroll event, regardless of whether the user is scrolling up or down; if it is necessary to distinguish between the two, you can assign callback functions to [`settings.onScrollUp`](#onScrollUp) and [`settings.onScrollDown`](#onScrollDown) instead.

Wrap the function call(s) and/or steps in an anonymous function, in the following format:

```javascript
    onScroll: function(newPageIndex) {
        doSomething(newPageIndex);
        doSomethingElse();
    },
```

<a name="wiki-onScrollDown"></a>
###onScrollDown###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

A callback function that is only executed when a user scrolls down. Format:

```javascript
    onScrollDown: function(newPageIndex) {
        doSomething();
        doSomethingElse();
    },
```

<a name="wiki-onScrollUp"></a>
###onScrollUp###

*   **Type**: function
*   **Mandatory**: No (defaults to null)

A callback function that is only executed when a user scrolls up. Format:

```javascript
    onScrollUp: function(newPageIndex) {
        doSomething();
        doSomethingElse();
    },
```

<a name="wiki-onZoom"></a>
###onZoom###

*   **Type**: function
*   **Mandatory**: no (defaults to null)

A callback function that is executed whenever a zoom event is fired on the document viewer. Such an event will be fired whenever the user moves the zoom slider, double-clicks to zoom in or out, or pinch-zooms on a touch device. The callback function should be wrapped in an anonymous function that takes the new zoom level as a parameter (if desired). If you need to distinguish between zooming in and zooming out, you can make use of [`settings.onZoomIn`](#onZoomIn) and [`settings.onZoomOut`](#onZoomOut) instead.

Format:

```javascript
    onZoom: function(newZoomLevel) {
        doSomething(newZoomLevel);
        doSomethingElse();
    },
```

<a name="wiki-onZoomIn"></a>
###onZoomIn###

*   **Type**: function
*   **Mandatory**: no (defaults to null)

A callback function that is only executed when the user zooms in. Should be wrapped in an anonymous function that takes the new zoom level as a parameter (optional). Format:

```javascript
    onZoomIn: function(newZoomLevel) {
        doSomething(newZoomLevel);
        doSomethingElse();
    },
```

<a name="wiki-onZoomOut"></a>
###onZoomOut###

*   **Type**: function
*   **Mandatory**: no (defaults to null)

A callback function that is only executed when the user zooms out. Should be wrapped in an anonymous function that takes the new zoom level as a parameter (optional). Format:

```javascript
    onZoomOut: function(newZoomLevel) {
        doSomething(newZoomLevel);
        doSomethingElse();
    },
```

<a name="wiki-pagesPerGridRow"></a>
###pagesPerGridRow###

*   **Type**: integer
*   **Mandatory**: No (defaults to 5)

The default number of pages to display per row in grid view. The width of each page is calculated based on this figure.
<a name="wiki-tileFadeSpeed"></a>
###tileFadeSpeed###

*   **Type**: integer or string
*   **Mandatory**: No (defaults to 300)

Used in conjunction with the jQuery [`fadeIn`](http://api.jquery.com/fadein/) method. Sets the duration of the animation, in milliseconds. The strings 'fast' and 'slow' can also be used to indicate durations of 200 and 600 milliseconds, respectively.
<a name="wiki-tileHeight"></a>
###tileHeight###

*    **Type**: integer
*    **Mandatory**: No (defaults to 256)

The height of the tiles, in pixels. Usually tiles are 256x256, but if you have nonstandard tile sizes then you can change this.
<a name="wiki-tileWidth"></a>
###tileWidth###

*    **Type**: integer
*    **Mandatory**: No (defaults to 256)

The width of the tiles, in pixels. Same as above.
<a name="wiki-viewportMargin"></a>
###viewportMargin###

*   **Type**: integer
*   **Mandatory**: No (defaults to 200)

The distance beyond the edge of the viewport to be counted as "within for the viewport". For smoother scrolling (see issue #44).
<a name="wiki-zoomLevel"></a>
###zoomLevel###

*    **Type**: integer
*    **Mandatory**: No (defaults to 2)

The initial zoom level. If the zoom slider has been enabled, then this is the value the zoom slider will show. If you have changed the values for [`settings.minZoomLevel`](#minZoomLevel) and/or [`settings.maxZoomLevel`](#maxZoomLevel) it is a good idea to check that this value lies within that range.

<a name="wiki-non-overrideable-settings"></a>

Non-overrideable settings
-------------------------

These variables cannot be overridden upon instantiation. They are first declared/initialised in the `globals` array. As above, these settings are all referenced in the form `settings.variableName`.
<a name="wiki-centerX"></a>
###centerX###

*    **Type**: integer
*    **Initialised in**: [`scrollAfterRequest()`](#scrollAfterRequest); the x- and y-coordinates of the new center of the viewport are calculated only if the zoom event has been triggered by a double-click

The x-coordinate of the center of the viewport before the double-click event. Relative to the left edge of the document viewer.
<a name="wiki-centerY"></a>
###centerY###

*    **Type**: integer
*    **Initialised in**: [`scrollAfterRequest()`](#scrollAfterRequest); the x- and y-coordinates of the new center of the viewport are calculated only if the zoom event has been triggered by a double-click

The y-coordinate of the center of the viewport before the double-click event. Relative to the top edge of the document viewer.
<a name="wiki-currentPageIndex"></a>
###currentPageIndex###

*    **Type**: integer
*    **Initialised in**: [`setCurrentPage()`](#setCurrentPage); set to the page that has been determined to be the current page (see the function's documentation for more on how that is determined)
<a name="wiki-dimAfterZoom"></a>
###dimAfterZoom###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to the value of [`settings.totalHeight`](#totalHeight)

Used for calculating the zoom change ratio.
<a name="wiki-dimBeforeZoom"></a>
###dimBeforeZoom###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to the value of [`settings.dimAfterZoom`](#dimAfterZoom) after the scroll request has taken place

Holds the total height (including padding) of the item at the previous zoom.
<a name="wiki-doubleClick"></a>
###doubleClick###

*    **Type**: boolean
*    **Initialised in**: [`handleZoom()`](#handleZoom) or [`handleDoubleClick()`](#handleDoubleClick); set to false in the former and true in the latter

If a double-click triggered the the most zoom, it will be true; otherwise, it will be false. Set to false initially.
<a name="wiki-elementSelector"></a>
###elementSelector###

*   **Type**: string
*   **Initialised in**: [`init()`](#init); set to the ID of the element the document viewer was created upon, plus the # for easy selection. For example, if the document viewer was created like this:

```javascript
$('#documentviewer').diva({
    ...
    // settings go here
    ...
});
```

then `settings.elementSelector` would hold `#documentviewer`. Note that the element should be a block element, most likely a div, and should be created before calling `diva` on it, preferably as part of the original HTML document.
<a name="wiki-firstAjaxRequest"></a>
###firstAjaxRequest###

*   **Type**: boolean
*   **Initialised in**: `globals`; set to true initially, and set to false after the first ajax request in [`ajaxRequest()`](#ajaxRequest).

Used to initialise some settings and perform some steps required only after the first AJAX request.
<a name="wiki-firstPageLoaded"></a>
###firstPageLoaded###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to 0 after every ajax request

Holds the index of the first page visible in the viewport (i.e. appended to the DOM). Modified in [`attemptPageShow()`](#attemptPageShow) and in [`attemptPageHide()`](#attemptPageHide).
<a name="wiki-firstRowLoaded"></a>
###firstRowLoaded###

*   **Type**: integer
*   **Initialised in**: [`loadGrid()`](#loadGrid); set to the index of the first row to be loaded

Holds the index of the first row visible in the viewport (i.e. appended to the DOM). Modified in [`attemptRowShow()`](#attemptRowShow) and in [`attemptRowHide()`](#attemptRowHide).
<a name="wiki-fullscreenStatusbar"></a>
###fullscreenStatusbar###

*   **Type**: object
*   **Initialised in**: [`createFullscreenStatusbar()`](#createFullscreenStatusbar)

Holds the object created by the `$.pnotify` plugin, which shows the current page that the user is viewing when in fullscreen mode.
<a name="wiki-goDirectlyTo"></a>
###goDirectlyTo###

*   **Type**: integer
*   **Initialised in**: [`init()`](#init)

Holds the index of the page to jump directly to upon initial load, based on the hash parameter in the URL (e.g. `#p=10` would indicate a page number of 10 and thus an index of 9).
<a name="wiki-heightAbovePages"></a>
###heightAbovePages###

*    **Type**: array
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); the height above each page is calculated when looping through the [`settings.pages`](#pages) array.

Used for jumping to specific pages, as well as for calculating the offset, of each page, from the top of the container element.
<a name="wiki-horizontalOffset"></a>
###horizontalOffset###

*    **Type**: integer
*    **Initialised in**: [`handleZoom()`](#handleZoom); set to the current horizontal scroll from the left edge of the viewport (just before the user zooms in)

Used in [`scrollAfterRequest()`](#scrollAfterRequest) for calculating the desired horizontal scroll after each AJAX request (entering/leaving fullscreen, zooming in or out).
<a name="wiki-horizontalPadding"></a>
###horizontalPadding###

*   **Type**: integer
*   **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set after the first request to either the fixed padding or the calculated padding based on the average width and [`settings.adaptivePadding`](#adaptivePadding)

If adaptive padding is set, then this will be recalculated after each AJAX request.
<a name="wiki-ID"></a>
###ID###

*   **Type**: string
*   **Initialised in**: [`init()`](#init); set to the return value of [`$.generateId('diva-')`](#generateId)

Holds the prefix for all diva-related IDs for this document viewer. If there is only one document viewer on a page, the prefix will always be `1-diva-`.
<a name="wiki-inFullScreen"></a>
###inFullScreen###

*   **Type**: boolean
*   **Initialised in**: `globals`; set to false initially, then set to true/false in [`handleEvents()`](#handleEvents) upon the user entering/leaving fullscreen mode, respectively

Used to determine if the user is in fullscreen mode or not.
<a name="wiki-inGrid"></a>
###inGrid###

*   **Type**: boolean
*   **Initialised in**: `globals`; set to false initially, then set to true/false in [`enterGrid()`](#enterGrid) and [`leaveGrid()`](#leaveGrid), respectively

Used to determine if the user is in grid view or not.
<a name="wiki-itemTitle"></a>
###itemTitle###

*   **Type**: string
*   **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to the title of the document, as indicated in the JSON response, after the first AJAX request only

The title of the document. Used within a div of id `1-diva-title`. Can be retrieved using the public method [`getItemTitle()`](#getItemTitle).
<a name="wiki-lastPageLoaded"></a>
###lastPageLoaded###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest) while looping through the array of pages; set to the index of the last page (i.e. the page with the highest index) that is part of the DOM

Used for determining the next page that should be loaded (when scrolling down) and the next page that should be removed from the DOM (when scrolling up).
<a name="wiki-lastRowLoaded"></a>
###lastRowLoaded###

*   **Type**: integer
*   **Initialised in**: [`loadGrid()`](#loadGrid); set to the index of the last row that is part of the DOM

Used for determining the next row that should be loaded (when scrolling down) and the next row that should be removed from the DOM (when scrolling up).
<a name="wiki-maxHeight"></a>
###maxHeight###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to the value of the `mx_h` variable returned from the AJAX request

Not currently used, but may be used in future versions for the [orientation change feature](/DDMAL/diva.js/issues/4).
<a name="wiki-maxWidth"></a>
###maxWidth###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to the value of the `mx_w` variable returned from the AJAX request

Used for determining the amount of horizontal padding for smaller pages in cases where the page width plus the horizontal padding is larger than the viewport.
<a name="wiki-mobileSafari"></a>
###mobileSafari###

*   **Type**: boolean
*   **Initialised in**: [`init()`](#init); set to true if the value of the `navigator.platform` variable is `iPad`, `iPhone`, or `iPod`.

For enabling special features (pinch-zooming, one-finger scroll) and better handling of panel dimensions on Apple touch devices.
<a name="wiki-numPages"></a>
###numPages###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to the value of `data.pgs.length` (i.e. the length of the array of pages returned from the AJAX request)

Used in [`inRange()`](#inRange) for determining if a page index is a valid index.
<a name="wiki-numRows"></a>
###numRows###

*   **Type**: integer
*   **Initialised in**: [`loadGrid()`](#loadGrid); set to the ceiling of the number of pages divided by the number of pages per row

Used in [`rowInRange()`](#rowInRange) for determining if a row index is a valid index.
<a name="wiki-pages"></a>
###pages###

*    **Type**: array
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest) with the contents of the `pgs` array returned from the JSON request

An array holding the data for all the pages in this document. Each element in the array contains the following data:

*    `h`: The height of the image, in pixels, at the desired zoom level.
*    `c`: The number of columns of 256x256 tiles in the image at the desired zoom level. For instance, if the width of the image were 200 pixels, the number of columns would be 1; if the width were 300 pixels, the number of columns would be 2.
*    `r`: The number of rows of 256x256 tiles in the image at the desired zoom level. See above, but with height.
*    `fn`: The filename of the image (in .tif format) on the server, relative to the specified base url ([`iipServerBaseUrl`](#iipServerBaseUrl)). 
*    `w`: The width of the image, in pixels, at the desired zoom level.
*    `m_z`: The maximum zoom of the image.

The variable names are all fairly short to cut down on the amount of data transferred in each request. 
<a name="wiki-panelHeight"></a>
###panelHeight###

*    **Type**: integer
*    **Initialised in**: [`init()`](#init); set to the height of the outer element, `1-diva-outer` (set in the CSS file)

When an Apple touch device is detected, an optimal size is calculated and set for the height within [`handleEvents()`](#handleEvents). Recalculated when toggling fullscreen mode.
<a name="wiki-panelWidth"></a>
###panelWidth###

*    **Type**: integer
*    **Initialised in**: [`init()`](#init); set to the width of the outer element, which is itself inherited from the element the document viewer is instantiated on

This is also reset for Apple touch devices based on the size of the screen of the device. For normal screens, this is set to the width of the element the plugin object was created on (i.e., [`settings.elementSelector`](#elementSelector). For that reason it is important to set the width of the container element.
<a name="wiki-prevVptTop"></a>
###prevVptTop###

*    **Type**: integer
*    **Initialised in**: [`scrollAfterRequest()`](#scrollAfterRequest); set to 0

Used for determining the direction of the scroll. First set in [`scrollAfterRequest()`](#scrollAfterRequest) (so that it is set back to 0 after the initial load and each zoom event), but also modified in [`handleScroll()`](#handleScroll), where it is set to the current scroll.
<a name="wiki-scaleWait"></a>
###scaleWait###

*   **Type**: boolean
*   **Initialised in**: `globals`; set to to false initially, then set to true at the beginning of each pinch-zoom event (handled by [`scale()`](#scale)), then set to false after that zoom event is complete (within [`ajaxRequest()`](#ajaxRequest))

Used for preventing multiple scale events (when only one is desired) from being fired on the iPad. Functions as a sort of timeout.
<a name="wiki-selector"></a>
###selector###

*   **Type**: string
*   **Initialised in**: [`init()`](#init); set to the value of [`settings.ID`](#ID) with a `#` in front of it

For easy selection of DOM elements.
<a name="wiki-scrollSoFar"></a>
###scrollSoFar###

*    **Type**: integer
*    **Initialised in**: [`handleScroll()`](#handleScroll); set to the user's current vertical scroll, relative to the top of the `outerdrag` element

Used mainly for determining if a page is within the current viewport or not.
<a name="wiki-totalHeight"></a>
###totalHeight###

*    **Type**: integer
*    **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set to the height of all the images stacked together, plus the padding between the pages

Used for setting the height of the inner element (`1-diva-inner`), as that must be set for the dragScrollable plugin.
<a name="wiki-verticalOffset"></a>
###verticalOffset###

*    **Type**: integer
*    **Initialised in**: [`handleZoom()`](#handleZoom); set to the current vertical scroll from the top of the viewport (just before the user zooms in)

Used in [`scrollAfterRequest()`](#scrollAfterRequest) for calculating the desired vertical scroll after each AJAX request (entering/leaving fullscreen, zooming in or out).
<a name="wiki-verticalPadding"></a>
###verticalPadding###

*   **Type**: integer
*   **Initialised in**: [`ajaxRequest()`](#ajaxRequest); set after the first request to either the fixed padding or the calculated padding based on the average height and [`settings.adaptivePadding`](#adaptivePadding)

If adaptive padding is set, then this will be recalculated after each AJAX request. Used for determining the padding between pages.
<a name="wiki-viewerXOffset"></a>
###viewerXOffset###

*    **Type**: integer
*    **Initialised in**: [`handleEvents()`](#handleEvents); set within the jQuery `dblclick()` event handler to the offset from the left edge of the document viewer to the left edge of the window

Used when zooming in or out through double-clicking.
<a name="wiki-viewerYOffset"></a>
###viewerYOffset###

*    **Type**: integer
*    **Initialised in**: [`handleEvents()`](#handleEvents); set within the jQuery `dblclick()` event handler to the offset from the top of the document viewer to the top of the window

Used when zooming in or out through double-clicking.
<a name="wiki-zoomInCallback"></a>
###zoomInCallback###

*   **Type**: function
*   **Initialised in**: [`this.zoomIn()`](#zoomIn2); set to the optional callback function parameter

Used to hold the one-time callback for the [`this.zoomIn()`](#zoomIn2) public function.
<a name="wiki-zoomOutCallback"></a>
###zoomOutCallback###

*   **Type**: function
*   **Initialised in**: [`this.zoomOut()`](#zoomOut2); set to the optional callback function parameter

Used to hold the one-time callback for the [`this.zoomOut()`](#zoomOut2) public function.
<a name="wiki-private-functions"></a>

Private functions
-----------------

<a name="wiki-verticallyInViewport"></a>
###verticallyInViewport(top, bottom)###

*   **Parameters**: 2
    *   **top**: Integer (the number of pixels from the top of the document panel - the outer element - of the top of the tile or page being checked)
    *   **bottom**: Integer (the number of pixels from the top of the document panel - the outer element - of the bottom of the tile or page being checked)
*   **Return type**: boolean
*   **Called by**: [`isPageVisible()`](#isPageVisible), [`isTileVisible()`](#isTileVisible)

Given the coordinates of the top and bottom of a page or tile, it will check if that page is within the viewport or not, returning true if it is and false if it is not. This is determined based on where the user is in the document (through the vertical scroll) and the coordinates given.
<a name="wiki-isPageLoaded"></a>
###isPageLoaded(pageIndex)###

*   **Parameters**: 1
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to check)
*   **Return type**: boolean
*   **Called by**: [`loadPage()`](#loadPage), [`deletePage()`](#deletePage)

Checks if a page has been appended to the DOM or not. Since diva.js uses virtual rendering techniques, all pages that have been appended to the DOM either are visible in the viewport or are very close to the edge, and vice versa. The actual check is done using the `length` property through a jQuery selector for the div with the ID corresponding to the pageIndex parameter - if the length is 0, then the function returns false; otherwise, it returns true.
<a name="wiki-isPageVisible"></a>
###isPageVisible(pageIndex)###

*   **Parameters**: 1
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to check)
*   **Return type**: boolean
*   **Called by**: [`attemptPageShow()`](#attemptPageShow), [`ajaxRequest()`](#ajaxRequest)

Calculates the top and bottom coordinates of the parameter page, then calls [`verticallyInViewport`](#verticallyInViewport).
<a name="wiki-isTileVisible"></a>
###isTileVisible(pageIndex, tileRow, tileCol)###

*   **Parameters**: 3
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to check)
    *    **tileRow**: Integer (the tile row; starts indexing at 0)
    *    **tileCol**: Integer (the tile column; starts indexing at 0)
*   **Return type**: boolean
*   **Called by**: [`loadPage()`](#loadPage)

Calculates the top and bottom coordinates of the tile specified by the parameters, then calls [`verticallyInViewport()`](#verticallyInViewport).
<a name="wiki-isTileLoaded"></a>
###isTileLoaded(pageIndex, tileNumber)###

*   **Parameters**: 2
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to check)
    *    **tileNumber**: Integer (the tile number; starts indexing at 0)
*   **Return type**: boolean
*   **Called by**: [`loadPage()`](#loadPage)

Checks if a specific tile has been appended to the DOM or not.
<a name="wiki-loadPage"></a>
###loadPage(pageIndex)###

*    **Parameters**: 1
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to load)
*    **Return type**: N/A
*    **Called by**: [`attemptPageShow()`](#attemptPageShow), [`ajaxRequest()`](#ajaxRequest)

If the page is not present in the document body (determined by calling [`isPageLoaded()`](#isPageLoaded)), then this function will create a div with an ID of `?-diva-page-n` where `n` is the index, in the array of pages, of the page to append, and `?` refers to the prefix of the ID of this element (see [`settings.elementSelector`](#elementSelector)).  First, the left offset of the page div is calculated based on the width of the page as well as the maximum width amongst all the pages (see in-code calculations and comments for details). Within the page div, each tile in the image is looped through, and the corresponding left and top offsets calculated; if that tile is determined to be near the viewport vertically (see [`verticallyInViewport()`](#verticallyInViewport)), the div for that tile is then added to the string to be appended. This is done using an array as a string builder instead of string concatenation (with `push()` instead of `+`) to improve speed. Each page is positioned absolutely, as is each tile within each page.

The div is then appended directly to the document body. Note that this function is only called when it has been previously determined that the page is near the viewport (within the calling function). Furthermore, if the div is already present in the document body, but not all of its tiles are, then the tiles that are near the viewport will be appended as needed.
<a name="wiki-deletePage"></a>
###deletePage(pageIndex)###

*   **Parameters**: 1
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to delete)
*   **Return type**: N/A
*   **Called by**: [`attemptPageHide()`](#attemptPageHide)

If the page is present in the document body (determined by calling [`isPageLoaded()`](#isPageLoaded)), then the div containing the page will be removed using jQuery's [`remove()`](http://api.jquery.com/remove) function using the div's ID as a selector. Whether or not the page should be visible or not is determined in the calling function, [`attemptPageHide()`](#attemptPageHide).
<a name="wiki-inRange"></a>
###inRange(pageIndex)###

*    **Parameters**: 1
    *    **pageIndex**: Integer (a possible index in the array of pages)
*    **Return type**: boolean
*    **Called by**: [`attemptPageShow()`](#attemptPageShow), [`attemptPageHide()`](#attemptPageHide), [`gotoPage()`](#gotoPage)

A private helper function called by several others to check if the proposed pageIndex refers an index in the array of pages. Used for avoiding array index out of bounds errors and the like.
<a name="wiki-aboveViewport"></a>
###aboveViewport(pageIndex)###

*    **Parameters**: 1
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to check)
*    **Return type**: boolean
*    **Called by**: [`attemptPageShow()`](#attemptPageShow), [`attemptPageHide()`](#attemptPageHide)

Checks if a page is above the viewport or not. Used when the user is scrolling down, in two ways:
*    When called by [`attemptPageShow()`](#attemptPageShow): If the page is above the viewport, then this page should not be shown but the next page should still be checked for viewport nearness. [`attemptPageShow()`](#attemptPageShow) will thus recursively call itself with `pageIndex + 1` as the first parameter.
*    When called by [`attemptPageHide()`](#attemptPageHide): If the page is above the viewport, then the page should be deleted from the DOM. [`deletePage()`](#deletePage) is then called with this `pageIndex` passed as a parameter, [`settings.firstPageLoaded`](#firstPageLoaded) is incremented to reflect the new "first page loaded" and [`attemptPageHide()`](#attemptPageHide) will then recursively call itself with the new [`settings.firstPageLoaded`](#firstPageLoaded) passed as the `pageIndex`.

<a name="wiki-belowViewport"></a>
###belowViewport(pageIndex)###

*    **Parameters**: 1
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to check)
*    **Return type**: boolean
*    **Called by**: [`attemptPageShow()`](#attemptPageShow), [`attemptPageHide()`](#attemptPageHide)

Checks if a page is below the viewport or not. Used when the user is scrolling up, in two ways:
*    When called by [`attemptPageShow()`](#attemptPageShow): If the page is below the viewport, then this page should not be shown but the next page should still be checked for viewport nearness. [`attemptPageShow`](#attemptPageShow) will thus recursively call itself with `pageIndex - 1` as the first parameter.
*    When called by [`attemptPageHide()`](#attemptPageHide): If the page is below the viewport, then the page should be deleted from the DOM. [`deletePage()`](#deletePage) is then called with this `pageIndex` passed as a parameter, [`settings.lastPageLoaded`](#lastPageLoaded) is decremented to reflect the new "last page loaded" and [`attemptPageHide()`](#attemptPageHide) will then recursively call itself with the new [`settings.lastPageLoaded`](#lastPageLoaded) passed as the `pageIndex`.
<a name="wiki-setCurrentPage"></a>
###setCurrentPage(direction, pageIndex)###

*   **Parameters**: 2
    *    **direction**: Integer (the direction in which the user is scrolling. Can be 1, 0, or 1. A +1 indicates that the user is scrolling down; a -1 indicates that the user is scrolling up; and a 0 is used to bypass the check to determine the current page (when called by gotoPage))
    *    **pageIndex**: Integer (optional argument; only used when direction is 0. Used when this function is called by gotoPage to set the current page directly)
*    **Return type**: N/A
*    **Called by**: [`setCurrentPage()`](#setCurrentPage) (recursively), [`attemptPageShow()`](#attemptPageShow), [`gotoPage()`](#gotoPage)

This function determines the what the "current page" is, stores it in [`settings.currentPageLoaded`](#currentPageLoaded), then updates the "Current page" element to reflect the new current page (if it has changed). The "current page" is considered to be the first page whose top is below the viewport, **unless** the top of that page is below the middle of the viewport; in that case, the previous page is taken. If there are no pages with tops below the top of the viewport, the last page is taken as the current page. However, if the direction is set to 0, then the above is bypassed and the current page is set to be the optional `pageIndex` parameter.
<a name="wiki-attemptPageShow"></a>
###attemptPageShow(pageIndex, direction)###

*    **Parameters**: 2
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to attempt to show)
    *    **direction**: Integer (the direction in which the user is scrolling. A positive direction indicates scrolling down, while a negative direction indicates scrolling up)
*    **Return type**: N/A
*    **Called by**: [`attemptPageShow()`](#attemptPageShow) (recursively), [`adjustPages()`](#adjustPages)

Recursive function.
<a name="wiki-attemptPageHide"></a>
###attemptPageHide(pageIndex, direction)###

*    **Parameters**: 2
    *    **pageIndex**: Integer (the index, in the array of pages, of the page to attempt to hide)
    *    **direction**: Integer (the direction in which the user is scrolling. A positive direction indicates scrolling down, while a negative direction indicates scrolling up)
*    **Return type**: N/A
*    **Called by**: [`attemptPageHide()`](#attemptPageHide) (recursively), [`adjustPages()`](#adjustPages)

Also recursive.
<a name="wiki-adjustPages"></a>
###adjustPages(direction)###

*    **Parameters**: 1
    *    **direction**: Integer (the direction in which the user is scrolling. A positive direction indicates scrolling down, while a negative direction indicates scrolling up)
*    **Return type**: N/A
*    **Called by**: [`handleScroll()`](#handleScroll)

Handles calling the functions that will attempt to show/hide pages as necessary.
<a name="wiki-scrollAfterRequest"></a>
###scrollAfterRequest()###

*    **Parameters**: 0
*    **Return type**: N/A
*    **Called by**: [`ajaxRequest()`](#ajaxRequest)

Takes care of vertical and horizontal scrolling after an ajax request.
<a name="wiki-ajaxRequest"></a>
###ajaxRequest(zoomLevel)###

*    **Parameters**: 1
    *    **zoomLevel**: Integer (between 0, the minimum, and 5, the maximum (inclusive), corresponding to the desired level of zoom. (self note: max is 5 by default, but for some images with lower resolutions, the max is less than 5))
*    **Return type**: N/A
*    **Called by**: [`handleZoom()`](#handleZoom), [`handleDoubleClick()`](#handleDoubleClick), [`handleEvents()`](#handleEvents)

This function is called upon both the initial page load (with the zoom level used being the default zoom level, as set in [`settings.zoomLevel`](#zoomLevel) and each zoom event (either through the zoom slider or double-clicking). It firsts changes some of the settings based on the data returned from the request (the max width, the number of pages, the height above each page, etc), then loops through the first few pages that should be visible in the viewport and appends them to the DOM. Then, after the initial pages are loaded, it calls [`scrollAfterRequest()`](#scrollAfterRequest) to scroll the user to the proper place. If the request was triggered by a zoom slider event, then this place is calculated based on the user's position in the document at the previous zoom; if it was triggered by a double-click event, then the coordinates of the double-click event are used to determine the new center of the viewport. Otherwise, if this is the initial page load, then the user is only scrolled horizontally (so that the pages are centered in the viewport).

See the [relevant section in the development notes](Development-notes#ajax-request) for the data that is being returned from each AJAX request.
<a name="wiki-handleScroll"></a>
###handleScroll()###

*    **Parameters**: 0
*    **Return type**: N/A
*    **Called by**: [`handleEvents()`](#handleEvents)

Calls [`adjustPages()`](#adjustPages) to handle the necessary appending and removing of pages. Stores the vertical scroll within [`settings.scrollSoFar`](#scrollSoFar).
<a name="wiki-handleZoom"></a>
###handleZoom(zoomLevel)###

*    **Parameters**: 1
    *    **zoomLevel**: Integer (corresponding to the new zoom level)
*    **Return type**: N/A
*    **Called by**: [`handleZoomSlide()`](#handleZoomSlide), [`handleDoubleClick()`](#handleDoubleClick)

Handles all zoom events.
<a name="wiki-handleZoomSlide"></a>
###handleZoomSlide(zoomLevel)###

*   **Parameters**: 1
    *    **zoomLevel**: Integer (corresponding to the new zoom level)
*   **Return type**: N/A
*   **Called by**: [`scale()`](#scale), [`createZoomSlider()`](#createZoomSlider)

Handles the zoom sliding event.
<a name="wiki-gotoPage"></a>
###gotoPage(pageNumber)###

*    **Parameters**: 1
    *    **pageNumber**: Integer (similar to pageIndex, but starts indexing at 1 instead of 0; to convert to an index in the array of pages, subtracting 1 is required)
*    **Return type**: boolean
*    **Called by**: [`createGotoPage()`](#createGotoPage), [`this.gotoPage()`](#this.gotoPage)

Returns true if we can jump to that page; else (in the case of an invalid or out of range page ID) return false. If the page does exist, the amount to scroll vertically is determined by an array lookup within [`settings.heightAbovePages`](#heightAbovePages).
<a name="wiki-handleDoubleClick"></a>
###handleDoubleClick(event, viewer)###

*    **Parameters**: 2
    *    **event**: The double-click event
*    **Return type**: N/A
*    **Called by**: [`handleEvents()`](#handleEvents)

Handles double-clicking to zoom in or out.
<a name="wiki-blockMove"></a>
###blockMove(event)###

*   **Parameters**: 1
    *   **event**: The `touchmove` event that the event handler is bound to
*   **Return type**: N/A
*   **Called by**: [`handleEvents()`](#handleEvents) 

Bound to the `touchmove` native event when an Apple touch device is detected. Prevents the user from moving the page.
<a name="wiki-scale"></a>
###scale(event)###

*   **Parameters**: 1
    *   **event**: The `gestureend` event that the event handler is bound to
*   **Return type**: N/A
*   **Called by**: [`handleEvents()`](#handleEvents) 

Bound to the `gestureend` native event when an Apple touch device is detected. Adds pinch-zooming support.
<a name="wiki-handleEvents"></a>
###handleEvents()###

*   **Parameters**: 0
*   **Return type**: N/A
*   **Called by**: [`init()`](#init)

Most of the events (scrolling, zooming, etc) are handled here. Most of the Apple touch device detection and support also occurs here.

<a name="wiki-createZoomSlider"></a>
###createZoomSlider()###

*    **Parameters**: 0
*    **Return type**: N/A
*    **Called by**: [`init()`](#init)

Creates the zoom slider, with an div ID of `1-diva-zoom-slider`.
<a name="wiki-createGotoPage"></a>
###createGotoPage()###

*    **Parameters**: 0
*    **Return type**: N/A
*    **Called by**: [`init()`](#init)

Creates the goto page jump box, with a div ID of `1-diva-goto-page`.
<a name="wiki-init"></a>
###init()###

*    **Parameters**: 0
*    **Return type**: N/A
*    **Called by**: Main body of the anonymous function that extends jQuery's namespace

Most of the initial setting initialisation and container element creation is performed here.

<a name="wiki-public-functions"></a>
Public functions
----------------

These functions can be called after instantiating the object, in the following manner:
```javascript
var dv = $('#diva-wrapper').data('diva');
dv.publicFunction();
var something = dv.anotherPublicFunction();
```
where `diva-wrapper` is the ID of the element that diva.js has been instantiated upon. Note that calling public functions within private functions in the diva.js code does not work very well for some reason.
<a name="wiki-this.getItemTitle"></a>
###this.getItemTitle()###

*    **Parameters**: 0
*    **Return type**: string

Returns the title of the item.
<a name="wiki-this.gotoPage"></a>
###this.gotoPage(pageNumber)###

*   **Parameters**: 1
    *   **pageNumber**: integer (page number, as opposed to index)
*    **Return type**: boolean

Takes the page number (equal to the page index + 1) as a parameter. Used for jumping directly to a page. Returns the return value of [`gotoPage()`](#gotoPage).
<a name="wiki-this.getCurrentPage"></a>
###this.getCurrentPage()###

*    **Parameters**: 0
*    **Return type**: integer

Returns the current page index in the array of pages. Since the array starts indexing from 0, it may be necessary to add 1 if the page number is desired.
<a name="wiki-this.getZoomLevel"></a>
###this.getZoomLevel()###

*    **Parameters**: 0
*    **Return type**: integer

Returns the current zoom level.
<a name="wiki-this.zoomIn"></a>
###this.zoomIn(callback)###

*   **Parameters**: 1
    *   **callback**: function (executed after the zoom is complete); optional
*   **Return type**: boolean (will return false if it it's already at the maximum zoom level)

Zoom in one level, if possible. If not possible, will return false.
<a name="wiki-this.zoomOut"></a>
###this.zoomOut(callback)##

*   **Parameters**: 1
    *   **callback**: function (executed after the zoom is complete); optional
*   **Return type**: boolean (will return false if it it's already at the minimum zoom level)

Zoom out one level, if possible. If not possible, will return false.
<a name="wiki-this.inViewport"></a>
###this.inViewport(pageNumber, topOffset, height)###

*   **Parameters**: 3
    *   **pageNumber**: integer (the number, as opposed to index, of the page to be considered)
    *   **topOffset**: integer (the number of pixels between the top of the page and the top of the element)
    *   **height**: integer (the height, in pixels, of the element)
*   **Return type**: boolean

Uses the `[verticallyInViewport()](#verticallyInViewport)` function. Used for checking if something relative to a page (for example, a search highlight box) is visible.
<a name="wiki-order"></a>

Order in which functions are called
-----------------------------------

May be useful if you need to add/modify something or if something is going wrong somewhere in the chain and you can't figure out where.

* init --> createZoomer, createGotoPage (and the related event handlers - gotoPage, handleZoom)
* initiateViewer --> ajaxRequest, handleScroll (event handler), handleDoubleClick (event handler)
* ajaxRequest --> nearViewport ... appendPage, scrollAfterRequest
* appendPage --> isPageLoaded
* handleScroll --> adjustPages
* adjustPages --> attemptPageShow, setCurrentPage, attemptPageHide
* attemptPageShow --> inRange ... (nearViewport ... appendPage) | (aboveViewport ... attemptPageShow), attemptPageShow | inRange ... (nearViewport ... appendPage) | (belowViewport ... attemptPageShow)
* attemptPageHide --> inRange ... aboveViewport ... deletePage, attemptPageHide (or the same with below viewport, depending on direction)
* handleZoom --> ajaxRequest
* gotoPage --> inRange ... setCurrentPage
