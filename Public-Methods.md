Public methods can be called from anywhere on an instance of Diva.

An easy way to grab an instance of Diva is to select it using jQuery and store the reference in a variable like so:

```javascript
var diva = $('#diva-wrapper').data('diva');
```

You can then call methods like so:

```javascript
diva.goToPage(150);
```

See below for a complete list of public methods.

<table><tr><td>
<h5>Contents</h5>
<ul>
<li><a href="#destroy">destroy</a><li>
<li><a href="#disablescrollable">disableScrollable</a><li>
<li><a href="#enablescrollable">enableScrollable</a><li>
<li><a href="#enterfullscreenmode">enterFullscreenMode</a><li>
<li><a href="#entergridview">enterGridView</a><li>
<li><a href="#getcurrentpage">getCurrentPage</a><li>
<li><a href="#getcurrentpagedimensionsatcurrentzoomlevel">getCurrentPageDimensionsAtCurrentZoomLevel</a><li>
<li><a href="#getcurrentpagefilename">getCurrentPageFilename</a><li>
<li><a href="#getcurrentpageindex">getCurrentPageIndex</a><li>
<li><a href="#getcurrentpagenumber">getCurrentPageNumber</a><li>
<li><a href="#getcurrenturl">getCurrentURL</a><li>
<li><a href="#getfilenames">getFilenames</a><li>
<li><a href="#getinstanceid">getInstanceId</a><li>
<li><a href="#getinstanceselector">getInstanceSelector</a><li>
<li><a href="#getitemtitle">getItemTitle</a><li>
<li><a href="#getmaxzoomlevel">getMaxZoomLevel</a><li>
<li><a href="#getmaxzoomlevelforpage">getMaxZoomLevelForPage</a><li>
<li><a href="#getminzoomlevel">getMinZoomLevel</a><li>
<li><a href="#getnumberofpages">getNumberOfPages</a><li>
<li><a href="#getpagedimensionsatzoomlevel">getPageDimensionsAtZoomLevel</a><li>
<li><a href="#getpageindex">getPageIndex</a><li>
<li><a href="#getsettings">getSettings</a><li>
<li><a href="#getstate">getState</a><li>
<li><a href="#geturlhash">getURLHash</a><li>
<li><a href="#getzoomlevel">getZoomLevel</a><li>
<li><a href="#gotopagebyindex">gotoPageByIndex</a><li>
<li><a href="#gotopagebyname">gotoPageByName</a><li>
<li><a href="#gotopagebynumber">gotoPageByNumber</a><li>
<li><a href="#inviewport">inViewport</a><li>
<li><a href="#ispageinviewport">isPageInViewport</a><li>
<li><a href="#isready">isReady</a><li>
<li><a href="#leavefullscreenmode">leaveFullscreenMode</a><li>
<li><a href="#leavegridview">leaveGridView</a><li>
<li><a href="#setstate">setState</a><li>
<li><a href="#setzoomlevel">setZoomLevel</a><li>
<li><a href="#togglefullscreenmode">toggleFullscreenMode</a><li>
<li><a href="#togglegridview">toggleGridView</a><li>
<li><a href="#translatefrommaxzoomlevel">translateFromMaxZoomLevel</a><li>
<li><a href="#translatetomaxzoomlevel">translateToMaxZoomLevel</a><li>
<li><a href="#zoomin">zoomIn</a><li>
<li><a href="#zoomout">zoomOut</a><li>
</ul>
</td></tr></table>

### destroy

