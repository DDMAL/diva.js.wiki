Public methods can be called from anywhere on an instance of Diva.

An easy way to grab an instance of Diva is to make the `diva` variable global when creating it in the HTML (by removing the `let` statement), then the `diva` object will exist for interaction. 

```javascript
diva = new Diva('diva-wrapper', {
    objectData: "manifest.json"
});
```

You can then call methods like so:

```javascript
diva.goToPage(150);
```

See below for a complete list of public methods.

---------------------

##### Contents

* [activate](#activate)
* [changeObject](#changeobject)
* [changeView](#changeview)
* [closePopups](#closepopups)
* [deactivate](#deactivate)
* [destroy](#destroy)
* [disableScrollable](#disablescrollable)
* [enableScrollable](#enablescrollable)
* [enterFullscreenMode](#enterfullscreenmode)
* [enterGridView](#entergridview)
* [getAliasForPageIndex](#getaliasforpageindex)
* [getCurrentAliasedPageIndex](#getcurrentaliasedpageindex)
* [getCurrentPageDimensionsAtCurrentZoomLevel](#getcurrentpagedimensionsatcurrentzoomlevel)
* [getCurrentPageFilename](#getcurrentpagefilename)
* [getCurrentPageIndex](#getcurrentpageindex)
* [getCurrentPageNumber](#getcurrentpagenumber)
* [getCurrentPageOffset](#getcurrentpageoffset)
* [getCurrentURL](#getcurrenturl)
* [getFilenames](#getfilenames)
* [getInstanceId](#getinstanceid)
* [getInstanceSelector](#getinstanceselector)
* [getItemTitle](#getitemtitle)
* [getMaxZoomLevel](#getmaxzoomlevel)
* [getMaxZoomLevelForPage](#getmaxzoomlevelforpage)
* [getMinZoomLevel](#getminzoomlevel)
* [getNumberOfPages](#getnumberofpages)
* [getPageDimensionsAtCurrentZoomLevel](#getpagedimensionsatcurrentzoomlevel)
* [getPageDimensionsAtZoomLevel](#getpagedimensionsatzoomlevel)
* [getPageIndex](#getpageindex)
* [getPageIndexForAlias](#getpageindexforalias)
* [getPageIndexForPageXYValues](#getpageindexforpagexyvalues)
* [getPageIndicesForAlias](#getpageindicesforalias)
* [getPageOffset](#getpageoffset)
* [getSettings](#getsettings)
* [getState](#getstate)
* [getURLHash](#geturlhash)
* [getZoomLevel](#getzoomlevel)
* [gotoPageByAliasedNumber](#gotopagebyaliasednumber)
* [gotoPageByIndex](#gotopagebyindex)
* [gotoPageByName](#gotopagebyname)
* [gotoPageByNumber](#gotopagebynumber)
* [hideNonPagedPages](#hidenonpagedpages)
* [isPageIndexValid](#ispageindexvalid)
* [isPageInViewport](#ispageinviewport)
* [isReady](#isready)
* [isRegionInViewport](#isregioninviewport)
* [isVerticallyOriented](#isverticallyoriented)
* [leaveFullscreenMode](#leavefullscreenmode)
* [leaveGridView](#leavegridview)
* [setState](#setstate)
* [setZoomLevel](#setzoomlevel)
* [showNonPagedPages](#shownonpagedpages)
* [toggleFullscreenMode](#togglefullscreenmode)
* [toggleGridView](#togglegridview)
* [toggleNonPagedPagesVisibility](#togglenonpagedpagesvisibility)
* [toggleOrientation](#toggleorientation)
* [translateFromMaxZoomLevel](#translatefrommaxzoomlevel)
* [translateToMaxZoomLevel](#translatetomaxzoomlevel)
* [zoomIn](#zoomin)
* [zoomOut](#zoomout)

---------------------

### activate

Registers this Diva instance as the 'active' Diva object -- i.e. if there are multiple Diva viewers on the same page, this one will receive focus with regards to keystrokes for scrolling.

**Parameters:** none
**Returns:** none

### changeObject

Allows for changing the document the user is viewing without having to destroy and reload the viewer instance. Simply pass it the new URL (i.e. to a IIIF manifest) and the viewer clears the current document and loads the data from the new manifest.

**Parameters:** {String} objectData - The new [[objectData|Settings#objectdata]] setting
**Returns:** none

### changeView

Switches the document viewer to the specified view.

**Parameters:** {String} destinationView - 'document', 'book', or 'grid'
**Returns:** none

### closePopups

Hides all elements with the class 'diva-popup', i.e. Diva popups.

**Parameters:** none
**Returns:** none

### deactivate

De-registers this Diva instance as the 'active' Diva object. It will no longer listen to keystrokes for scrolling and other non-browser-default user input.

**Parameters:** none
**Returns:** none


### destroy

Destroys this instance, and tells plugins to clear any data (via each plugin's `destroy` method). Also clears all events in the [[Events system]].

**Parameters:** none
**Returns:** none

### disableScrollable
Disables document dragging, scrolling (by keyboard if set with `enableKeyScroll`), and zooming by double-clicking.

**Parameters:** none
**Returns:** none

### enableScrollable
Re-enables document dragging, scrolling (by keyboard if set with `enableKeyScroll`), and zooming by double-clicking.

**Parameters:** none
**Returns:** none

### enterFullscreenMode
Enter fullscreen mode if currently not in fullscreen mode.
This function will work even if enableFullscreen is set to false.

**Parameters:** none
**Returns:** False if in fullscreen mode initially, true otherwise.

### enterGridView
Enter grid view if currently not in grid view. Returns false if in grid view initially, true otherwise.

**Parameters:** none
**Returns:** none

### getAliasForPageIndex
Returns the first of these three that resolves to boolean true (Else the function will return false): -Explicit alias as defined in pageAliases -Result of pageAliasFunction -originalPageIndex + 1 (to simulate the original mapping)

**Parameters:** A page index
**Returns:** An alias for that page index

### getCurrentAliasedPageIndex
Same as `getAliasForPageIndex` but uses the current page index automatically.

**Parameters:** none
**Returns:** An alias for the current page index

### getCurrentPageDimensionsAtCurrentZoomLevel
Get the dimensions of the current page at the current zoom level. Note that this works in any view, including grid view.

**Parameters:** none
**Returns:** An object of format `{ width: w, height: h }`.

### getCurrentPageFilename
Get the filename of the current page. If the manifest is a IIIF manifest, the URL of the image for that page is returned.

**Parameters:** none
**Returns:** A string containing the current page's filename.

### getCurrentPageIndex
Get the page index of the current (visible) page (with indexing starting at 0).

**Parameters:** none
**Returns:** An integer representing the current page number, 0-indexed.

### getCurrentPageNumber
_**DEPRECATED:** Use `getCurrentPageIndex()` instead_
Get the page number of the current page (indexed starting at 1).

**Parameters:** none
**Returns:** An integer representing the current page number, 1-indexed.

### getCurrentPageOffset

Shortcut for [getPageOffset](#getpageoffset) for the current page.

**Parameters:** none
**Returns:** An object with two parameters (top, left) representing the offset. Similar to jQuery's `$(selector).offset()`.

### getCurrentURL
Gets the URL to the current state of the document viewer. This url includes hash parameters at the end of the URL that represent the viewer state. See `getState` for an enumeration of these properties.

**Parameters:** none
**Returns:** A string containing the current page's full URL with viewer parameters.

### getFilenames
Get an array of all filenames in the document. Filenames are those used by IIP Image server (i.e. the filenames of the processed images).

**Parameters:** none
**Returns:** An array of strings representing each page's filename.

### getInstanceId
Gets the instance ID -- essentially the selector without the leading '#' (i.e. "1-diva-"). (See [`getInstanceSelector`](#getinstanceselector)).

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

**Parameters:** none
**Returns:** False if the document view has not completed loading, otherwise an integer representing the number of pages.

### getPageDimensionsAtCurrentZoomLevel
Same as `getPageDimensionsAtZoomLevel` but automatically uses the current zoom level.

**Parameters:**

* int pageIndex

### getPageDimensionsAtZoomLevel
Gets the dimensions of a given page index at a given zoom level. If you want the dimensions for the current page, see [`getCurrentPageDimensionsAtCurrentZoomLevel`](#getcurrentpagedimensionsatcurrentzoomlevel). If the zoom level given is higher than maximum, returns the page dimensions at the maximum zoom level.

**Parameters:**

* int pageIndex
* int zoomLevel

**Returns:** An object of format `{ width: w, height: h }`.

### getPageIndex
Get the page index (0-indexed) corresponding to a given filename.

**Parameters:**

* string filename - The filename of the page whose index is to be retrieved.

**Returns:** -1 if page index does not exist, otherwise an integer representing a page index.

### getPageIndexForAlias
Get the page index (0-indexed) corresponding to a given alias.

**Parameters:**

* string alias - The alias of the page whose index is to be retrieved.

**Returns:** false if page alias does not exist, otherwise an integer representing a page index.

### getPageIndexForPageXYValues
Get the page index corresponding to a given set of page x/y values

**Parameters:**
* int pageX - pageX value of (x, y) point to check
* int pageY - pageY value of (x, y) point to check

**Returns:**
* -1 if a diva-page element does not exist at the point (x, y)
* Page index (0-based) of diva-page element that exists at the point (x, y)

### getPageIndicesForAlias
Get an array of page indices corresponding to a given alias. Useful in the case that multiple pages have the same alias.

**Parameters:**

* string alias - The alias of the page whose index is to be retrieved.

**Returns:** empty array if page alias does not exist, otherwise an array of integers representing the page indices.

### getPageOffset
Get the distance between the top-left corner of diva-inner and the top-left corner of the queried page.

**Parameters:**

* int pageIndex

**Returns:** An object with two parameters (top, left) representing the offset. Similar to jQuery's `$(selector).offset()`.

### getSettings
Gets on object representing the current values of each setting for this instance of the document viewer. For documentation on these settings, see [[Settings]]. Note that this object is read-only

**Parameters:** none
**Returns:** An object representing all settings of the document viewer instance.

### getState
Get an object representing the state of this diva instance. This object can be supplied as an argument to `setState`.

The object format is as follows:

```javascript
{
    'f': settings.inFullscreen, // A boolean representing whether the viewer is in fullscreen
    'v':            // A string representing whether the viewer is in 'd' document, 'b' book, or 'g' grid view
    'z': settings.zoomLevel,    // An int representing the current zoom level
    'n': settings.pagesPerRow,  // An int representing the current number of pages per row in grid view
    'i': string                 // The filename of the current page, if settings.enableFilename is true. Else, false.
    'p': settings.currentPageIndex // An int representing the current page index if settings.enableFilename is false. Else, false.
    'y': int                    // If in document view, the Y offset from the center of the current page.
    'x': int                    // If in document view, the X offset from the center of the current page.
}
```

**Parameters:** none
**Returns:** An object representing the viewer state.

### getURLHash
Get the string of parameters representing the hash section of the current URL (without the leading #). The hash includes the same information as the state object used by [`getState()`](#getstate). It is used when generating a link to a section in a document by clicking the [link icon](https://github.com/DDMAL/diva.js/wiki/Settings#enablelinkicon).

An example Diva URL containing hash parameters:
`http://example.com/demo/document.html#f=true&z=3&n=5&i=bm_006.tif&y=885&x=567`

In this instance, `getURLHash()` returns the following:
`f=true&z=3&n=5&i=bm_006.tif&y=885&x=567`

**Parameters:** none
**Returns:** A string representing hash parameters.

### getZoomLevel
Gets the current zoom level.

**Parameters:** none
**Returns:** An int representing the current zoom level.

### gotoPageByAliasedNumber
Jumps to the first page matching the given alias.

**Parameters:** A page alias
**Returns:** true if successful, false otherwise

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
_**DEPRECATED:** Use `gotoPageByIndex(pageIndex)` instead_
Go to a particular page by its page number (1-indexed).

**Parameters:**

* int pageNumber - The number of the page to jump to.

**Returns:** True if the page number is valid, false otherwise.

### hideNonPagedPages
(For IIIF manifests only) If the manifest contains pages tagged as 'non-paged' in the 'viewing-hints', they will be hidden.

**Parameters:** None
**Returns:** None

### isPageInViewport

Determines if any part of a given page is currently in the viewport. See the `isVerticallyInViewport()` and `isHorizontallyInViewport()` private functions.

**Parameters:**

* int pageIndex - The page to check for visibility.

**Returns:** True if any part of the page is in the viewport, false otherwise.

### isReady
Checks whether the viewer is fully loaded and ready to use.

**Parameters:** none
**Returns:** True if the viewer has completed loading, false otherwise.

### isRegionInViewport

Uses the `isVerticallyInViewport()` and `isHorizontallyInViewport` private functions, but the offset parameters are relative to a given page. Checks if any part of something (e.g. a highlight box on a particular page) is visible (i.e. its top, left, middle, right, or bottom falls within the current viewport).

**Parameters:**

* int pageIndex - The page index the element is on (0-indexed).
* int leftOffset - The x-offset of an element.
* int topOffset - The y-offset of an element.
* int width - The width of an element.
* int height - The height of an element.

**Returns:** True if the entirety of the element is visible, false otherwise.

### isVerticallyOriented

Reports whether the viewer is in [[vertical orientation|Settings#verticallyoriented]] or horizontal orientation.

**Parameters:** none
**Returns:** {boolean} true if the viewer is in vertical orientation, false otherwise.

### leaveFullscreenMode
Leave fullscreen mode if currently in fullscreen mode.

**Parameters:** none
**Returns:** True if viewer was in fullscreen mode at calltime, false otherwise.

### leaveGridView
Leave Grid view.

**Parameters:**
**Returns:** Returns true if the viewer was in Grid view at calltime, false otherwise.

### setState
Align this Diva instance with a state object (as returned by [`getState()`](#getstate)).

**Parameters:**

* object State - See [`getState()`](#getstate) for object format.

**Returns:** none

### setZoomLevel
Set the zoom level of the document viewer.

**Parameters:**

* int zoomLevel - The zoom level to set.

**Returns:** False if the zoom level is invalid, true otherwise.

### showNonPagedPages
(For IIIF manifests only) If the manifest contains pages tagged as 'non-paged' in the 'viewing-hints', they will be shown.

**Parameters:** None
**Returns:** None

### toggleFullscreenMode

Toggles the viewer into and out of Fullscreen mode.

**Parameters:** none
**Returns:** none

### toggleGridView
Toggles the viewer into and out of Grid view.

**Parameters:** none
**Returns:** none

### toggleNonPagedPagesVisibility
Toggles the visibility of pages tagged as 'non-paged' in IIIF manifests.

**Parameters:** none
**Returns:** none

### toggleOrientation
Switches between vertical orientation and horizontal orientation (where y or x, respectively, is the primary axis).

**Parameters:** none
**Returns:** true if document is vertically oriented, false if horizontal.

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