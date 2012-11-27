# 

* * *

diva.js uses a number of variables that behave like instance variables but are instead stored in a private `settings` object. Some can be set by the user, as explained in the [User-configurable settings]() section below. Others cannot be modified by the user when creating the document viewer, as their default values may be necessary for the document viewer for work; these settings are listed in the [Other settings][1] section.

These settings are all referenced in the form `settings.variableName` within the actual code. For instance, to access or change the fixedPadding while in diva.js (or from a plugin), use `settings.fixedPadding`.

These are settings that can be specified by the user when creating the diva.js instance. They are found in the `defaults` array. All of them have values that they default to if they are not specified by the user; however, some settings need to be configured for the document viewer to function properly.

These settings can be set upon instantiating the document viewer, in the following format:

    $('#diva-wrapper').diva({
        // ...
        settingName: 'Some string',
        anotherSettingName: false,
        // ...
    });
    

The full list of such settings is below.

### adaptivePadding

*   **Mandatory:** No
*   **Default value:** 0.05
*   **Comment (in the code):** The ratio of padding to the page dimension

A float, between 0 and 1, that determines the padding between pages (vertically) and around the edges of pages (horizontally) based on the average height and width of the pages in the document. For instance, if set to 0.05, horizontal padding will be 5% of the average width and vertical padding will be 5% of the average height. Note that if there are any plugins with icons enabled, the vertical padding will be at least 40 pixels to make room for the icons above each page. 

To disable adaptive padding and instead used a fixed padding per page, set this to 0; the fixed padding per page can then be set in [`settings.fixedPadding`][2].

[Back to settings list][3]

### blockMobileMove

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Prevent moving or scrolling the page on mobile devices

By default, users viewing the document from a touch device (e.g. an iPad) are unable to move the webpage, to give it more of an app-like feel. This also results in users being unable to scroll the page, which is fine if the document viewer is the only element on the page; if this is not the case, then this behaviour is undesired, in which case it can be disabled by setting `blockMobileMove` to false.

[Back to settings list][3]

### contained

*   **Mandatory:** No
*   **Default value:** false
*   **Comment (in the code):** Determines the location of the fullscreen icon

