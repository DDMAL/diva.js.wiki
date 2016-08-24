This page contains information and notes on how some of the internal functions of Diva work. If you wish to get started with developing Diva, read on.

## Table of Contents
*   [Tools](#tools)
*   [Debugging setup](#debugging-setup)
*   [Container IDs](#container-ids)
*   [Data received through AJAX request](#data-received-through-ajax-request)
*   [Virtual rendering](#virtual-rendering)
*   [loadRow image sizing](#loadrow-image-sizing)
*   [Panel size changes](#panel-size-changes)

## Tools

Starting with Diva.js 4.0, we're using [gulp](https://github.com/gulpjs/gulp) as our build system. See [[Installation#building-from-source]] for the commands available for common development tasks.
Diva 5.0 brings with it [Webpack](https://webpack.github.io/) which is used on top of gulp to generate an AMD and CommonJS compatible object, as well as making the 'diva' object accessible as a global variable.

## Debugging setup

Also starting with 4.0, we've included source maps so that when the compiled Javascript (via [UglifyJS](https://github.com/mishoo/UglifyJS)) and CSS (via [LESS](http://lesscss.org/)) are loaded into a browser with debugging capabilities, the original source is displayed in the elements panel and console.

Sometimes, it is still necessary to work with the original source (i.e. when one wishes to evaluate functions by their full name in the console when paused on a breakpoint.) Since the build process compiles several source files into `diva.min.js`, you'll need to include more than just `diva.js` in your `<head>`.

In order to do this, you may wish to create a new HTML file based off of [`demo/diva/single.html`](https://github.com/DDMAL/diva.js/blob/develop/demo/diva/single.html). To include the full sources, the head of your HTML file should look like this:

```html
<head>
    <meta charset="utf-8" />
    <title>Diva.js Demo Page</title>
    <link rel="stylesheet" href="/css/diva.css" />
    <!--[if IE]>
    <script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
    <![endif]-->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
    <script src="/js/diva.js"></script>
</head>
```
Critically, we've replaced `diva.min.js` with `diva.js`. For CSS debugging, we've replaced `diva.min.css` with `diva.css`.

Once you have the source files included as above, you can run `gulp develop` and a webserver that auto-reloads the minified code upon changes will be started at `http://localhost:9001`.

Now, since the unminified source is included, errors and `console.log` statements will print out with the correct line numbers in the console, and you can click on the line number to explore the source code or set breakpoints using the debugging tools.

## Container IDs

In order to allow more than one document viewer on a single page, we use the `$.generateId` plugin (included in `diva.js`) to generate a prefix for the IDs of the elements of the document viewer. The first document viewer instantiated on the page will have an ID prefix of `diva-1`, the second `diva-2`, and so on.

To target all instances of a specific type of element using CSS, you can use `$=` (i.e., ends with). For example, to make the text within all title elements grey, you could do something like this:

```css
div[id$=diva-title] {
    color: #CCC;
}
```

A better alternative, however, would be to use target elements using their classes. In the example above, the class name would be `.diva-title`.

## Data received through AJAX request

The following data is returned through each AJAX request for [[`objectData`|Settings#objectdata]] (or shimmed from a IIIF manifest if you are using IIIF):

*    `item_title`: The title of the document, as derived from the image directory name. The title is derived by substituting spaces for hyphens and then applying title case. For example,
```
this-is-an-image-directory-name
```
would result in a title of `This Is An Image Directory Name`.

*    `dims`: An array holding information related to the dimensions of the document. Contains the following information:
    *    `a_hei`: The average height of all the images. This is used for calculating the vertical padding if [[`settings.adaptivePadding`|Settings#adaptivepadding]] is enabled.
    *    `a_wid`: The average width of all the images. This is used for calculating the horizontal padding if [[`settings.adaptivePadding`|Settings#adaptivepadding]] is enabled.
    *    `mx_h`: The maximum height among all the images. Not actually used at the moment.
    *    `mx_w`: The maximum width among all the images. Necessary for calculating left offsets for each page (i.e. left and right padding).
    *    `t_hei`: The total height of all the images stacked together, vertically. Necessary for calculating the total height of the containing element.
    *    `t_wid`: The total width of all the images stacked together, horizontally.

*    `max_zoom`: the lowest maximum zoom level among all the pages of the document. The usage of this variable is explained in [the section below](#maximum-zoom-level-calculations)

*    `pgs`: An array holding the data for all the pages in the document. See the explanation for the `pages` array in the [[Settings documentation|Settings#pages]] for more information.

The contents of the `pgs` array should be sorted according on their filename prior to the request, and returned in a sorted order, so that the user doesn't have to wait for it to be dynamically sorted.

## Virtual rendering

The first versions of diva.js worked like this: all the pages were loaded initially, but as blank images, and were only replaced with the actual tiles once they entered the viewport. However, not only did this result in an initial load time of several seconds, it also made scrolling fairly slow, especially once a large portion of the document had been loaded in the browser's memory. In the search for alternatives, I came across [SlickGrid](https://github.com/mleibman/SlickGrid), whose  implementation of virtual rendering resulted in an extremely fast way to page through large datasets, and managed to implement a similar technique in diva.js, whereby pages that were scrolled out of the viewport are deleted from the DOM, and pages that should be visible in the viewport are appended to it. This considerably speeded up initial load time and scrolling speed, and resulted in improved memory handling within the browser. Although the use of this technique should not affect ordinary installation and usage, the knowledge that it is being used might be important should it be necessary to make any edits to the appending/deleting functions. See [[Private Functions]] for more.

As of Diva 5.0, image tiles are requested once they enter the viewport and are rendered on a canvas. Those images are cached, and can thus be reloaded from memory instead of creating a new server request to re-acquire them.

## loadRow image sizing

When requesting images for grid mode within `loadRow`, images are requested at a particular height, and the full image is always returned, instead of disparate tiles (as in loadPage). However, the height of the images returned by IIPImage is often one or two pixels less than the requested height. This results in an unseemly white border along the bottom and right edges. To counter this, the requested height is 2 pixels greater than it should be, which should result in an image that may be cut off vertically by a few pixels but which will not be too short to fill the container. This appears to be an issue with IIPImage and the way image dimensions are calculated, so this workaround will have to do for now.

The above does not apply to versions of Diva >= 5.0.0, since there is no more `loadRow` and both the height and width of images tiles are specified in the requests.

## Panel size changes

As noted in [#235](https://github.com/DDMAL/diva.js/issues/235), the adjustBrowserDims/updatePanelSize function can not be called dynamically when an element is resized, as jQuery doesn't support that without creating a custom setTimeout and seeing if the size of the element has changed. Our workaround for this, as of [f21c0c7](https://github.com/DDMAL/diva.js/commit/f21c0c7c17fce2e23d8d56b0a76f428ebfed8f8c), is to create a Diva event called `PanelSizeDidChange` that will serve as an automatic call to the private adjustBrowserDims/updatePanelSize function. This will force the panel size to update so that all internal functions relying on it will respond with correct values; external code can be hooked off this event as well.