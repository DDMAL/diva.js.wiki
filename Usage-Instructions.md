> **This documentation is outdated and in need of review.**

## Usage Instructions

Go to a page with a document viewer serving up a specific document. For example, try [this demo instance](http://ddmal.music.mcgill.ca/newdiva/demo/single.html#z=1&i=bm_035.tif).

* To browse through the pages, simply scroll up or down, using the scrollbar or the scrollwheel on your mouse. The page up and page down keys will also work.

* To zoom in and out, move the slider to the left or right. The viewer will attempt to keep the current page in the viewport.

* To zoom in on a specific part of the document, double-click that region.
  * To zoom out, simply hold the control-key while double-clicking.
  * The viewer will attempt to keep the clicked region under the cursor (this is not always possible when zooming out).

* To go to a specific page, enter that page number in the text box, and press "Go" or hit the enter key.

* To enter or leave fullscreen mode, click the icon in the top left corner.

* To enter grid view, click the grid icon in the top right of your screen.

  * To adjust the number of pages that display in each row, move the slider or press the +/- buttons (depending on the viewer's configuration).
  * To leave grid view, either click the icon again or double-click on a page.

* To obtain a link to the current page that you are viewing (including your exact position, zoom level, and fullscreen state), click the link icon in the top right of your screen.
  * Clicking on the text field will select the link. You can then copy and paste it to share with others.

## Touch Devices

diva.js currently supports a limited variety of touch devices, most notably the iPad. The iPod touch, iPhone, and Android may also work, although performance is lacking due to hardware limitations.

Features:

* Pinch-zooming to zoom in or out in document view
* One-finger scroll for scrolling within the document viewer, with inertial scrolling
* If you add diva.js as an app to the homepage, the URL bar will disappear
* The document viewer will resize dynamically depending on the touch device screen size and orientation

Known issues:

* Plugins are currently not supported on mobile devices.