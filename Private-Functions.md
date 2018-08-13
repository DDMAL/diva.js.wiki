> ** Note: The documentation on this page is almost entirely legacy. It was last updated for Diva 4.1.0 **

> Starting in Diva 5.0, private functions have been spread across multiple files and objects. In addition, a lot of those methods have been changed or removed in the great refactoring that happened between version 4 and 5.

> With Diva 6.0's rewrite to ES6 classes, these methods were again changed or deprecated, and exist across multiple classes.

These functions are all local to the `Diva` function (which behaves like a
class that can be instantiated). In other words, although they can be accessed
_within_ the main diva.js code (within the outer `Diva` function), they cannot
be accessed from outside it. For the list of functions that _can_ be accessed
from outside the `Diva` function, see the [[Public Methods]] page.

---
##### Contents

* [addPageToQueue](#addpagetoqueue)
* [adjustFullscreenDims](#adjustfullscreendims)
* [adjustMobileWebkitDims](#adjustmobilewebkitdims)
* [adjustPages](#adjustpages)
* [adjustRows](#adjustrows)
* [attemptPageHide](#attemptpagehide)
* [attemptPageShow](#attemptpageshow)
* [attemptRowHide](#attemptrowhide)
* [attemptRowShow](#attemptrowshow)
* [bindMobileEvents](#bindmobileevents)
* [bindMouseEvents](#bindmouseevents)
* [calculatePageOffsets](#calculatepageoffsets)
* [changeView](#changeview)
* [checkLoaded](#checkloaded)
* [clearViewer](#clearviewer)
* [createToolbar](#createtoolbar)
* [deletePage](#deletepage)
* [deleteRow](#deleterow)
* [distance](#distance)
* [getCurrentURL](#getcurrenturl)
* [getCurrentXOffset](#getcurrentxoffset)
* [getCurrentYOffset](#getcurrentyoffset)
* [getPageData](#getpagedata)
* [getPageIndex](#getpageindex)
* [getState](#getstate)
* [getURLHash](#geturlhash)
* [getValidPagesPerRow](#getvalidpagesperrow)
* [getValidZoomLevel](#getvalidzoomlevel)
* [getXOffset](#getxoffset)
* [getYOffset](#getyoffset)
* [gotoPage](#gotopage)
* [gotoPageTop](#gotopagetop)
* [gotoRow](#gotorow)
* [gridScroll](#gridscroll)
* [handleDocumentDoubleClick](#handledocumentdoubleclick)
* [scrollFunction](#scrollfunction)
* [handleEvents](#handleevents)
* [handleGrid](#handlegrid)
* [handleGridScroll](#handlegridscroll)
* [handleGridDoubleClick](#handlegriddoubleclick)
* [handleModeChange](#handlemodechange)
* [handlePinchZoom](#handlepinchzoom)
* [handleViewChange](#handleviewchange)
* [handleZoom](#handlezoom)
* [hideThrobber](#hidethrobber)
* [isHorizontallyInViewport](#ishorizontallyinviewport)
* [isVerticallyInViewport](#isverticallyinviewport)
* [init](#init)
* [initPlugins](#initplugins)
* [isPageLoaded](#ispageloaded)
* [isPageValid](#ispagevalid)
* [isPageVisible](#ispagevisible)
* [isRowLoaded](#isrowloaded)
* [isRowValid](#isrowvalid)
* [isRowVisible](#isrowvisible)
* [isTileLoaded](#istileloaded)
* [isTileVisible](#istilevisible)
* [loadDocument](#loaddocument)
* [loadGrid](#loadgrid)
* [loadPage](#loadpage)
* [loadRow](#loadrow)
* [loadViewer](#loadviewer)
* [pageAboveViewport](#pageaboveviewport)
* [pageAfterViewport](#pageafterviewport)
* [pageLeftOfViewport](#pageleftofviewport)
* [pageRightOfViewport](#pagerightofviewport)
* [pageBeforeViewport](#pagebeforeviewport)
* [pageBelowViewport](#pagebelowviewport)
* [parseManifest](#parsemanifest)
* [parseImageInfo](#parseimageinfo)
* [parseObjectData](#parseobjectdata)
* [rowAboveViewport](#rowaboveviewport)
* [rowBelowViewport](#rowbelowviewport)
* [setCurrentPage](#setcurrentpage)
* [setCurrentRow](#setcurrentrow)
* [setupViewer](#setupviewer)
* [switchViewState](#switchviewstate)
* [toggleFullscreen](#togglefullscreen)
* [toggleOrientation](#toggleorientation)
* [updatePanelSize](#updatepanelsize)
* [updateViewMenu](#updateviewmenu)

---

### addPageToQueue

* **Parameters**: 5
    * **rowIndex**: the index of the row the page is in
    * **pageIndex**: the index of the page
    * **imageURL**: the full URL of the image at the specified dimensions,
      converted to JPEG
    * **pageWidth**: the desired width of the image
    * **pageHeight**: the desired height of the image
* **Return type**: none
* **Called by**: [`loadRow()`](#loadrow)

Used to prevent page images in grid view from being loaded unnecessarily. A
short delay is introduced between initially identifying a row that needs to be
loaded and actually loading the pages in that row (after checking that the row
still needs to be loaded). The duration of the delay is controlled by
[[`rowLoadTimeout`|Settings#rowloadtimeout]].

The ID of the timeout (as returned by `setTimeout`) is added to the
pageTimeouts array to ensure that the loading is halted
if the user leaves grid view.

### adjustFullscreenDims

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents) (within the event handler
  for the `resize` event on the window, when in fullscreen mode)

Updates [[`panelHeight`|Settings#panelHeight]] and [[`panelWidth`|Settings#panelWidth]]
depending on the height and width (minus the scrollbar) of the window, when the
user is in fullscreen mode.

### adjustMobileWebkitDims

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents) (within the event handler
  for the `orientationchange` event on the body),
  [`setupViewer()`](#setupviewer) (in the `success` callback function)

Changes the dimensions of the document viewer pane based on the dimensions of
the window for mobile devices. This adjustment is performed following the
initial load, and again whenever the orientation of the device is changed.

To disable this automatic resizing for either width or height, set
[[`enableAutoHeight`|Settings#enableAutoHeight]] or [[`enableAutoWidth`|Settings#enableAutoWidth]]
to false, respectively.

### adjustPages

* **Parameters**: 1
    * **direction**: the direction in which we are scrolling (positive for
      downward scroll, negative for upward scroll)
* **Return type**: none
* **Called by**: [`handleEvents`](#handleevents)

Takes care of showing and hiding the necessary pages when a user scrolls
throught the document by calling [`attemptPageHide()`](#attemptpagehide) and
[`attemptPageShow()`](#attemptpageshow) as necessary.

### adjustRows

* **Parameters**: 1
    * **direction**: the direction in which we are scrolling (positive for
      downward scroll, negative for upward scroll)
* **Return type**: boolean
* **Called by**: [`handleEvents()`](#handleevents)

Like [`adjustPages()`](#adjustpages) but for rows.

### attemptPageHide

* **Parameters**: 2
    * **pageIndex**: the index of the initial page we want to hide
    * **direction**: the direction in which we are scrolling (positive for
      downward scroll, negative for upward scroll
* **Return type**: none
* **Called by**: [`attemptPageHide()`](#attemptpagehide) (recursive),
  [`adjustPages()`](#adjustpages)

Recursively attempts to hide the next page that is present in the DOM but is
not within the viewport, based on the direction of scroll.

### attemptPageShow

* **Parameters**: 2
    * **pageIndex**: the index of the initial page we want to show
    * **direction**: the direction in which we are scrolling (positive for
      downward scroll, negative for upward scroll
* **Return type**: none
* **Called by**: [`attemptPageShow()`](#attemptpageshow) (recursive),
  [`adjustPages()`](#adjustpages)

Recursively attempts to load the next page that hasn't yet been loaded, based
on the direction of scroll. Once it hits a page that is beyond the viewport in
the wrong direction (meaning that no subsequent pages could be within the
viewport), it stops.

### attemptRowHide

* **Parameters**: 2
    * **rowIndex**: the index of the initial row we want to hide
    * **direction**: the direction in which we are scrolling (positive for
      downward scroll, negative for upward scroll
* **Return type**: none
* **Called by**: [`attemptRowHide()`](#attemptrowhide) (recursive),
  [`adjustRows()`](#adjustrows)

Like [`attemptPageHide`](#attemptpagehide) but for rows.


### attemptRowShow

* **Parameters**: 2
    * **rowIndex**: the index of the initial row we want to show
    * **direction**: the direction in which we are scrolling (positive for
      downward scroll, negative for upward scroll
* **Return type**: none
* **Called by**: [`attemptRowShow()`](#attemptrowshow) (recursive),
  [`adjustRows()`](#adjustrows)

Like [`attemptPageShow`](#attemptpageshow) but for rows.

### bindMobileEvents

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents`](#handleevents)

Binds touch (pinch-zoom, double tap) and orientation change events.

### bindMouseEvents

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents`](#handleevents)

Binds mouse events (drag scroll using jQuery dragscrollable plugin, double-click zooming).

### calculatePageOffsets

* **Parameters**: 2
    * **widthToSet**: the index of the initial row we want to show
    * **heightToSet**: the direction in which we are scrolling (positive for
      downward scroll, negative for upward scroll
* **Return type**: none
* **Called by**: [`loadDocument`](#loaddocument)

Calculates [[`pageLeftOffsets` and `pageTopOffsets`|Settings#pageleftoffsets]] for document view and book layout view. Deals with excluding pages flagged as `viewingHint: non-paged` within a IIIF manifest from within book view.

### changeView

Called when the change view icon is clicked. Changes the document viewer to the specified view, preserving the center of the viewport and the current page.

* **Parameters**: 1
    * **destinationView**: {String} 'document', 'book', or 'grid'.
* **Return type**: {boolean} `false` if invalid destinationView, `true` if successful
* **Called by**: [[`this.changeView`|Public Functions#changeview]], [`createToolbar`](#createtoolbar), [`enterGridView`](#entergridview)

### checkLoaded

* **Parameters**: 0
* **Return type**: none
* **Called by**: [[`getNumberOfPages`|Public Methods#getnumberofpages]], [[`getPageDimensionsAtZoomLevel`|Public Methods#getpagedimensionsatzoomlevel]]

Checks [[`loaded`|Settings#loaded]] to make sure that no functions that shouldn't (i.e. ones that depend on the JSON data or DOM elements) execute before the viewer has finished initialization.

### clearViewer

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`loadDocument()`](#loaddocument), [`loadGrid()`](#loadgrid)

This function needs to be called every time the viewer is reloaded, to ensure
that certain settings are reset, that the viewer is emptied, and that all the
timeouts are cleared.

### createToolbar

* **Parameters**: 0
* **Return type**: object
* **Called by**: [`setupViewer()`](#setupviewer) (within the `success` callback
  function)

Creates and inserts the HTML needed for the toolbar into the document, and
binds any necessary event handlers. Returns an object containing various
functions related to the toolbar, which is then saved as
[[`toolbar`|Settings#toolbar]] within `setupViewer()`. These functions can be
accessed from the `settings.toolbar` object. For example, to update the current
page label in the toolbar:

```javascript
settings.toolbar.updateCurrentPage();
```

### deletePage

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to delete
* **Return type**: none
* **Called by**: [`attemptPageHide()`](#attemptpagehide)

Deletes the div for a page from the DOM. The page container is removed using vanilla Javascript's `removeChild()` method (previously using `jQuery.remove()`).

### deleteRow

* **Parameters**: 1
  * **rowIndex**: the index of the row we want to delete
* **Return type**: boolean
* **Called by**: [`attemptRowHide()`](#attemptrowhide)

Deletes a row from the DOM.

### distance

* **Parameters**: 4
  * **x2**: The corresponding coordinate in (x1, y1) (x2, y2)
  * **x1**: The corresponding coordinate in (x1, y1) (x2, y2)
  * **y2**: The corresponding coordinate in (x1, y1) (x2, y2)
  * **y1**: The corresponding coordinate in (x1, y1) (x2, y2)
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents)

This calculates the linear distance between two points using the Pythagorean theorem. Used to calculate the distance between two fingers for [`handlePinchZoom`](#handlepinchzoom).

### getCurrentURL

* **Parameters**: 0
* **Return type**: string
* **Called by**: [`createToolbar()`](#createtoolbar) (in the event handler for
  the link icon), [[`getCurrentURL()`|Public Methods#getcurrenturl]]

Returns the full URL (including the `http://`) to the current state of the
document viewer, with the state encoded in the hash (see
[`getURLHash()`](#geturlhash)). This URL is what is shown when the link icon is
clicked.

### getCurrentXOffset

* **Parameters**: 0
* **Return type**: integer
* **Called by**: [`getState()`](#getstate), [`gotoPageTop`](#gotopagetop), [`handleModeChange`](#handlemodechange), [`toggleOrientation`](#toggleorientation), [`handleZoom`](#handlezoom)

Returns the amount of horizontal scroll between the centre of the diva-outer element and
the left of the current page.

Used for more precise horizontal scrolling in document view.

### getCurrentYOffset

* **Parameters**: 0
* **Return type**: integer
* **Called by**: [`getState()`](#getstate), [`gotoPageTop`](#gotopagetop), [`handleModeChange`](#handlemodechange), [`toggleOrientation`](#toggleorientation), [`handleZoom`](#handlezoom), [`setupViewer`](#setupviewer)

Returns the amount of vertical scroll between the centre of the diva-outer element and
the top of the current page.

Used for more precise vertical scrolling in document view.

### getPageData

* **Parameters**: 2
    * **pageIndex**: the index of the page to get data about
    * **attribute**: the name of the attribute, as returned by the JSON
      [[`objectData`|Settings#objectdata]]. Limited to the attributes that depend on the current zoom level
      [[`settings.zoomLevel`|Settings#zoomlevel]]: `c` (number of columns), `r` (number
      of rows), `h` (height), `w` (width).
* **Return type**: integer of float (depending on the requested attribute, and
  which script is used)
* **Called by**: [`isPageVisible()`](#ispagevisible),
  [`loadPage()`](#loadpage), [`pageAboveViewport()`](#pageaboveviewport),
  [`loadoadRow()`](#loadrow), [`setCurrentPage()`](#setcurrentpage),
  [`loadDocument()`](#loaddocument),
  [`handleModeChange()`](#handlemodechange)

A shortcut for accessing `settings.pages[pageIndex]['d'][settings.zoomLevel][attribute]`.

### getPageIndex

* **Parameters**: 1
    * **filename**: the filename corresponding to the page whose index we need
      (e.g. `bm_001.tif`)
* **Return type**: integer
* **Called by**: [`setupViewer()`](#setupviewer),
  [[`gotoPageByName()`|Public Methods#gotopagebyname]],
  [[`setState`|Public Methods#setState]]

Returns the index of the page whose filename is equal to the filename
parameter. If no page is found, -1 is returned.

### getState

* **Parameters**: 0
* **Return type**: object
* **Called by**: [`getURLHash()`](#geturlhash),
  [[`getState()`|Public Methods#getstate]]

Returns an object indicating the state of the document viewer. This is used
primarily for building the URL hash (shown when clicking the link icon). The
state object returned by this function (via [[`getState()`|Public Methods#getstate]] can be
passed to [[`setState()`|Public Methods#setstate]] for another diva.js instance in
order to synchronise two viewers.

The "state" object has the following key-value pairs:

* `f`: true or false (whether or not it's in fullscreen mode)
* `g`: true or false (whether or not it's in grid view)
* `z`: current zoom level (e.g., 2)
* `n`: current number of pages  per row (e.g., 5)
* `i`: if [[`enableFilename`|Settings#enableFilename]] is set, the filename of the
  current page; otherwise, false
* `p`: if [[`enableFilename`|Settings#enableFilename]] is false, the number (1-indexed)
  of the current page; otherwise, false
* `y`: if not in grid view, the vertical offset from the current page (see
  [`getYOffset`](#getyoffset)); otherwise, false
* `x`: if not in grid view, the horizontal offset from the current page (see
  [`getXOffset`](#getxoffset)); otherwise, false
* `h`: if not in fullscreen mode, the height of the viewer; else, false
* `w`: if not in fullscreen mode, the width of the viewer; else, false

### getURLHash

* **Parameters**: 0
* **Return type**: string
* **Called by**: [`getCurrentURL()`](#getcurrenturl),
  [`getURLHash()`|Public Methods#geturlhash]

Builds the URL hash (looks something like `#foo=bar&something=1`) based on the
state object returned by [`getState()`](#getstate). Only attributes of the
state that are not explicitly set to `false` are included.

### getValidPagesPerRow

* **Parameter**: 1
    * **pagesPerRow**: a zoom level that may or may not be valid
* **Return type**: integer
* **Called by**: [`loadGrid()`](#loadgrid),
  [`handleGrid()`](#handlegrid)

If the argument is a valid number of pages per row, then it returns that value;
otherwise, it returns [[`maxPagesPerRow`|Settings#maxPagesPerRow]].

### getValidZoomLevel

* **Parameter**: 1
    * **zoomLevel**: a zoom level that may or may not be valid
* **Return type**: integer
* **Called by**: [`loadDocument()`](#loaddocument),
  [`handleZoom()`](#handlezoom)

If the argument is a valid zoom level, then it returns that zoom level;
otherwise, it returns [[`minZoomLevel`|Settings#minZoomLevel]].

### getXOffset

* **Parameters**: 2
    * **pageIndex**: (optional) the page from which to get offset information (defaults to current page)
    * **anchor**: (optional) "left", "right", or "center"(default)
* **Return type**: integer
* **Called by**: [`getState()`](#getstate), [`gotoPageTop`](#gotopagetop), [`handleModeChange`](#handlemodechange), [`toggleOrientation`](#toggleorientation), [`handleZoom`](#handlezoom)

Returns the offset necessary to get the (anchor) edge/part of the page aligned with the (anchor) edge/part of the diva-outer element. Will default to aligning the horizontal center.

Used to align pages as desired.

### getYOffset

* **Parameters**: 2
    * **pageIndex**: (optional) the page from which to get offset information (defaults to current page)
    * **anchor**: (optional) "center", "centre", "bottom", or "top"(default)
* **Return type**: integer
* **Called by**: [`getState()`](#getstate), [`gotoPageTop`](#gotopagetop), [`handleModeChange`](#handlemodechange), [`toggleOrientation`](#toggleorientation), [`handleZoom`](#handlezoom), [`setupViewer`](#setupviewer)

Returns the offset necessary to get the (anchor) edge/part of the page aligned with the (anchor) edge/part of the diva-outer element. Will default to aligning the top.

Used to align pages as desired.

### gotoPage

* **Parameters**: 3
    * **pageIndex**: the index of the page we wish to jump to
    * **verticalOffset**: the amount of vertical scroll, in pixels, from the
      top of the page to the location we wish to jump to
    * **horizontalOffset**: the amount of horizontal scroll, in pixels, from the
      horizontal centre of the page to the location we wish to jump to
* **Return type**: none
* **Called by**: [`loadDocument()`](#loadDocument),
  [`createToolbar`](#createtoolbar) (in the submit handler for the "Go to page"
  form, if we're in document view), [[`gotoPage()`|Public Methods#gotopage]],
  [[`gotoPageByName()`|Public Methods#gotopagebyname]]

Jumps to the location specified by the vertical and horizontal offsets relative
to the desired page. Sets [[`currentPageIndex`|Settings#currentPageIndex]] to the index
of this page.

### gotoPageTop

* **Parameters**: 1
    * **pageIndex**: the index of the page we wish to jump to
* **Return type**: none
* **Called by**: [`createToolbar()`](#createtoolbar), [[`gotoPageByNumber`|Public Methods#gotopagebynumber]], [[`gotoPageByIndex`|Public Methods#gotopagebyindex]], [[`gotoPageByName`|Public Methods#gotopagebyname]]

Jumps to the top of the desired page. Supplies [`getYOffset`](#getyoffset) with `false` for the `currentPosition` argument, meaning that it returns half of the height of the viewport as the offset, effectively translating the page to the top of the viewport. Sets [[`currentPageIndex`|Settings#currentPageIndex]] to the index of this page.

### gotoRow

* **Parameters**: 1
    * **rowIndex**: the index of the row we wish to jump to
* **Return type**: none
* **Called by**: [`gridScroll()`](#gridscroll),
  [`createToolbar()`](#createtoolbar) (in the submit handler for the "Go to
  page" form, if we're in grid view)

Jumps to the specified row. At this time, it is not possible to specify a
particular location relative to a row. Sets
[[`currentRowIndex`|Settings#currentRowIndex]] to the index of this row.

### gridScroll

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`loadGrid()`](#loadgrid)

Helper function to scroll to the correct row after loading the viewer in grid view. After the initial load, the page to scroll to is determined by first by the [[`p` or `i` hash parameter|Public Methods#getstate]], and if that isn't specified or is invalid, by [[`goDirectlyTo`|Settings#godirectlyto]]. In all cases, the viewer will attempt to preserve the page that was last being viewed.

### handleDocumentDoubleClick

* **Parameters**: 1
    * **event**: the jQuery event object for the double-click event
* **Return type**: none
* **Called by**: [`bindMouseEvents()`](#bindmouseevents)

Handles double-click and double-tap events in document view. This results in zooming in (no control key) or out (control key pressed).

### scrollFunction

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents) (in the event handler for
  scrolling within the `.diva-outer` element; only triggered when in document
  view)

Called any time the user scrolls while in document view. Updates
[[`previousTopScroll`|Settings#previousTopScroll]], [[`previousLeftScroll`|Settings#previousLeftScroll] and calls [`adjustPages()`](#adjustpages).

### handleEvents

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`init()`](#init)

Binds most of the event handlers needed for the document viewer, including mouse cursor changes, double-click and double-tap zoom (in `bindMouseEvents`), scrolling updating, mobile events (orientation change, single-touch scroll, tapping and pinching), keyboard scrolling, and window resizing. The rest can be found in [`createToolbar()`](#createtoolbar).

### handleGrid

* **Parameters**: 1
    * **newValue**: the desired number of pages per row
* **Return type**: boolean
* **Called by**: [`createToolbar()`](#createtoolbar) (within the `slide` and
  `change` event handlers for the zoom slider and the `click` event handlers for the zoom buttons)

Called when we're already in grid view and we need to change the number of
pages per row.

Takes care of validating the desired number of pages per row, updating [[`pagesPerRow`|Settings#pagesperrow]], updating the zoom slider, and loading the grid with the desired number of pages per row.

If the desired number of pages per row is invalid, this function returns
`false`; otherwise, it returns `true`.

### handleGridScroll

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents) (in the event handler for
  scrolling within the `.diva-outer` element; only triggered when in grid
  view)

Called any time the user scrolls while in grid view. Updates
[[`topScrollSoFar`|Settings#topScrollSoFar]] and
[[`previousTopScroll`|Settings#previousTopScroll]], and calls
[`adjustRows()`](#adjustrows).

### handleGridDoubleClick

* **Parameters**: 1
  * **event**: jQuery object for the click event
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents) (in `bindMouseEvents()` and `bindDoubleTap()`)

Called after double-clicking on a page in Grid view. Sets [[`goDirectlyTo`|Settings#godirectlyto]] to the page clicked so that it is scrolled to upon switching to document view, and calls [`handleViewChange()`](#handleviewchange) to switch into Document view.

### handleModeChange

* **Parameters**: 1
    * **changeView**: a boolean indicating whether or not we also need to
      change the view (between grid and document)
* **Return type**: none
* **Called by**: [`setupViewer()`](#setupviewer), [[`setState()`|Public Functions#setstate]], [`toggleFullscreen`](#togglefullscreen)

Called whenever we need to enter or exit fullscreen mode (after
[[`inFullscreen`|Settings#infullscreen]] has been updated to the desired value). This
takes care of saving some offsets required to scroll to the same place after
changing the mode, updating the toolbar, resetting the dimensions, changing the
view if necessary (depending on the `changeView` parameter) and executing the
[[`onModeToggle`|Settings#onmodetoggle]] callback.

### handlePinchZoom

* **Parameters**: 2
    * **zoomDelta**: the change in distance between the two fingers performing the gesture (calculated in [`handleEvents()`](#handleevents))
    * **event**: the jQuery event object for the pinch-zoom (`touchmove`)
      event
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents)

Handles pinch-zooming on mobile devices. If the gesture appears to be a zoom-in
event, a zoom-in level will be triggered; if it appears to be a zoom-out event,
a zoom-out event will be triggered (for a difference of one zoom level). If the
user is initially in grid mode, a pinch-zoom event will cause the viewer to
enter document view.

### handleViewChange

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleModeChange()`](#handlemodechange),
  [`handleGridDoubleClick()`](#handlegriddoubleclick),
  [`handleEvents()`](#handleevents), [[`setState()`|Public Methods#setstate]]

Called whenever we need to switch between grid and document view (after [[`inGrid`|Settings#inGrid]] has been updated to the desired value).
This takes care of updating the slider and icon in the toolbar, loading the
viewer, and executing the [[`onViewToggle`|Settings#onviewtoggle]] callback.

### handleZoom

* **Parameters**: 1
    * **zoomLevel**: the desired zoom level
* **Return type**: boolean
* **Called by**: [`handleDocumentDoubleClick()`](#handledocumentdoubleclick),
  [`handlePinchZoom()`](#handlepinchzoom), [`createToolbar()`](#createtoolbar)
  (within the `slide` and `change` event handlers for the zoom slider),
  [[`setZoomLevel()`|Public Methods#setzoomlevel]]

Called when we're already in document view and we need to change the zoom
level.

Takes care of validating the desired zoom level, updating
[[`oldZoomLevel`|Settings#oldzoomlevel]] and [[`zoomLevel`|Settings#zoomlevel]]
updating the slider, and loading the document at the desired zoom level.

If the desired zoom level is invalid, this function returns `false`; otherwise,
it returns `true`.

### hideThrobber

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`setupViewer`](#setupviewer) (in the `error` and `success`
  callback functions)

Hides the throbber (loading indicator icon), which is first created at the
beginning of `setupViewer` and is only shown if the initial asynchronous
request takes longer than the number of milliseconds defined by [[`throbberTimeout|Settings#throbbertimeout]].

### isHorizontallyInViewport

* **Parameters**: 2
    * **left**: the distance between the left edge of the inner panel
      ([[`div.diva-inner`|Settings#innerselector]]) and the left edge of the tile in question
    * **right**: the distance between the left edge of the inner panel and the
      right edge of the tile in question
* **Return type**: boolean
* **Called by**: [`isTileVisible()`](#istilevisible), [`isPageVisible()`](#ispagevisible), [[`inViewport`|Public Methods#inviewport]]

Checks if the tile whose left and right edge coordinates are given is
horizontally within the viewport (the document viewer panel) or not.

### isVerticallyInViewport

* **Parameters**: 2
    * **top**: the distance between the top edge of the inner panel
      ([[`div.diva-inner`|Settings#innerselector]]) and the top edge of the tile in question
    * **bottom**: the distance between the top edge of the inner panel and the
      bottom edge of the tile in question
* **Return type**: boolean
* **Called by**: [`isTileVisible()`](#istilevisible), [`isPageVisible()`](#ispagevisible), [[`inViewport`|Public Methods#inviewport]]

Checks if the tile whose top and bottom edge coordinates are given is
vertically within the viewport (the document viewer panel) or not.

### init

* **Parameters**: 0
* **Return type**: none
* **Called by**: the body of the `Diva` function (immediately upon
  instantiation of the object)

Stores and calculates some initial values, creates some wrapper elements,
checks the hash parameters and then calls [`setupViewer()`](#setupviewer),
[`initPlugins()`](#initplugins) and [`handleEvents()`](#handleevents) to take
care of everything else.

### initPlugins

* **Parameters**: 1
* **Return type**: none
* **Called by**: [`init()`](#init)

Adds all the enabled plugins to [[`plugins`|Settings#plugins]] and takes care
of calling the `init()` function for each. If the plugin defines a
`handleClick()` function, then the HTML for a div containing that plugin's icon
is added to [[`pageTools`|Settings#pageTools]], and the click event is delegated
to `handleClick()`. See the [[plugin documentation|The API and Plugins]] for more information.

### isPageLoaded

* **Parameters**: 1
  * **pageIndex**: the index of the page whose presence we want to check
* **Return type**: boolean
* **Called by**: [`loadPage()`](#loadpage)

Checks if a page is present in the DOM (i.e. if there is a div with the id
`?-diva-page-#` where ? is the number of the document viewer and # is
`pageIndex`). Used to prevent a page from being inserted multiple times.

### isPageValid

* **Parameters**: 1
  * **pageIndex**: the page index whose validity we want to check
* **Return type**: boolean
* **Called by**: [`attemptPageShow()`](#attemptpageshow),
  [`attemptPageHide()`](#attemptpagehide), [`loadRow()`](#loadrow),
  [`setCurrentPage()`](#setcurrentpage)
  [`createToolbar()`](#createtoolbar), [`setupViewer()`](#setupviewer),
  [[`gotoPage()`|Public Methods#gotopage]],
  [[`gotoPageByName()`|Public Methods#gotopagebyname]],
  [[`.setState()`|Public Methods#setstate]]

Returns true if the page index is valid (between 0, inclusive, and the number
of pages, exclusive).

### isPageVisible

* **Parameters**: 1
  * **pageIndex**: the index of the page whose visibility we want to check
* **Return type**: boolean
* **Called by**: [[`isPageInViewport`|Public Methods#ispageinviewport]], [`loadPage()`](#loadpage),
  [`attemptPageShow()`](#attemptpageshow), [`adjustPages()`](#adjustpages),
  [`loadDocument()`](#loaddocument)

Returns true if the page is in or near the viewport (and thus should be
loaded).

### isRowLoaded

* **Parameters**: 1
  * **rowIndex**: the index of the row whose presence we want to check
* **Return type**: boolean
* **Called by**: [`loadRow()`](#loadrow)

Like [`isPageLoaded()`](#ispageloaded) but for rows.

### isRowValid

* **Parameters**: 1
  * **rowIndex**: the row index whose validity we want to check
* **Return type**: boolean
* **Called by**: [`attemptRowShow()`](#attemptrowshow),
  [`attemptRowHide()`](#attemptrowhide), [`setCurrentRow`](#setcurrentrow)

Returns true if the row index is valid (between 0, inclusive, and the number
of rows, exclusive). The number of rows for a particular number of pages per
row is determined in [`loadGrid()`](#loadgrid).

### isRowVisible

* **Parameters**: 1
  * **rowIndex**: the row index whose visibility we want to check
* **Return type**: boolean
* **Called by**: [`attemptRowShow()`](#attemptrowshow),
  [`addPageToQueue()`](#addpagetoqueue), [`loadGrid()`](#loadgrid)

Like [`isPageVisible()`](#ispagevisible) but for rows.

### isTileLoaded

* **Parameters**: 2
  * **pageIndex**: index of the page this tile is part of
  * **tileIndex**: index of this tile (starts from 0)
* **Return type**: boolean
* **Called by**: [`loadPage()`](#loadpage)

Checks if a tile has been loaded into the DOM. Note that tiles are only loaded
if they are both vertically and horizontally within the viewport (taking
[[`viewportMargin`|Settings#viewportmargin]] into account).

### isTileVisible

* **Parameters**: 3
  * **pageIndex**: index of the page this tile is part of
  * **tileRow**: index of this tile's row (starts from 0)
  * **tileCol**: index of this tile's col (starts from 0)
* **Return type**: boolean
* **Called by**: [`loadPage()`](#loadpage)

Checks if the specified tile is both horizontally and vertically in the
viewport.

### loadDocument

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`loadViewer()`](#loadviewer), [`handleZoom`](#handlezoom), [`toggleOrientation`](#toggleorientation)

This is called every time we need to reload the pages while in document view
(e.g. after a zoom event, or changing mode, or resizing the window). Takes care
of clearing the viewer, calculating padding and other dimensions, loading the
first few pages, and scrolling to the correct page afterwards.

After the initial load, the page to scroll to is determined by
first by the `p` or `i` [[`hash parameter`|Public Methods#gethashparams]], and if that isn't specified or is invalid, by [[`goDirectlyTo`|Settings#goDirectlyTo]]. After a zoom event, the page to scroll to is the page that was being viewed directly prior to the zoom event, or the area of the page that was double-clicked if the zoom was triggered by a double-click/tap/pinch event. After switching into document view from grid view or entering or exiting fullscreen mode, the page to scroll to is the last page that was being viewed.

### loadGrid
* **Parameters**: 0
* **Return type**: none
* **Called by**: [`loadViewer()`](#loadviewer), [`handleGrid`](#handlegrid)

This is called every time we need to reload the pages while in grid view
(e.g. after a zoom event, or changing mode, or resizing the window). Takes care
of clearing the viewer, calculating padding- and row-related dimensions,
loading the first few rows, and scrolling to the correct row afterwards.

### loadPage
* **Parameters**: 1
  * **pageIndex**: the index of the page we want to load
* **Return type**: none
* **Called by**: [`attemptPageShow()`](#attemptpageshow),
  [`adjustPages()`](#adjustpages), [`loadDocument()`](#loaddocument)

If a page is not present in the DOM (as determined by
[`isPageLoaded()`](#ispageloaded)), then this function will create a div for
the page and load all of its tiles that are in the viewport (or near it - see
[[`viewportMargin`|Settings#viewportmargin]]). The div for the page is
appended first, and the tiles are appended after a timeout (specified in
[[`pageLoadTimeout`|Settings#pageloadtimeout]] to prevent excessive
unnecessary tile loading when scrolling quickly through the document.

If a page has already been inserted into the DOM (as determined by
[`isPageLoaded()`](#ispageloaded)) but not all of its tiles have been loaded,
then this function will attempt to load the remaining tiles (depending on
whether or not they are in or near the viewport).

### loadRow

* **Parameters**: 1
  * **rowIndex**: the index of the row we want to load
* **Return type**: none
* **Called by**: [`attemptRowShow()`](#attemptrowshow),
  [`loadGrid()`](#loadgrid)

If a row is not present in the DOM (as determined by [`isRowLoaded()`](#isrowloaded)), then this function will create a div for the row and load all of its pages after checking that they are still in the viewport after a brief timeout (see [[`rowLoadTimeout`|Settings#rowloadtimeout]]

### loadViewer

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleModeChange()`](#handlemodechange),
  [`handleViewChange()`](#handleviewchange), [`handleEvents()`](#handleevents)
  (in the event handler for the `orientationchange` event, triggered when
  rotating a touch device, and in the event handler for the window resizing),
  [`setupViewer()`](#setupviewer) (in the `success` callback function), [[`setState()`|Public Methods#setstate]]

Shortcut function to load either grid view or document view depending on the
value of [[`inGrid`|Settings#ingrid]].

### pageAboveViewport

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to check
* **Return type**: boolean
* **Called by**: [`pageBeforeViewport`](#pagebeforeviewport)

Checks if the bottom of a page is above the viewport. This is used when we're
scrolling through a document and we want to determine if we should keep looping
through the pages or if we've reached the last page that we need to show (or
hide).

### pageAfterViewport

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to check
* **Return type**: boolean
* **Called by**: [`attemptPageShow()`](#attemptpageshow), [`attemptPageHide()`](#attemptpagehide)

Depending on whether [[`verticallyOriented`|Settings#verticallyoriented]] is true or false, executes [`pageBelowViewport`](#pagebelowviewport) or [`pageRightOfViewport`](#pagerightofviewport), respectively.

### parseManifest

* **Parameters**: 1
  * **{Object} manifest**: an object that represents [a valid IIIF manifest](http://iiif.io/api/presentation/2.0/)
* **Return type**: {Object}
* **Called by**: [`parseObjectData()`](#parseobjectdata)

Parses a IIIF Presentation API Manifest and converts it into [a Diva.js-format metadata object](https://github.com/DDMAL/diva.js/wiki/Development-notes#data-received-through-ajax-request). A client-side reimplementation of [`generate_json.py`](https://github.com/DDMAL/diva.js/blob/master/source/processing/generate_json.py).

Returns an object representing the data needed by Diva to show a view of a single document ([a Diva.js-format metadata object](https://github.com/DDMAL/diva.js/wiki/Development-notes#data-received-through-ajax-request)).

### parseImageInfo

* **Parameters**: 1
  * **{Object} resource** - an object representing the resource block of a canvas section in a IIIF manifest
* **Return type**: {Object} imageInfo - an object containing image URL and region
* **Called by**: [`parseManifest()`](#parseManifest)

Takes in a resource block from a canvas and outputs the following information associated with that resource:
* Image URL
* Image region to be displayed

### parseObjectData

* **Parameters**: 1
  * **{Object} responseData** - the metadata defining document structure received directly from the ajax request to [[`objectData`|Settings#objectdata]]
* **Return type**: {Object} imageInfo - an object containing image URL and region
* **Called by**: [`setupViewer()` (in the `success` callback function)](#setupviewer)

Checks if the objectData is a IIIF manifest and calls [`parseManifest`](#parsemanifest). Otherwise, accesses the data directly. Populates the settings with the document metadata and sets up initial dimension-related variables.

### pageLeftOfViewport

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to check
* **Return type**: boolean
* **Called by**: [`pageBeforeViewport`](#pagebeforeviewport)

Checks if the right of a page is to the left of the viewport. This is used when we're
scrolling through a document and we want to determine if we should keep looping
through the pages or if we've reached the last page that we need to show (or
hide).

### pageRightOfViewport

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to check
* **Return type**: boolean
* **Called by**: [`pageAfterViewport`](#pageafterviewport)

Checks if the left of a page is to the right of the viewport. This is used when we're
scrolling through a document and we want to determine if we should keep looping
through the pages or if we've reached the last page that we need to show (or
hide).

### pageBeforeViewport

* **Parameters**: 1
  * **pageIndex**: the index of the page we want to check
* **Return type**: boolean
* **Called by**: [`attemptPageShow()`](#attemptpageshow), [`attemptPageHide()`](#attemptpagehide)

Depending on whether [[`verticallyOriented`|Settings#verticallyoriented]] is true or false, executes [`pageBelowViewport`](#pagebelowviewport) or [`pageRightOfViewport`](#pagerightofviewport), respectively.

### pageBelowViewport

* **Parameters**: 1
    * **pageIndex**: the index of the page we want to check
* **Return type**: boolean
* **Called by**: [`pageAfterViewport`](#pageafterviewport)

Checks if the top of a page is below the viewport. See
[`pageAboveViewport`](#pageaboveviewport).

### rowAboveViewport

* **Parameters**: 1
  * **rowIndex**: the index of the row we want to check
* **Return type**: boolean
* **Called by**: [`attemptRowShow()`](#attemptrowshow),
  [`attemptRowHide()`](#attemptrowhide)

Like [`pageAboveViewport()`](#pageaboveviewport) but for rows.

### rowBelowViewport

* **Parameters**: 1
  * **rowIndex**: the index of the row we want to check
* **Return type**: boolean
* **Called by**: [`attemptRowShow()`](#attemptrowshow),
  [`attemptRowHide()`](#attemptrowhide)

Like [`pageBelowViewport()`](#pagebelowviewport) but for rows.

### setCurrentPage

* **Parameters**: 1
    * **direction**: the direction of scroll (+1 for downwards scroll, -1 for
      upwards scroll)
* **Return type**: boolean
* **Called by**: [`setCurrentPage()`](#setcurrentpage) (recursive),
  [`adjustPages()`](#adjustpages)

Updates [[`currentPageIndex`|Settings#currentpageindex]] if the next page is a valid page. The new "current" page is determined based on the following algorithm: if the user is scrolling up, and the current page is below the middle of the viewport, then we take the previous page to be the new current page. If the user is scrolling down, and the current page is below the middle of the viewport, then we take the next page to be the new current page. This is then repeated recursively until we no longer need to change the current page.

### setCurrentRow

* **Parameters**: 1
    * **direction**: the direction of scroll (+1 for downwards scroll, -1 for
      upwards scroll)
* **Return type**: boolean
* **Called by**: [`setCurrentRow()`](#setcurrentrow) (recursive),
  [`adjustRows()`](#adjustrows)

Like [`setCurrentPage()`](#setcurrentpage), but for rows.

### setupViewer

* **Parameters** 0
* **Return type**: none
* **Called by**: [`init()`](#init)

Sends the asynchronous request to fetch the JSON data ([[`objectData`|Settings#objectdata]]) from the server, stores the results, adjusts the dimensions of the document viewer pane if necessary, creates the toolbar and other supplementary elements, and loads the viewer in its initial mode and view.

### switchViewState

* **Parameters** 1
    * **stateObj**: {String} from the `v` parameter of a `state` object (as in [[`getState`|Public Methods#getstate]]) - 'd' - document, 'b' - book view, 'g' grid view
* **Return type**: none
* **Called by**: [`parseObjectData()`](#parseobjectdata), [`setState()`](#setstate)

Sets [[`inGrid`|Settings#ingrid]] and [[`inBookLayout`|Settings#inbooklayout]] based on whether we are switching into document, book, or grid view.

### toggleFullscreen

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents) (in the event handler for
  clicking on the fullscreen icon), [[`toggleMode()`|Public Methods#togglemode]],
  [[`enterFullscreen()`|Public Methods#enterfullscreen]],
  [[`leaveFullscreen()`|Public Methods#leavefullscreen]]

Called when the fullscreen icon is clicked. Stores the current page in [[`goDirectlyTo`|Settings#godirectlyto]] so that we can jump directly to that page afterwards, updates [[`inFullscreen`|Settings#infullscreen]], and calls [`handleModeChange()`](#handlemodechange) with the value of the `changeView` parameter set to false, triggering a mode toggle without a view toggle.

### toggleOrientation

* **Parameters**: 0
* **Return type**: boolean
* **Called by**: [[`toggleOrientation()`|Public Methods#toggleorientation]]

Changes between horizontal page layout (user scrolls to the right to view the next page) and vertical layout (user scrolls down to view the next page) for document view. Returns true if document is now vertically oriented, false otherwise.

### updatePanelSize

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`handleEvents()`](#handleevents) (within the event handler
  for the `resize` event on the window, when not in fullscreen mode),
  [`setupViewer()`](#setupviewer) (in the `success` callback function)

Updates [[`settings.panelWidth` and `settings.panelHeight`|Settings#panelheight]]. Is automatically subscribed to the [[`PanelSizeDidChange` event|Events-System#panelsizedidchange]]. If your web application resizes Diva's parent div, fire this event so that Diva can properly make calculations related to the viewport needed for scrolling and displaying properly.

### updateViewMenu

* **Parameters**: 0
* **Return type**: none
* **Called by**: [`createToolbar`](#createtoolbar)

Constructs the HTML for the view menu. Displays the current view as the visible button icon, and displays the icons of the remaining two views in a dropdown.