This setting controls the position of the fullscreen icon. If set to true, as in `demo/integrated-demo.html`, then the `relative-position` class will be added to the container element (setting the container element's position to `relative`, and the slider section of the toolbar will be moved over slightly to make room for the fullscreen icon. Otherwise, the fullscreen icon will simply appear at the top left corner of the page. 

[Back to settings list][3]

### divaserveURL

The address to the script serving up the JSON data. Note that this URL must be on the same domain (including subdomain and port) as the frontend. If the divaserve script is located on a different server, it's possible to use a proxy - for instance, in the demos, `divaserveURL` is set to use the `demo.php` file in the `demo/` directory, which acts as a proxy to the divaserve script on ddmal.music.mcgill.ca (for demonstration purposes only). Proxying can also be done by the web server itself; with nginx, for example, one could use `proxy_pass`.

Relative and absolute URLs should all work. There is no need to include the domain name and port as they should be the same as the domain name and port of the document viewer page.

Format:

    $('#diva-wrapper').diva({
        // ...
        backendServer: "divaserve.php",
        // ...
    });
    

[Back to settings list][3]

### enableAutoHeight

*   **Mandatory:** No
*   **Default value:** false
*   **Comment (in the code):** Automatically adjust height based on the window size

This setting controls automatic height detection. If set to false, the document viewer will not dynamically resize based on the height of the window (only outside of fullscreen mode; the document viewer will always dynamically resize in fullscreen mode). Enabling automatic height detection is only recommended if the viewer is the only element on the page, or if there is nothing beneath it. Consequently, this is disabled by default.

[Back to settings list][3]

### enableAutoTitle

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Shows the title within a div of id diva-title

If set to true, a div element with id `?-diva-title` (where ? is the number of the document viewer, 1-indexed) will be created as the first child of the wrapper element (the element that the document viewer is created upon), and that div will contain the title of the document. This probably only needs to be set to false if you don't want the title to appear at all, or want it to appear somewhere completely different in the document, or want to add something before or after the title; for the latter cases, you can get the title of the document using the [`getItemTitle()`][4] MONKEY method. If you just want to change the appearance of the title you can easily do so through CSS, by targeting the 'diva-title' class.

[Back to settings list][3]

### enableAutoWidth

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Automatically adjust width based on the window size

If set to false, the document viewer will not dynamically resize based on the width of the window (only outside of fullscreen mode; the document viewer will always dynamically resize in fullscreen mode). To ensure that the viewer is always horizontally centred, set the horizontal margins to `auto` in the CSS (e.g. `margin: 0 auto`).

[Back to settings list][3]

### enableCanvas

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Used for the canvas plugin

Set this to false to disable the canvas plugin. A user's guide to the canvas plugin can be found [here][5]. You can also configure certain settings used by the canvas plugin; more information on that can be found [here][6] MONKEY.

[Back to settings list][3]

### enableDownload

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Used for the download plugin

Set this to false to disable the download plugin. A user's guide to the download plugin can be found [here][7].

[Back to settings list][3]

### enableFilename

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Uses filenames and not page numbers for links (i=bm_001.tif, not p=1)

If set to true, the `p` hash parameter will be disabled and the viewer will instead make use of the `i` [hash parameter][8] MONKEY, which uses the filename. For instance, to go to the second page, one would have to specify `i=bm_002.tif` instead of `p=2`.

[Back to settings list][3]

### enableFullscreen

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Enable or disable fullscreen icon (mode still available)

Enable or disable the appearance of the fullscreen icon, which toggles fullscreen mode. If set to false, the icon will not appear, but it will still be possible to toggle fullscreen mode through the [public functions][9] and the `f` [hash parameter][9].

[Back to settings list][3]

### enableGotoPage

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** A "go to page" jump box

Set to true if you want a "Go to page" input field, where the user can enter the page number they want to jump directly to (shown in the screenshot below):

![Screenshot][10]

[Back to settings list][3]

### enableGridIcon

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** A grid view of all the pages

Set to true if you want to enable the icon for toggling grid view. If this is set to false, the icon will not appear but it will still be possible to toggle grid view using the [public functions][9] and the `g` [hash parameter][9].

[Back to settings list][3]

### enableGridSlider

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Slider to control the pages per grid row

Controls the "pages per row" slider in grid view. If this is disabled, then it's not possible to change the number of pages per row except through the `n` [hash parameter][9] or the [`setPagesPerRow()`][9] public function.

[Back to settings list][3]

### enableKeyScroll

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Scrolling using the page up/down keys

If set to true, the user can scroll down through the document by pressing the page up and page down keys anywhere on the page. This overrides the default page up/down key behaviour of scrolling the page (as opposed to the document viewer), and can be disabled if desired.

[Back to settings list][3]

### enableLinkIcon

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Controls the visibility of the link icon

Controls the presence of the link icon, in the top right corner. If set to false, the icon will no longer appear but the [hash parameters][9] will still work. 

[Back to settings list][3]

### enableSpaceScroll

*   **Mandatory:** No
*   **Default value:** false
*   **Comment (in the code):** Scrolling down by pressing the space key

If set to true, the user can scroll down through the document by pressing the space key anywhere on the page. Set to false initially to prevent interference with possible search bars or input boxes.

[Back to settings list][3]

### enableZoomSlider

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** Enable or disable the zoom slider (for zooming in and out)

Controls the zoom slider in document viewer. If there is no zoom slider, then the user can still zoom in and out, but can only do it through double-clicking (or pinch-zooming on a touch device).

[Back to settings list][3]

### fixedPadding

*   **Mandatory:** No
*   **Default value:** 10
*   **Comment (in the code):** Fallback if adaptive padding is set to 0

The number of pixels of padding between pages and on the left and right sides of pages. Only used if [`settings.adaptivePadding`][11] is set to 0. If the width of the pages is sufficiently smaller than the width of the document viewer, then the width will vary; however, this setting will always dictate the minimum width when adaptive padding is set to 0.

[Back to settings list][3]

### fixedHeightGrid

*   **Mandatory:** No
*   **Default value:** true
*   **Comment (in the code):** So each page in grid view has the same height (only widths differ)

If set to true, all images will have the same height in grid view. If set to false, they will all have the same width. If you know that all of your images have the exact same dimensions, then this setting doesn't matter and they will all have the same width and height. If one or more of the images is significantly wider than the rest, then you may wish to set this to false; otherwise, keep it at true.

Here is an example of a document with one page significantly wider than the rest, with `fixedHeightGrid` set to false:

![Screenshot][12]

The alternative for this document would be to set it to true, resulting in the following sparse-looking grid:

![Screenshot][13]

[Back to settings list][3]

### goDirectlyTo

*   **Mandatory:** No
*   **Default value:** 0
*   **Comment (in the code):** Default initial page to show (0-indexed)

This determines the first page that is shown when loading the document viewer. Zero-indexed, so to load page 10, set this to 9. Overridden by the `p` or `i` [hash parameters][9] (see [`settings.enableFilename`][14]).

[Back to settings list][3]

### iipServerURL

The address to the IIPImage server script, along with the absolute path to the directory the images are stored in (keep the trailing slash). Format:

    $('#diva-wrapper').diva({
        // ...
        iipServerURL: "http://www.example.com/path-to-cgi-directory/iipsrv-script-name?FIF=/path/to/images/",
        // ...
    });
    

[Back to settings list][3]

### inFullscreen

*   **Mandatory:** No
*   **Default value:** false
*   **Comment (in the code):** Set to true to load fullscreen mode initially

Set to true to enter fullscreen mode initially (upon page load). Can be overridden if the `f` [hash parameter][9] is set to false.

[Back to settings list][3]

### inGrid

*   **Mandatory:** No
*   **Default value:** false
*   **Comment (in the code):** Set to true to load grid view initially

Set to true to enter grid view initially (upon page load). Can be overridden if the `g` [hash parameter][9] is set to false. 

[Back to settings list][3]

### imageDir

The image directory, relative to the root defined in divaserve.php. No trailing or leading slashes necessary. Format:

    $('#diva-wrapper').diva({
        // ...
        imageDir: "beromunster",
        // ...
    });
    

[Back to settings list][3]

### maxPagesPerRow

*   **Mandatory:** No
*   **Default value:** 8
*   **Comment (in the code):** Maximum number of pages per row, grid view

Controls the maximum number of pages per row to display in grid view. Should be equal to or greater than [`settings.minPagesPerRow`][15] (if not, will be set to `settings.minPagesPerRow`). This value is used by the grid slider and when validating the `n` [hash parameter][9].

[Back to settings list][3]

### maxZoomLevel

*   **Mandatory:** No
*   **Default value:** -1
*   **Comment (in the code):** Optional; defaults to the max zoom returned in the JSON response

Controls the maximum zoom level in document view. Should be equal to or less than the actual lowest max zoom level of the document, as determined by the divaserve script (if not, will be set to it). This value is used by the zoom slider and when validating the `z` [hash parameter][9].

[Back to settings list][3]

### minPagesPerRow

*   **Mandatory:** No
*   **Default value:** 2
*   **Comment (in the code):** 2 for the spread view. Recommended to leave it

Controls the minimum number of pages per row to display in grid view. Should be at least 2 (if not, will be set to 2). This value is used by the slider and when validating the `n` [hash parameter][9].

[Back to settings list][3]

### minZoomLevel

*   **Mandatory:** No
*   **Default value:** 0
*   **Comment (in the code):** Defaults to 0 (the minimum zoom)

Controls the minimum zoom level in document view. This must be greater than or equal to 0 and less than [`settings.maxZoomLevel`][16] (or equal to it, if you wish to disable zooming entirely).

[Back to settings list][3]

### onModeToggle

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback for toggling fullscreen mode

Callback function, executed when the user enters or exits fullscreen mode. Receives one parameter: a boolean representing whether the user is now in fullscreen mode (if it is true, then yes).

Format:

    $('#diva-wrapper').diva({
        // ...
        onModeToggle: function (inFullscreen) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onViewToggle

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback for switching between grid and document view

Callback function, executed when the user enters or exits grid view. Receives one parameter: a boolean representing whether the user is now in grid view (if it is true, then yes).

Format:

    $('#diva-wrapper').diva({
        // ...
        onViewToggle: function (inGrid) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onJump

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for jumping to a specific page (using the gotoPage feature)

A callback function that will be executed each time the user attempts to go straight to a page using the "Go to page" box. Can be wrapped in an anonymous function that takes the desired page number (0-indexed) as the parameter (optional). Will only be used if [`settings.enableGotoPage`][17] is set to true.

Format:

    $('#diva-wrapper').diva({
        // ...
        onJump: function (pageIndex) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onPageLoad

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for loading pages

A callback function that will be executed any time a page is loaded (i.e. the page div is appended to the DOM). Takes three parameters: the page index (0-indexed), the page filename, and a string that can be used to select the page div using jQuery (`$(pageSelector)` where `pageSelector` is the name of the parameter).

Format:

    $('#diva-wrapper').diva({
        // ...
        onPageLoad: function (pageIndex, filename, pageSelector) {
            // Write your code here
        },
        // 
    });
    

[Back to settings list][3]

### onReady

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for initial load

Callback function, executed when (and only when) the initial load is complete. Takes the `settings` object as an optional parameter (passed by reference, so any changes made to this object will affect the document viewer's settings).

Format:

    $('#diva-wrapper').diva({
        // ...
        onReady: function (settings) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onScroll

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for scrolling

A callback function that will be executed whenever any vertical or horizontal scroll event is fired within the document viewer. Scroll events occur when the user scrolls through the documents by any method, including the page up/down keys (if [`settings.enableKeyScroll`][18] is enabled), the scrollbar, dragging the viewer pane, and the mousewheel; a scroll event is also fired after each zoom and when the user attempts to jump to a specific page. Note that this function will be executed for *every* scroll event, regardless of whether the user is scrolling up or down; if it is necessary to distinguish between the two, you can assign callback functions to [`settings.onScrollUp`][19] and [`settings.onScrollDown`][20] instead.

This callback takes one parameter: the current page number (0-indexed), after having scrolled. 

There are currently no callbacks for exclusively handling horizontal scrolling.

Format:

    $('#diva-wrapper').diva({
        // ...
        onScroll: function (newPageIndex) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onScrollDown

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for scrolling down, only

A callback function that is only executed when a user scrolls down. Takes the new page number (0-based indexing) as a parameter.

Format:

    $('#diva-wrapper').diva({
        // ...
        onScrollDown: function (newPageIndex) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onScrollUp

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for scrolling up only

A callback function that is only executed when a user scrolls up. Takes the new page number (0-based indexing) as a parameter.

Format:

    $('#diva-wrapper').diva({
        // ...
        onScrollUp: function (newPageIndex) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onZoom

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for zooming in general

A callback function that is executed whenever a zoom event is fired on the document viewer. Such an event will be fired whenever the user moves the zoom slider, double-clicks to zoom in or out, or pinch-zooms on a touch device. The new zoom level is passed as a parameter.

If you need to distinguish between zooming in and zooming out, you can make use of [`settings.onZoomIn`][21] and [`settings.onZoomOut`][22] instead.

Format:

    $('#diva-wrapper').diva({
        // ...
        onZoom: function (newZoomLevel) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### onZoomIn

*   **Mandatory:** No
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
    

[Back to settings list][3]

### onZoomOut

*   **Mandatory:** No
*   **Default value:** null
*   **Comment (in the code):** Callback function for zooming out only

A callback function that is executed when a user zooms out. The new zoom level is passed as a parameter.

Format:

    $('#diva-wrapper').diva({
        // ...
        onZoomOut: function (newZoomLevel) {
            // Write your code here
        },
        // ...
    });
    

[Back to settings list][3]

### pageLoadTimeout

*   **Mandatory:** No
*   **Default value:** 200
*   **Comment (in the code):** Number of milliseconds to wait before loading pages

The number of milliseconds to wait before loading a page after first determining that the page should be loaded. This timeout is useful in preventing unnecessary page loads, such as when a user is scrolling quickly through a document and doesn't wish to load all the intermediate pages that are being scrolled past.

A longer timeout results in fewer pages unnecessarily loaded, but can result in scrolling that feels less smooth and pages taking longer to load (from a user's point of view). A shorter timeout results in pages loading more immediately, but scrolling through the document can lead to many more images being downloaded than is necessary, and since the downloads are queued up, subsequent page loads can be significantly slower. The default value has been tested on faster connections and seems to be a good middle ground, but it may not be optimal for slower connections, or for particular documents; in that case, you may wish to play around with the value until you can find one that seems optimal.

[Back to settings list][3]

### pagesPerRow

*   **Mandatory:** No
*   **Default value:** 5
*   **Comment (in the code):** The default number of pages per row in grid view

The default number of pages to display per row in grid view. The width of each page is calculated based on this figure in conjunction with the width of the document viewer's outer panel.

[Back to settings list][3]

### rowLoadTimeout

*   **Mandatory:** No
*   **Default value:** 50
*   **Comment (in the code):** Number of milliseconds to wait before loading a row

Similar to [`settings.pageLoadTimeout`][23], but for each row in grid view.

[Back to settings list][3]

### throbberTimeout

*   **Mandatory:** No
*   **Default value:** 100
*   **Comment (in the code):** Number of milliseconds to wait before showing throbber

The number of milliseconds to wait for the AJAX request to be returned before showing a throbber (loading indicator icon) in the middle of the document viewer pane, as in the following screenshot:

![Screenshot][24]

This is useful if a user is on a slow network connection or if the divaserve script is slow to respond.

[Back to settings list][3]

### tileFadeSpeed

*   **Mandatory:** No
*   **Default value:** 0
*   **Comment (in the code):** The tile fade-in speed in ms (or "fast" or "slow"; 0 to disable)

Used in conjunction with the jQuery [`fadeIn()`][25] method. Sets the duration of the animation, in milliseconds. The strings 'fast' and 'slow' can also be used to indicate durations of 200 and 600 milliseconds, respectively. Setting this to 0 disables the feature. This feature is initially disabled to make tile loads appear faster.

[Back to settings list][3]

### tileHeight

*   **Mandatory:** No
*   **Default value:** 256
*   **Comment (in the code):** The height of each tile, in pixels; usually 256

The height of the tiles, in pixels (configured when processing the images into tiled images using either process.py or a custom script). Usually tiles are 256x256, but if you have nonstandard tile sizes then you can change this. 

[Back to settings list][3]

### tileWidth

*   **Mandatory:** No
*   **Default value:** 256
*   **Comment (in the code):** The width of each tile, in pixels; usually 256

The width of the tiles, in pixels. See [`settings.tileHeight`][26].

[Back to settings list][3]

### viewerHeightPadding

*   **Mandatory:** No
*   **Default value:** 15
*   **Comment (in the code):** Vertical padding when resizing the viewer, if enableAutoHeight is set

[Back to settings list][3]

### viewerWidthPadding

*   **Mandatory:** No
*   **Default value:** 30
*   **Comment (in the code):** Horizontal padding when resizing the viewer, if enableAutoHeight is set

[Back to settings list][3]

### viewportMargin

*   **Mandatory:** No
*   **Default value:** 200
*   **Comment (in the code):** Pretend tiles %2B/- 200px away from viewport are in

The distance beyond the edge of the viewport to be counted as "within for the viewport" when loading images. Increasing this value results in slightly smoother scrolling, but can increase the amount of data transferred unnecessarily (and thus result in image loading delays when scrolling through the document). The default value of 200 was chosen because it provided a good balance between smooth scrolling and preventing unnecessary data transfer.

[Back to settings list][3]

### zoomLevel

*   **Mandatory:** No
*   **Default value:** 2
*   **Comment (in the code):** The initial zoom level (used to store the current zoom level)

The initial zoom level. If the zoom slider has been enabled, then this is the value the zoom slider will show. If this value does not lie between [`settings.minZoomLevel`][27] and [`settings.maxZoomLevel`][16], then `settings.minZoomLevel` will be used for the initial zoom level.

[Back to settings list][3]

These are members of the `settings` object that can't be changed when initialising a viewer. They can, however, be changed in a callback function (i.e. [`settings.onReady`][28]) or from within a plugin.

### allTilesLoaded

*   **Initial value:** []
*   **Comment (in the code):** A boolean for each page, indicating if all tiles have been loaded

Used in [`loadPage`][9] for determining whether or not a page needs more tiles loaded.

[Back to settings list][29]

### averageHeights

*   **Initial value:** []
*   **Comment (in the code):** The average page height for each zoom level

Used for calculating the vertical padding (stored in [`settings.verticalPadding`][30] if adaptive padding is enabled (i.e., if [`settings.adaptivePadding`][11] is greater than 0). The vertical padding at a particular zoom level is then the product of the average height of each page at that zoom level and the adaptive padding.

If adaptive padding is disabled, this setting is not used.

[Back to settings list][29]

### averageWidths

*   **Initial value:** []
*   **Comment (in the code):** The average page width for each zoom level

Used for calculating the horizontal padding (stored in [`settings.horizontalPadding`][31] if adaptive padding is enabled. See [`settings.averageHeights`][32].

[Back to settings list][29]

### currentPageIndex

*   **Initial value:** 0
*   **Comment (in the code):** The current page in the viewport (center-most page)

This is used to store the number (with 0-based indexing) of the page considered the "current" page, so that it can be displayed to the user. If more than one page is visible at a given time, then the current page is determined according to the scroll direction; see [`setCurrentPage()`][9] for more information.

[Back to settings list][29]

### dimAfterZoom

*   **Initial value:** 0
*   **Comment (in the code):** Used for storing the item dimensions after zooming

[Back to settings list][29]

### firstPageLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The ID of the first page loaded (value set later)

[Back to settings list][29]

### firstRowLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The index of the first row loaded

[Back to settings list][29]

### gridPageWidth

*   **Initial value:** 0
*   **Comment (in the code):** Holds the max width of each row in grid view. Calculated in loadGrid()

[Back to settings list][29]

### hashParamSuffix

*   **Initial value:** ''
*   **Comment (in the code):** Used when there are multiple document viewers on a page

If there is only one document viewer on the page, this will be empty, and you can set the hash parameters for the document viewer in the standard way (e.g. with `#z=2&f=true`). However, if there is more than one document viewer, then it becomes necessary to use a suffix for each parameter for all but the first document viewer. In this case, the first diva.js instance created will have no suffix; the second will have a suffix of '2', and the third will have a suffix of '3', etc. To target only the second document viewer, you can set the hash parameters using, e.g., `#z2=2&f2=true`.

The generated link for each document viewer takes this into account, so there is no need to worry about this when using the [`getCurrentURL`][9] or [`getURLHash`][9] public methods (or the link icon).

[Back to settings list][29]

### heightAbovePages

*   **Initial value:** []
*   **Comment (in the code):** The height above each page at the current zoom level

Used when determining the amount to scroll when jumping to a page or changing the zoom level. Also used to determine the top offset when creating a page div (as they are absolutely-positioned). Consists of an array of `n` elements, where `n` is the number of pages in the document; each element is the height above the corresponding page.

[Back to settings list][29]

### horizontalOffset

*   **Initial value:** 0
*   **Comment (in the code):** Used in documentScroll for scrolling more precisely

[Back to settings list][29]

### horizontalPadding

*   **Initial value:** 0
*   **Comment (in the code):** Either the fixed padding or adaptive padding

See [`settings.fixedPadding`][2] and [`settings.adaptivePadding`][11] for details on how this is calculated.

[Back to settings list][29]

### ID

*   **Initial value:** null
*   **Comment (in the code):** The prefix of the IDs of the elements (usually 1-diva-)

This is used to accommodate multiple document viewers on a page. The first (or only) document viewer on the page will have a prefix of `1-diva`; subsequent document viewers will have prefixes of `2-diva`, `3-diva`, etc. This means that any element created in the DOM will look something like this (replacing 1 with the actual document viewer number):

    
    

This is to ensure that all the elements have unique IDs (as is required for the HTML to be valid), even if there are multiple instances of diva.js on the page.

See also [`settings.selector`][33].

[Back to settings list][29]

### innerSelector

*   **Initial value:** ''
*   **Comment (in the code):** settings.selector %2B 'inner', for selecting the .diva-inner element

Used with jQuery: `$(settings.innerSelector)`.

[Back to settings list][29]

### itemTitle

*   **Initial value:** ''
*   **Comment (in the code):** The title of the document

The title is determined from the name of the directory containing the images, with all dashes and underscores converted to spaces and title-case applied. For example, `some-folder` and `some_folder` would both become "Some Folder".

If [`settings.enableAutoTitle`][34] is enabled, then this title is shown on the page within a div with class `.diva-title`. To prevent it from showing up, simply set `settings.enableAutoTitle` to false.

[Back to settings list][29]

### lastPageLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The ID of the last page loaded (value set later)

[Back to settings list][29]

### lastRowLoaded

*   **Initial value:** -1
*   **Comment (in the code):** The index of the last row loaded

[Back to settings list][29]

### leftScrollSoFar

*   **Initial value:** 0
*   **Comment (in the code):** Current scroll from the left edge of the pane

[Back to settings list][29]

### maxWidths

*   **Initial value:** []
*   **Comment (in the code):** The width of the widest page for each zoom level

Used for determining the width of the `.diva-inner` element. At lower zoom levels, the widest page is usually less wide than the document viewer itself, in which case the width of the `.diva-inner` element will just be set to the width of the document viewer. Otherwise, the width of the widest page (plus the horizontal padding on either side, if any) will be the width of the inner element.

[Back to settings list][29]

### maxRatio

*   **Initial value:** 0
*   **Comment (in the code):** The max height/width ratio (for grid view)

This ratio is used only when [`settings.fixedHeightGrid`][35] is set to false; i.e., when all the pages are supposed to have the same width. In this case, the row height is calculated using this ratio (to accommodate the tallest page for a fixed page width).

[Back to settings list][29]

### minHeight

*   **Initial value:** 0
*   **Comment (in the code):** Minimum height of the .diva-outer element, as defined in the CSS

If the `.diva-outer` element has a `min-height` attribute (as defined in the stylesheet, or programmatically using Javascript prior to the instantiation of the document viewer) then `settings.minHeight` will be set to that. The height of the document viewer cannot be made any smaller than this when the window is resized.

[Back to settings list][29]

### minRatio

*   **Initial value:** 0
*   **Comment (in the code):** The minimum height/width ratio for a page

This ratio is used only when [`settings.fixedHeightGrid`][35] is set to true; i.e., when all the pages are supposed to have the same height in grid view. In this case, the row height is calculated using this ratio (to accommodate the widest page for a fixed page height).

[Back to settings list][29]

### minWidth

*   **Initial value:** 0
*   **Comment (in the code):** Minimum width of the .diva-outer element, as defined in the CSS

If the `.diva-outer` element has a `min-width` attribute (as defined in the stylesheet, or programmatically using Javascript prior to the instantiation of the document viewer) then `settings.minWidth` will be set to that. The width of the document viewer cannot be made any smaller than this when the window is resized.

[Back to settings list][29]

### mobileWebkit

*   **Initial value:** false
*   **Comment (in the code):** Checks if the user is on a touch device (iPad/iPod/iPhone/Android)

This setting is determined by checking if `window.orientation` is defined. If so, then the device is probably some sort of mobile or tablet device. The name `mobileWebkit` was chosen because all of the testing was done on iOS and Android, but this setting should cover those using other mobile/tablet devices as well.

[Back to settings list][29]

### numPages

*   **Initial value:** 0
*   **Comment (in the code):** Number of pages in the array

[Back to settings list][29]

### numRows

*   **Initial value:** 0
*   **Comment (in the code):** Number of rows

[Back to settings list][29]

### oldPagesPerRow

*   **Initial value:** 0
*   **Comment (in the code):** Holds the previous number of pages per row after it is changed

[Back to settings list][29]

### oldZoomLevel

*   **Initial value:** -1
*   **Comment (in the code):** Holds the previous zoom level after zooming in or out

[Back to settings list][29]

### orientationChange

*   **Initial value:** false
*   **Comment (in the code):** For handling device orientation changes for touch devices

[Back to settings list][29]

### originalHeight

*   **Initial value:** 0
*   **Comment (in the code):** Stores the original height of the .diva-outer element

Used when resizing the document viewer on non-mobile/tablet devices.

[Back to settings list][29]

### originalWidth

*   **Initial value:** 0
*   **Comment (in the code):** Stores the original width of the .diva-outer element

Used when resizing the document viewer on non-mobile/tablet devices.

[Back to settings list][29]

### outerSelector

*   **Initial value:** ''
*   **Comment (in the code):** settings.selector %2B 'outer', for selecting the .diva-outer element

Used with jQuery: `$(settings.outerSelector)`.

[Back to settings list][29]

### pages

*   **Initial value:** []
*   **Comment (in the code):** An array containing the data for all the pages

The format of this array is identical to the format of the `pgs` array returned in the JSON response by the divaserve script. The data for each page is stored in an object, and all the zoom-level-specific data is stored in the under the `d` key, with one object per zoom level. The [`getPageData()`][9] function is a shortcut for looking up an attribute in the `d` object of a given page at the current zoom level.

The format is given below (only the first page is shown, and only the data for the first two zoom levels):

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
    

[Back to settings list][29]

### pageLeftOffsets

*   **Initial value:** []
*   **Comment (in the code):** Offset from the left side of the pane to the edge of the page

Used for positioning pages (and tiles) in [`loadPage`][9], and for checking if a tile is horizontally in the viewport ([`isTileVisible`][9]).

[Back to settings list][29]

### pageTimeouts

*   **Initial value:** []
*   **Comment (in the code):** Stack to hold the loadPage timeouts

This is useful because there may be more than one page load timeout (set using `setTimeout`) at any given time, and all these timeout IDs need to be stored so that they can be cleared if it becomes necessary to stop loading a page (for instance, if the zoom level changes).

[Back to settings list][29]

### pageTools

*   **Initial value:** ''
*   **Comment (in the code):** The string for page tools

More specifically, this holds the HTML (as a string) of the `.diva-page-tools` div. If no plugins with a `handleClick()` method are enabled, then this will be an empty string. Otherwise, it will contain the HTML necessary to create an icon for that plugin.

For example, if exactly one plugin (called `info`) were enabled, then `settings.pageTools` would look like this:

    
        
    
    

The above would be appended to each page div, immediately before the first tile div.

[Back to settings list][29]

### panelHeight

*   **Initial value:** 0
*   **Comment (in the code):** Height of the document viewer pane

What exactly constitutes the "document viewer pane" is illustrated in the diagram below:

![Screenshot][36]

In fullscreen mode, this is the entire screen, minus the vertical scrollbar on the right.

The height and width of this pane are stored as a means of determining whether or not certain pages should be loaded.

[Back to settings list][29]

### panelWidth

*   **Initial value:** 0
*   **Comment (in the code):** Width of the document viewer pane

See [`settings.panelHeight`][37].

[Back to settings list][29]

### plugins

*   **Initial value:** []
*   **Comment (in the code):** Filled with the enabled plugins from window.divaPlugins

[Back to settings list][29]

### previousTopScroll

*   **Initial value:** 0
*   **Comment (in the code):** Used to determine vertical scroll direction

[Back to settings list][29]

### preZoomOffset

*   **Initial value:** null
*   **Comment (in the code):** Holds the offset prior to zooming when double-clicking

[Back to settings list][29]

### realMaxZoom

*   **Initial value:** -1
*   **Comment (in the code):** To hold the true max zoom level of the document (needed for calculations)

This is assigned the value of `max_zoom` as returned by the divaserve script. This is necessary in cases where [`settings.maxZoomLevel`][16] is set to something less than the true maximum zoom level of the document. In that case, the user should be limited to the maximum zoom level specified by the site administrator, but the true maximum zoom level of the document is still needed for calculating the zoom level to pass to IIPImage for each individual image.

[Back to settings list][29]

### resizeTimer

*   **Initial value:** -1
*   **Comment (in the code):** Holds the ID of the timeout used when resizing the window (for clearing)

[Back to settings list][29]

### rowHeight

*   **Initial value:** 0
*   **Comment (in the code):** Holds the max height of each row in grid view. Calculated in loadGrid()

[Back to settings list][29]

### scaleWait

*   **Initial value:** false
*   **Comment (in the code):** For preventing double-zoom on touch devices (iPad, etc)

[Back to settings list][29]

### selector

*   **Initial value:** ''
*   **Comment (in the code):** Uses the generated ID prefix to easily select elements

For example, to select an element with ID `1-diva-foo`, and given that there is only one document viewer on the page, one would do `$(settings.selector %2B
'foo')`.

See [`settings.ID`][38].

[Back to settings list][29]

### singleClick

*   **Initial value:** false
*   **Comment (in the code):** Used for catching ctrl%2Bdouble-click events in Firefox in Mac OS

This is a workaround to get control%2Bdouble-click events to work in Firefox on Macs. More information about the issue can be found in the issue tracker: [Ctrl %2B zooming doesn't work in Firefox on Mac][39]

[Back to settings list][29]

### scrollbarWidth

*   **Initial value:** 0
*   **Comment (in the code):** Set to the actual scrollbar width in init()

[Back to settings list][29]

### throbberTimeoutID

*   **Initial value:** -1
*   **Comment (in the code):** Holds the ID of the throbber loading timeout

Used to clear the timeout (with `clearTimeout()`) if the request completes before the timeout ends. See also [`settings.throbberTimeout`][40].

[Back to settings list][29]

### toolbar

*   **Initial value:** null
*   **Comment (in the code):** Holds an object with some toolbar-related functions

[Back to settings list][29]

### topScrollSoFar

*   **Initial value:** 0
*   **Comment (in the code):** Holds the number of pixels of vertical scroll

[Back to settings list][29]

### totalHeights

*   **Initial value:** []
*   **Comment (in the code):** The total height of all pages (stacked together) for each zoom level

This is set to the value returned as `t_hei` in the JSON response from the divaserve script, so it does not include vertical padding.

[Back to settings list][29]

### totalHeight

*   **Initial value:** 0
*   **Comment (in the code):** The total height for the current zoom level (including padding)

[Back to settings list][29]

### verticalOffset

*   **Initial value:** 0
*   **Comment (in the code):** See horizontalOffset

[`settings.horizontalOffset`][41]

[Back to settings list][29]

### verticalPadding

*   **Initial value:** 0
*   **Comment (in the code):** Either the fixed padding or adaptive padding

See [`settings.fixedPadding`][2] and [`settings.adaptivePadding`][11] for details on how this is calculated.

[Back to settings list][29]

### viewerXOffset

*   **Initial value:** 0
*   **Comment (in the code):** Distance between left edge of viewer and document left edge

Used for determining the selected page when double-clicking in grid view. See [`handleGridDoubleClick`][9].

[Back to settings list][29]

### viewerYOffset

*   **Initial value:** 0
*   **Comment (in the code):** Like viewerXOffset but for the top edges

See [`settings.viewerXOffset`][42].

[Back to settings list][29]

* * *

 [1]: http://ddmal.music.mcgill.ca#other-settings
 [2]: http://ddmal.music.mcgill.ca#fixedPadding
 [3]: http://ddmal.music.mcgill.ca#other-settings-list
 [4]: http://ddmal.music.mcgill.ca#getItemTitle
 [5]: http://ddmal.music.mcgill.ca/using/plugins/#the-canvas-plugin
 [6]: http://ddmal.music.mcgill.ca/customising/configuring-plugins
 [7]: http://ddmal.music.mcgill.ca/using/plugin/#the-download-plugin
 [8]: http://ddmal.music.mcgill.ca#js-hash-parameters
 [9]: http://ddmal.music.mcgill.ca#MONKEY
 [10]: http://ddmal.music.mcgill.ca/diva/static/img/docs/jumping-to-a-page.png
 [11]: http://ddmal.music.mcgill.ca#adaptivePadding
 [12]: http://ddmal.music.mcgill.ca/diva/static/img/docs/fixed-width-grid.png
 [13]: http://ddmal.music.mcgill.ca/diva/static/img/docs/fixed-height-grid.png
 [14]: http://ddmal.music.mcgill.ca#enableFilename
 [15]: http://ddmal.music.mcgill.ca#minPagesPerRow
 [16]: http://ddmal.music.mcgill.ca#maxZoomLevel
 [17]: http://ddmal.music.mcgill.ca#enableGotoPage
 [18]: http://ddmal.music.mcgill.ca#enableKeyScroll
 [19]: http://ddmal.music.mcgill.ca#onScrollUp
 [20]: http://ddmal.music.mcgill.ca#onScrollDown
 [21]: http://ddmal.music.mcgill.ca#onZoomIn
 [22]: http://ddmal.music.mcgill.ca#onZoomOut
 [23]: http://ddmal.music.mcgill.ca#pageLoadTimeout
 [24]: http://ddmal.music.mcgill.ca/diva/static/img/docs/throbber.png
 [25]: http://api.jquery.com/fadein/
 [26]: http://ddmal.music.mcgill.ca#tileHeight
 [27]: http://ddmal.music.mcgill.ca#minZoomLevel
 [28]: http://ddmal.music.mcgill.ca#onReady
 [29]: http://ddmal.music.mcgill.ca#user-configurable-settings-list
 [30]: http://ddmal.music.mcgill.ca#verticalPadding
 [31]: http://ddmal.music.mcgill.ca#horizontalPadding
 [32]: http://ddmal.music.mcgill.ca#averageHeights
 [33]: http://ddmal.music.mcgill.ca#selector
 [34]: http://ddmal.music.mcgill.ca#enableAutoTitle
 [35]: http://ddmal.music.mcgill.ca#fixedHeightGrid
 [36]: http://ddmal.music.mcgill.ca/diva/static/img/docs/document-viewer-pane.png
 [37]: http://ddmal.music.mcgill.ca#panelHeight
 [38]: http://ddmal.music.mcgill.ca#ID
 [39]: https://github.com/DDMAL/diva.js/issues/19
 [40]: http://ddmal.music.mcgill.ca#throbberTimeout
 [41]: http://ddmal.music.mcgill.ca#horizontalOffset
 [42]: http://ddmal.music.mcgill.ca#viewerXOffset