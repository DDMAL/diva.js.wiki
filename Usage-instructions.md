> **This documentation is outdated and in need of review.**

Usage instructions
==================

1. Go to a page with a document viewer serving up a specific document. You can find a demo at <http://ddmal.music.mcgill.ca/diva/demo>.
2. To browse through the pages, simply scroll up or down, using the scrollbar or the scrollwheel on your mouse. The page up and page down keys will also work.
3. To zoom in and out, move the slider to the left or right. The viewer will attempt to keep the current page in the viewport.
4. To zoom in on a specific part of the document, double-click that region.
  * To zoom out, simply hold the control-key while double-clicking.
  * The viewer will attempt to keep the clicked region under the cursor (this is not always possible when zooming out).
5. To go to a specific page, enter that page number in the text box, and press "Go" or hit the enter key.
  * If that page does not exist in the document (i.e. if it is greater than the number of pages, or less than 1, or not a valid integer), it will display an error message. Otherwise, the user will be scrolled to that page.
6. To enter fullscreen mode, click the icon in the top left corner.
  * To leave fullscreen mode, click that icon while in fullscreen mode.
7. To enter grid view, click the left icon near the top right.
  * To adjust the number of pages that display in each row, move the slider.
  * To leave grid view, either click the icon again or double-click on a page.
8. To obtain a link to the current state of the document viewer, click the right icon near the top right.
  * Clicking on the input field should select the link, and you can then copy it and paste it elsewhere.

Touch devices
-------------

diva.js currently supports a limited variety of touch devices, most notably the iPad. The iPod touch, iPhone, and Android should also work, although performance is lacking due to hardware limitations.

Features:

* Pinch-zooming to zoom in or out in document view
* If you add it as an app to the homepage, the URL bar will disappear
* One-finger scroll for scrolling within the document viewer, with inertial scrolling
* The document viewer will resize dynamically depending on the touch device screen size and orientation (portrait or landscape)

Known issues:

* Plugins don't currently work