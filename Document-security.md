Some organizations may wish to present their documents online for viewing, but prevent users from downloading high-quality versions of these images. This page explains some of the tradeoffs and techniques for enhancing document security, and is provided so that our users can understand their options for viewing their image collections online.

# How Diva serves images

High-resolution images in Diva are served by requesting smaller image regions ("tiles") of the larger page, and serving only the regions of the image that the user is currently viewing. This means that all other pages, or even regions of a large image, are not downloaded until the user scrolls to that part of the document.

The tiled image serving is accomplished using the IIP Image Server, which takes a URL from the client and serves out an image corresponding to that request. Consider the following URL:

`http://example.com/fcgi-bin/iipsrv.fcgi?FIF=/images/book/001.tif&JTL=3,3`

This URL gives the path to the IIP Image Server software (`/fcgi-bin/iipsrv.fcg`), with the path to the pre-tiled image (`FIF=/images/book/001.tif`) and the tile region of the image to serve (`JTL=3,3`). This region corresponds to the fourth zoom level, fourth tile (zoom levels and images are numbered beginning at zero).

This means that the images that Diva serves as tiled images (in scroll and zoom mode) are "chopped up" versions of the full image, which makes it difficult (but not impossible) to download the full image. A person wanting access to the full image would have to re-assemble it from all the tiles.

However, IIP also allows serving non-tiled versions of the same images. Consider this URL:

`http://example.com/fcgi-bin/iipsrv.fcgi?FIF=/images/book/001.tif&HEI=291&CVT=JPG`

Note the `HEI=291&CVT=JPG` arguments. This instructs IIP to serve out the full image, resize it to 291 pixels high, and serve it as a JPEG image. This will load the full, untiled image in the user's browser, giving them access to the full page image. In Diva, this is used extensively in the grid view, canvas view, and download plugins.

For site administrators wanting users to view their images, but not download them, this opens up a means of accessing the full quality image. While users will need to do this one at a time for the full document, it is possible to write a "scraper" that will automatically harvest all the images from a document.

