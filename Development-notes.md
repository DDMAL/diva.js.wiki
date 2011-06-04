Development notes
=================

Here are some notes related to the development of the document viewer.

## Virtual rendering ##

The first versions of diva.js worked like this: all the pages were loaded initially, but as blank images, and were only replaced with the actual tiles once they entered the viewport. However, not only did this result in an initial load time of several seconds, it also made scrolling fairly slow, especially once a large portion of the document had been loaded in the browser's memory. In the search for alternatives, I came across [SlickGrid](https://github.com/mleibman/SlickGrid), whose  implementation of virtual rendering resulted in an extremely fast way to page through large datasets, and managed to implement a similar technique in diva.js, whereby pages that were scrolled out of the viewport are deleted from the DOM, and pages that should be visible in the viewport are appended to it. This considerably speeded up initial load time and scrolling speed, and resulted in improved memory handling within the browser. Although the use of this technique should not affect ordinary installation and usage, the knowledge that it us being used might be important should it be necessary to make any edits to the appending/deleting functions. See [[Code documentation]] for more.

<a name="varying-max-zoom"></a>
## Documents with a varying max zoom ##

Each document is tied to a specific maximum zoom level. This value is used in calculations, and must be given accurately. Usually, it's easy to determine the maximum zoom level of an item, and that value will typically be the same for all the pages of a document. If this isn't the case, it may be necessary to resize the images that have higher max zooms - see [this python script](https://gist.github.com/968934#file_resize.py) for an example of how it can be done.

Here's an example of how this might arise: let's say a document has 100 images. 50 of them have a height and width of 2040 pixels. The other 50 have a height and width of 2056 pixels. The first 50 will have 4 levels of zoom, with the max zoom level being 3. The last 50 will have 5 levels of zoom, with the max zoom level being 4. This is because with the small images, the zoom dimensions are as follows: `2040x2040, 1020x1020, 510x510, 255x255` where `255x255` is smaller than one tile and thus is the lowest zoom level. However, for the larger images, the zoom dimensions are `2056x2056, 1028x1028, 514x514, 257x257, 128x128` and as `257x257` is larger than can fit in one tile, another zoom level is needed. Explain this better later. There might be a way of automatically checking for this and resizing the images in a document correspondingly, but I've just been testing out every document with the document viewer and then resizing as needed if there are any visual inconsistencies (pretty easy to spot).

## Console ##

The console is a great developer's tool - just do `console.log("Testing to see if this prints out");` to print debugging statements as you would in other languages. However, some browsers that don't have a console (such as Firefox when Firebug is not opened) may refuse to run the Javascript at all if `console` is referenced, so make sure console is opened if you're doing any debugging. Pretty obvious, but easy to forget.

## Same-origin policy for AJAX requests ##

In general, the AJAX request needs to be made within the same domain. For instance, if your document viewer is located at `http://www.yourdomain.com/viewer.php`, then the JSON-outputting script must also be on the `http://www.yourdomain.com` domain. There are, however, workarounds for this. For instance, the use of proxy_pass (within your webserver) to proxy all requests for a certain URI (for example, /ajax/) to a different domain should generally work. Other workarounds are possible as well and will be provided later (for those who don't have the viewer client and the script returning the image data on the same server/port). The use of a JSONP callback was also considered but then dropped because it led to truncating data, which broke the viewer. 

## DragScrollable plugin ##

To make only the selected element drag-scrollable, set `acceptPropagatedEvents` to false; otherwise, if you want all children of that element (the images, for instance) to be drag-scrollable as well, set `acceptPropagatedEvents` to true. 

## Asynchronicity ##

As is obvious from the name, AJAX requests are asynchronous. That means that anything that depends on the request being complete has to be put in the success callback function. For instance, if one wanted to append something to the document (e.g. put an image at the very end of the document) it would have to be put in the success function, probably near the end. If one were to do something like this

```javascript
ajaxRequest(2); // call the AJAX request with zoom 2
doSomethingAfterAjaxRequest(); // call a random method after the AJAX request (not really)
```

then `doSomethingAfterAjaxRequest()` will probably be executed before the AJAX request is even complete, which is not the intended behaviour. Instead, one could do this:

```javascript
var ajaxRequest = function(zoomLevel) {
    $.ajax({
        ...
        success: function(data) { // success callback function
            ...
            doSomethingAfterAjaxRequest(); // call a random method after the AJAX request (really)
        }
    });
};
```

## Extending the jQuery namespace ##

In order to write individual methods for diva.js without having to either pollute jQuery's plugin namespace or accept method calls through the first parameter of the plugin call, a template from [Virgen Technologies - Building an Object-Oriented jQuery plugin] was used. This way, the methods and variables are not global, but are still easily accessible. See the link for more information.
<a name="ajax-request"></a>
## Data received through AJAX request ##

The following data is returned through each AJAX request:

*    `item_title`: The title of the document. Displayed at the top of the page.
*    `dims`: An array holding information related to the dimensions of the document. Contains the following information:
    *    `a_hei`: The average height of all the images. Not sure why this is necessary.
    *    `a_wid`: The average width of all the images. Not sure why this is necessary either.
    *    `mx_h`: The maximum height among all the images. Not actually used.
    *    `mx_w`: The maximum width among all the images. Necessary for calculating left offsets for each page (i.e. left and right padding).
    *    `t_hei`: The total height of all the images stacked together, vertically. Necessary for calculating the total height of the containing element.
    *    `t_wid`: The total width of all the images stacked together, horizontally. Not used at the moment but will be used once there is an option to switch orientation.
*    `pgs`: An array holding the data for all the pages in the document. See the explanation for the `pages` array in the [code documentation](Code documentation#pages) for more.

The contents of the `pgs` array should be sorted chronologically - based on their filename - prior to the request, and returned in a sorted order, so that the user doesn't have to wait for it to be dynamically sorted.

## Compiling a minified version ##

We have used the [YUI compressor](http://developer.yahoo.com/yui/compressor/) to create the minified file, `diva-min.js`. This contains both diva.js and diva-utils.js.

`cat diva-utils.js diva.js > diva-full.js && yuicompressor --preserve-semi diva-full.js > diva-min.js && rm diva-full.js`