Destroys this instance, and tells plugins to clear any data (via each plugin's `destroy` method). Also clears all events in the [[Events system]].

**Parameters:** none

### disableScrollable
Disables document dragging, scrolling (by keyboard if set with `enableKeyScroll`), and zooming by double-clicking.

**Parameters:** none

### enableScrollable
Re-enables document dragging, scrolling (by keyboard if set with `enableKeyScroll`), and zooming by double-clicking.

**Parameters:** none

### enterFullscreenMode
Enter fullscreen mode if currently not in fullscreen mode. 
This function will work even if enableFullscreen is set to false.

**Parameters:** none
**Returns:** False if in fullscreen mode initially, true otherwise.

### enterGridView
Enter grid view if currently not in grid view. Returns false if in grid view initially, true otherwise.

**Parameters:** none
**Returns:** none

### getCurrentPage
Get the page index of the current page (with indexing starting at 0).

**Parameters:** none
**Returns:** An integer representing the current page number, 0-indexed.

### getCurrentPageDimensionsAtCurrentZoomLevel
Get the dimensions of the current page at the current zoom level

**Parameters:** none
**Returns:** An object of format `{ width: w, height: h }`.

### getCurrentPageFilename
Get the filename of the current page.

**Parameters:** none
**Returns:** A string containing the current page's filename.

### getCurrentPageIndex
Get the page index of the current (visible) page (with indexing starting at 0).

**Parameters:** none
**Returns:** An integer representing the current page number, 0-indexed.

### getCurrentPageNumber
Get the page number of the current page (indexed starting at 1).

**Parameters:** none
**Returns:** An integer representing the current page number, 1-indexed.

### getCurrentURL
Gets the URL to the current state of the document viewer. This url includes hash parameters at the end of the URL that represent the viewer state. See `getState` for an enumeration of these properties.

**Parameters:** none
**Returns:** A string containing the current page's full URL with viewer parameters.

### getFilenames
Get an array of all filenames in the document. Filenames are those used by IIP Image server (i.e. the filenames of the processed images).

**Parameters:** none
**Returns:** An array of strings representing each page's filename.

### getInstanceId
Gets the instance ID -- essentially the selector without the leading '#' (i.e. "1-diva-"). (See `getInstanceSelector`).

**Parameters:** none
**Returns:** A string representing the instance ID.

### getInstanceSelector
Gets a string representing the CSS ID prefix for a the elements belonging to a document viewer instance. For example, if the viewer's ID is 1, the instance selector is "#1-diva-".

**Parameters:** none
**Returns:** A string representing the instance selector.

### getItemTitle
Returns the title of the document, based on the name of the directory of input (unprocessed) images.

**Parameters:** none
**Returns:** A string representing the title of the document.

### getMaxZoomLevel
Gets the maximum zoom level for the entire document.

**Parameters:** none
**Returns:** An integer representing the maximum zoom level.

### getMaxZoomLevelForPage
Gets the maximum zoom level for a given page.

**Parameters:**

* int pageIndex

**Returns:** An integer representing the maximum zoom level for the given page.

### getMinZoomLevel
Gets the minimum possible zoom level (checks for validity first).

**Parameters:** none
**Returns:** False if the zoom level is invalid, true otherwise.

### getNumberOfPages
Gets the total number of pages in the document.

**Parameters:**
**Returns:** False if the document view has not completed loading, otherwise an integer representing the number of pages.

### getPageDimensionsAtZoomLevel
Gets the dimensions of a given page index at a given zoom level. If you want the dimensions for the current page, see `getCurrentPageDimensionsAtCurrentZoomLevel`. If the zoom level given is higher than maximum, returns the page dimensions at the maximum zoom level.

**Parameters:**

* int pageIndex
* int zoomLevel

**Returns:** An object of format `{ width: w, height: h }`.

### getPageIndex
Get the page index (0-indexed) corresponding to a given filename.

**Parameters:** string filename
**Returns:** -1 if page index does not exist, otherwise an integer representing a page index.

### getSettings
Gets on object representing the current values of each setting for this instance of the document viewer. For documentation on these settings, see [[Settings]].

**Parameters:** none
**Returns:** An object representing all settings of the document viewer instance.

### getState
Get an object representing the state of this diva instance. This object can be supplied as an argument to `setState`.

The object format is as follows:

```javascript
{
    'f': settings.inFullscreen, // A boolean representing whether the viewer is in fullscreen
    'g': settings.inGrid,       // A boolean representing whether the viewer is in grid mode
    'z': settings.zoomLevel,    // An int representing the current zoom level
    'n': settings.pagesPerRow,  // An int representing the curreent number of pages per row in grid view
    'i': string                 // The filename of the current page, if settings.enableFilename is true. Else, false.
    'p': settings.currentPageIndex // An int representing the current page index if settings.enableFilename is false. Else, false.
    'y': int                    // If in document view, the Y offset from the center of the current page.
    'x': int                    // If in document view, the X offset from the center of the current page.
}
```

**Parameters:** none
**Returns:** An object representing the viewer state.

### getURLHash
Get the string of parameters representing the hash section of the current URL (without the leading #). The hash includes the same information as the state object used by `getState()`.

**Parameters:** none
**Returns:** A string representing hash parameters.

### getZoomLevel
Gets the current zoom level.

**Parameters:** none
**Returns:** An int representing the current zoom level.

### gotoPageByIndex
Jumps to a particular page (0-indexed).

**Parameters:**

* int pageIndex - The index of the page to jump to.

**Returns:** True if the page index represents a valid page, false otherwise.

### gotoPageByName

Jumps to a page based on its filename.

**Parameters:**

* string filename - The filename of the page to jump to.

**Returns:** True if successful, false if the filename represents an invalid page.

### gotoPageByNumber
Go to a particular page by its page number (1-indexed).

**Parameters:**

* int pageNumber - The number of the page to jump to.

**Returns:** True if the page number is valid, false otherwise.

### inViewport

Uses the `isVerticallyInViewport()` function, but the offset parameter is relative to a given page. Checks if any part of something (e.g. a highlight box on a particular page) is visible (i.e. its top, middle, or bottom falls within the current viewport).

**Parameters:**

* int pageNumber - The page number the element is on.
* int topOffset - The y-offset of an element.
* int height - The height of an element.

**Returns:** True if the entirety of the element is visible (vertically), false otherwise.

### isPageInViewport

Determines if any part of a given page is currently in the viewport. See `isVerticallyInViewport()`.

**Parameters:**

* int pageIndex - The page to check for visibility.

**Returns:** True if any part of the page is in the viewport, false otherwise.

### isReady
Checks whether the viewer is fully loaded and ready to use.

**Parameters:** none
**Returns:** True if the viewer has completed loading, false otherwise.

### leaveFullscreenMode
Leave fullscreen mode if currently in fullscreen mode.

**Parameters:** none
**Returns:** True if viewer was in fullscreen mode at calltime, false otherwise.

### leaveGridView
Leave Grid view.

**Parameters:**
**Returns:** Returns true if the viewer was in Grid view at calltime, false otherwise.

### setState
Align this Diva instance with a state object (as returned by `getState()`).

**Parameters:**

* object State - See `getState()` for object format.

**Returns:** none

### setZoomLevel
Set the zoom level of the document viewer.

**Parameters:**

* int zoomLevel - The zoom level to set.

**Returns:** False if the zoom level is invalid, true otherwise.

### toggleFullscreenMode

Toggles the viewer into and out of Fullscreen mode.

**Parameters:** none
**Returns:** none

### toggleGridView
Toggles the viewer into and out of Grid view.

**Parameters:** none
**Returns:** none

### translateFromMaxZoomLevel
Translates a measurement from the zoom level on the largest size to one on the current zoom level.

For example, a point 1000 on an image that is on zoom level 2 of 5 translates to a position of 111.111... (1000 / (5 - 2)^2).

Works for a single pixel co-ordinate or a dimension (e.g., translates a box that is 1000 pixels wide on the original to one that is 111.111 pixels wide on the current zoom level).

**Parameters:**

* int position - The measurement to be translated from the maximum to the current zoom level.

**Returns:** An int representing the translated measurement.

### translateToMaxZoomLevel
Translates a measurement from the current zoom level to the position on the
largest zoom level.

Works for a single pixel co-ordinate or a dimension (e.g., translates a box
that is 111.111 pixels wide on the current image to one that is 1000 pixels wide
on the current zoom level).

**Parameters:**

* int position - The measurement to be translated from the current to the maximum zoom level.

**Returns:** An int representing the translated measurement.

### zoomIn
Zooms the document viewer in by one zoom level. If in Grid view, switches to Document view.

**Parameters:** none
**Returns:** False if the viewer is already at the maximum zoom level, otherwise true.

### zoomOut
Zooms the document viewer out by one zoom level. If in Grid view, switches to Document view.

**Parameters:** none
**Returns:** False if the viewer is already at the minimum zoom level, otherwise true.