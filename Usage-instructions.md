Usage instructions
==================

1.	Go to a page with a document viewer serving up a specific document. You can find a demo at <http://ddmal.music.mcgill.ca/diva/demo>.
2.	To browse through the pages, simply scroll up or down, using the scrollbar or the scrollwheel on your mouse. The page up and page down keys will also work.
3.	To zoom in and out, move the slider to the left or right.
	*	If the page is currently centered in the viewport, it will attempt to preserve the centered area.
	*	If the page is not centered, it will attempt to keep the left edge in the same area.
4.	To zoom in on a specific part of the document, double-click that region.
	*	That region will then be centered in the viewport.
	*	To zoom out, simply hold the control-key while double-clicking.
5.	To go to a specific page, enter that page number in the text box, and press "Go".
	*	If that page does not exist in the document (i.e. if it is greater than the number of pages, or less than 1, or not a valid integer), it will display an error message. Otherwise, the user will be scrolled to that page.
6. 	To enter fullscreen mode, click the icon in the top left corner.
	*	To leave fullscreen mode, click that icon while in fullscreen mode.
	*	The number of the page you are currently viewing is shown in the top right corner, within the yellow box. If you want to temporarily close that box in order to view something beneath it, you can do so by clicking the blue `x` icon that appears when you hover over it. Note that the box will return once you scroll to another page.

Touch devices
-------------

diva.js currently supports a limited variety of touch devices, most notably the iPad. The iPod touch and iPhone should also theoretically work, although they haven't been tested. Note that resizing support is rudimentary - we are working on improvements for the next version.

Features:

*	Pinch-zooming to zoom in or out
*	If you add it as an app to the homepage, the URL bar will disappear
*	One-finger scroll for scrolling within the document viewer
*	The document viewer will resize depending on the touch device screen size