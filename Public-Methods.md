> **This documentation is a work in progress.**

### getItemTitle
Returns the title of the document, based on the directory name

### gotoPageByNumber
parameters: pageNumber

Go to a particular page by its page number (with indexing starting at 1)
returns True if the page number passed is valid; false if it is not.

### gotoPageByIndex
parameters: pageIndex)

Go to a particular page (with indexing starting at 0)
returns True if the page index is valid; false if it is not.

### getCurrentPage
Returns the page index (with indexing starting at 0)

### getNumberOfPages

### getPageDimensionsAtZoomLevel
parameters: pageIdx, zoomLevel)

Returns the dimensions of a given page index at a given zoom level

### getCurrentPageDimensionsAtCurrentZoomLevel
Returns the dimensions of the current page at the current zoom level

### isReady

### getCurrentPageIndex

### getCurrentPageFilename

### getCurrentPageNumber

### getFilenames
Returns an array of all filenames in the document

### getZoomLevel
Returns the current zoom level

### getMaxZoomLevel
gets the maximum zoom level for the entire document

### getMaxZoomLevelForPage
gets the max zoom level for a given page
parameters: pageIdx)

### getMinZoomLevel

Use the provided zoom level (will check for validity first)
Returns false if the zoom level is invalid, true otherwise

### setZoomLevel
parameters: zoomLevel

### zoomIn
Zoom in. Will return false if it's at the maximum zoom

### zoomOut
Zoom out. Will return false if it's at the minimum zoom

### inViewport
parameters: pageNumber, topOffset, height)

Uses the isVerticallyInViewport() function, but relative to a page
Check if something (e.g. a highlight box on a particular page) is visible

### isPageInViewport
parameters: pageIndex

Public wrapper for isPageVisible
Determines if a page is currently in the viewport

### toggleFullscreenMode
Toggle fullscreen mode

### enterFullscreenMode
Enter fullscreen mode if currently not in fullscreen mode
Returns false if in fullscreen mode initially, true otherwise
This function will work even if enableFullscreen is set to false

### leaveFullscreenMode
Leave fullscreen mode if currently in fullscreen mode
Returns true if in fullscreen mode intitially, false otherwise

### toggleGridView
Toggle grid view

### enterGridView
Enter grid view if currently not in grid view
Returns false if in grid view initially, true otherwise

### leaveGridView
Leave grid view if currently in grid view
Returns true if in grid view initially, false otherwise

### gotoPageByName
parameters: filename

Jump to a page based on its filename
Returns true if successful and false if the filename is invalid

### getPageIndex
parameters: filename

Get the page index (0-based) corresponding to a given filename
If the page index doesn't exist, this will return -1

### getCurrentURL
Get the current URL (exposes the private method)

### getURLHash
Get the hash part only of the current URL (without the leading #)

### getState
Get an object representing the state of this diva instance (for setState)

Get the instance selector for this instance, since it's auto-generated.
### getInstanceSelector

### getInstanceId
Get the instance ID -- essentially the selector without the leading '#'.

### getSettings

### translateFromMaxZoomLevel
parameters: position

Translates a measurement from the zoom level on the largest size
to one on the current zoom level.

For example, a point 1000 on an image that is on zoom level 2 of 5
translates to a position of 111.111... (1000 / (5 - 2)^2).

Works for a single pixel co-ordinate or a dimension (e.g., translates a box
that is 1000 pixels wide on the original to one that is 111.111 pixels wide
on the current zoom level).


### translateToMaxZoomLevel
parameters: position

Translates a measurement from the current zoom level to the position on the
largest zoom level.

Works for a single pixel co-ordinate or a dimension (e.g., translates a box
that is 111.111 pixels wide on the current image to one that is 1000 pixels wide
on the current zoom level).

### setState
parameters: state

Align this diva instance with a state object (as returned by getState)

### enableScrollable
Re-enables document dragging, scrolling (by keyboard if set), and zooming by double-clicking

### disableScrollable
Disables document dragging, scrolling (by keyboard if set), and zooming by double-clicking

### destroy
Destroys this instance, tells plugins to do the same (for testing). Also clears all events in the [[Events system]].