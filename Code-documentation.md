<h3 id="philosophy">Philosophy</h3>

Code documentation
==================

A more thorough documentation of the individual functions and sections of the code.

The settings array (var defaults)
---------------------------------

Semi-global variable containing the default settings. Each setting can be overridden upon instantiation. See in-code documentation for more on each of the individual settings and what they mean.

Public functions
----------------

Private helper functions
------------------------

###<a name="nearViewport" href="#nearViewport">nearViewport(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**: The `pageID` of the page to check (i.e. index in the array of pages, 0 to n-1 where n is the number of pages total)
*    **Return type**: boolean
*    **Called by**: `attemptPageShow(pageID, direction)`, `ajaxRequest(zoomLevel)`

Given a page number, it will check if that page is near the viewport or not, returning true if it is and false if it is not. Viewport-nearness is determined based on where the user is in the document (through the vertical scroll), and whether or not any part of the page (determined using the heightAbovePages array) is within the viewport. This function is called on any page that is to be loaded, to ensure that it should be loaded - in particular, [`attemptPageShow`](#attemptPageShow) will call it on any page it attempts to show, and when [`ajaxRequest`](#ajaxRequest) loops through each page in the data array initially, it calls this function on each page to determine if it should be appended or not.

###<a name="isPageLoaded" href="#isPageLoaded">isPageLoaded(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**: The `pageID` of the page to check (i.e. index in the array of pages, 0 to n-1 where n is the number of pages total)
*    **Return type**: boolean
*    **Called by**: `appendPage(pageID)`, `deletePage(pageID)`

Checks if a page has been appended to the DOM or not. Since diva.js uses virtual rendering techniques (later)

###<a name="appendPage" href="#appendPage">pageExists(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**:
*    **Return type**: 
*    **Called by**: 

will append a page in the DOM (only done if it doesn't already exist)
	
###<a name="deletePage" href="#deletePage">deletePage(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**:
*    **Return type**: 
*    **Called by**: 

give it the page ID that it should try to load.

###<a name="inRange" href="#inRange">inRange(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**:
*    **Return type**: 
*    **Called by**: 

###<a name="aboveViewport" href="#aboveViewport">aboveViewport(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**:
*    **Return type**: 
*    **Called by**: 

###<a name="belowViewport" href="#belowViewport">belowViewport(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**:
*    **Return type**: 
*    **Called by**: 

###<a name="attemptPageShow" href="#attemptPageShow">attemptPageShow(pageID, direction)</a>###

*    **Parameters**: 2
    *    **pageID**:
    *    **direction**:
*    **Return type**: 
*    **Called by**: 

###<a name="adjustPages" href="#attemptPageHide">attemptPageHide(pageID, direction)</a>###

*    **Parameters**: 2
    *    **pageID**:
    *    **direction**:
*    **Return type**: 
*    **Called by**: 

###<a name="adjustPages" href="#attemptPageHide">adjustPages(direction)</a>###

*    **Parameters**: 2
    *    **direction**:
*    **Return type**: 
*    **Called by**: 


###<a name="scrollAfterRequest" href="#scrollAfterRequest">scrollAfterRequest()</a>###

*    **Parameters**: 0
*    **Return type**: 
*    **Called by**: 

To take care of vertical and horizontal scrolling after an ajax request. if it's the first ajax request, scroll to the middle horizontally, top vertically if it's not ... or treat them the same way?

###<a name="ajaxRequest" href="#ajaxRequest">ajaxRequest(zoomLevel)</a>###

*    **Parameters**: 1
    *    **zoomLevel**:
*    **Return type**: 
*    **Called by**: 

*    if you want it to get a different item, just send it a different item ID
*    called upon initial page load (zoomLevel = default then), OR zoom
*    sets all the setting stuff
*    go through each page in the array
    *    call loadPage on each page (using the array index for pages[], starts at 0)
    *    set the heightAbovePage (the associative array or hash or dictionary or whatever)
    *    starts indexing at 0, so remember that
    *    include pagePadding (use settings.pagePadding)
    *    figure out the horizontal and vertical offset
    *    use the offsets before the zoom (may be 0, if this is initial load)

###<a name="setCurrentPage" href="#setCurrentPage">setCurrentPage(direction, page)</a>###

*    **Parameters**: 2
    *    **direction**:
    *    **page**:
*    **Return type**: 
*    **Called by**: 		
	The first page whose top is below the viewport is the current page
		UNLESS that page top is below the middle of the viewport
		in that case, take the previous page
		if there are no pages with tops below the viewport, just take the last page
		when scrolling up:
			if the current pageTop is below the middle of the viewport
			OR the previous pageTop is below the top of the viewport
				is the previous pageId >= 0 ? if so, set that to be the currentPage
		when scrolling down:
			if the current pageTop is above the top of the viewport
				is the currentId NOT the last one? if so, set that to be hte current page
	also, if direction==0, go straight to a page (called by gotoPage)

###<a name="handleScroll" href="#handleScroll">handleScroll()</a>###

*    **Parameters**: 0
*    **Return type**: 
*    **Called by**: 

	public function, called in the html page
	if scrolling down:
		page = next page
		while page is in the viewport (i.e. load page returns 1)
			page = nextpage
			(basically, stops when it gets to a page not in the viewport)
	if scrolling up:
		page = previous page
		while page is in the viewport (i.e. load page returns 1)
			page = previouspage
	try to use the same code for both instances - pageOffset = + 1 or -1 or something?


###<a name="handleZoom" href="#handleZoom">handleZoom(zoomLevel)</a>###

*    **Parameters**: 1
    *    **zoomLevel**:
*    **Return type**: 
*    **Called by**: 

	first save the horizontal and vertical offsets before the zoom
	then clear the documentviewer of all text (text.(''))
	then do another ajaxRequest with the zoomLevel

###<a name="gotoPage" href="#gotoPage">gotoPage(pageID)</a>###

*    **Parameters**: 1
    *    **pageID**:
*    **Return type**: 
*    **Called by**: 

if page exists:
		find the height above the page
		scroll that much
		do the same sort of thing done in handleScroll (abstractify ?)
		while loadPage == 1, advance to next page
		same thing for previous page (stops when you get to a page not in viewport)
	if page does not exist:
		alert to that effect

###<a name="handleDoubleClick" href="#handleDoubleClick">handleDoubleClick(event, viewer)</a>###

*    **Parameters**: 2
    *    **event**:
    *    **viewer**:
*    **Return type**: 
*    **Called by**: 

###<a name="createZoomer" href="#createZoomer">createZoomer()</a>###

*    **Parameters**: 0
*    **Return type**: 
*    **Called by**: 

###<a name="createGotoPage" href="#createGotoPage">createGotoPage()</a>###

*    **Parameters**: 0
*    **Return type**: 
*    **Called by**: 

###<a name="init" href="#init">init()</a>###

*    **Parameters**: 0
*    **Return type**: 
*    **Called by**: 

Order in which functions are called
-----------------------------------

May be useful if you need to add/modify something or if something is going wrong somewhere in the chain and you can't figure out where.