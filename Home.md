TABLE OF CONTENTS
----------------

*    [Description](#description)
*    [Usage instructions](#usage-instructions)
  *  [[JPEG 2000 Encoding]]
  *  [[Plugins]]
*    [Setup and installation](#setup-and-installation)
*    [Process](#process)
*    [Code documentation](#code-documentation)
*    [Development notes](#development-notes)
*    [[Document security]]
*    [FAQs](#faqs)

<a name="wiki-description"></a>
Description
-------------
Diva.js (Document Image Viewer with AJAX) is a Javascript frontend for viewing documents, designed to work with digital libraries to present multi-page documents as a single, continuous item. Using "lazy loading" methods for loading parts of a document on demand, it presents a quick and efficient way of displaying hundreds (or even thousands) of high-resolution page images from digitized books and other documents on a single web page.

Version 2.0 (released Fall 2012) contains many new features and improvements:

 * Support for JPEG2000 images.
 * New plug-in architecture for extending the functionality of Diva without 'hacking' the core.
 * In-browser image manipulation for adjusting brightness, contrast, and page rotation.
 * Speed improvements thanks to fewer calls to the server.
 * A cleaner default interface.
 * Built using LESS for easier style development.
 * Lots and lots of bug-fixes (See our commits for more details).

<a name="wiki-usage-instructions"></a>
[[Usage instructions]]
----------------------

To browse through the pages within a document, simply scroll through the document panel using the scrollwheel, the scrollbar, the arrow keys or the page up/page down keys. To zoom in, either move the slider to the right or double-click the document viewer. To zoom out, move the slider to the left or hold control while double-clicking the document viewer. You can enter and subsequently exit fullscreen mode by clicking the icon in the top left corner.

For more, including usage instructions on touch devices, see the [[Usage instructions]].

You can find a demo running at <http://ddmal.music.mcgill.ca/diva/examples>.

<a name="wiki-setup-and-installation"></a>
[[Setup and installation|Installation]]
----------------------
There are three main components to a diva.js install:

*   The [IIPImage](http://iipimage.sourceforge.net/) installation, which will serve the images of the pages of the documents
*   The PHP script, which will obtain the dimensions of the images, perform some calculations, then return the JSON data containing information about the images at the requested zoom level
*   The frontend for the document viewer, created using the diva.js jQuery plugin
*   (Optional) A Memcached installation for caching the output from the tile server and the divaserve.php script.

For a complete guide, see [[Installation]].

<a name="wiki-process"></a>
[[Process]]
-----------
This is a brief explanation of how the process works. For a more comprehensive overview of what exactly is happening when you request a document, see [[Process]].

1.	The user loads the document viewer page, with a specific document being requested (as a GET variable, or as a flat page).
2.	The viewer sends an AJAX request to a PHP script with the desired document ID and the initial zoom level (2 by default).
3.	The PHP script returns a JSON response containing information (mainly page dimensions) about the desired document at the given zoom.
4.	The viewer code then constructs the document viewer from the data, positioning the images as it sees fit.
5.	The images themselves are then served by the IIPImage server, which can be on a different domain; IIPImage simply takes the pyramidal .tiff images hosted on the server and slices them into tiles, to improve loading speeds or something.
6.	Only pages that are near the viewport are loaded initially, but any time a user scrolls somewhere or attempts to go to a page, more will load as necessary.
7.     If the user wants to zoom in or out, a new AJAX request is fired, with the new zoom level, and the images are reloaded again.

<a name="wiki-code-documentation"></a>
[[Code documentation]]
----------------------
If you need a more thorough explanation of the code than what's offered in the comments, check out the [[Code documentation]]. There, you will find documentation on each function - parameters, return value, purpose - and on each of the settings. See the next section for documentation on known bugs and issues to watch out for that will be relevant if you're going to be making any modifications to the code.

<a name="wiki-development-notes"></a>
[[Development notes]]
---------------------
There are a few things that you may need to watch out for if you're going to be altering the code - strange workarounds that aren't fully explained in the comments, unexpected behaviour, straight-out bugs, etc. These have been documented as thoroughly as possible in the [[Development notes]].

For a list of known and past issues, check out the [issue tracker](/DDMAL/diva.js/issues).

<a name="wiki-faqs"></a>
[[FAQs]]
-----------------------------------
For answers to some frequently asked questions, see the [[FAQs]].