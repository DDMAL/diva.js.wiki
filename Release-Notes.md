## 3.0.0
Version 3.0.0 (released Fall 2014) contains many new features and improvements:

* Lots of speed optimizations – Documents load and scroll faster.
* Horizontal orientation – Present the pages in your document side-by-side, or switch to the default vertical page layout.
* Events system – Allows you to pass streaming data from the document viewer into your own website and plugins.
* Improved mobile support – Tap and pinch to navigate through documents.
* Drastically improved and updated documentation.
* Tons of bug fixes (See our [commits](https://github.com/DDMAL/diva.js/commits/master) for more details).

The new version includes many more minor features and bugfixes. In addition, the documentation has been updated and refactored into a concise, useful reference for anyone installing, using, or developing Diva.js.

[Commit tag](https://github.com/DDMAL/diva.js/tree/v3.0.0) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/releases/download/v3.0.0/diva-v3.0.0.zip) :: [Compare to 2.2.3](https://github.com/DDMAL/diva.js/compare/RELEASE-2.2.3...v3.0.0)

### 2.2.3

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-2.2.3) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-2.2.3) :: [Compare to 2.2.2](https://github.com/DDMAL/diva.js/compare/RELEASE-2.2.2...RELEASE-2.2.3)

### 2.2.2

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-2.2.2) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-2.2.2) :: [Compare to 2.2.1](https://github.com/DDMAL/diva.js/compare/RELEASE-2.2.1...RELEASE-2.2.2)

### 2.2.1

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-2.2.1) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-2.2.1) :: [Compare to 2.2.0](https://github.com/DDMAL/diva.js/compare/RELEASE-2.2.0...RELEASE-2.2.1)

### 2.2.0

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-2.2.0) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-2.2.0) :: [Compare to 2.1.0](https://github.com/DDMAL/diva.js/compare/RELEASE-2.1.0...RELEASE-2.2.0)

### 2.1.0
[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-2.1.0) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-2.1.0) :: [Compare to 2.0.1](https://github.com/DDMAL/diva.js/compare/RELEASE-2.0.1...RELEASE-2.1.0)

### 2.0.1

Minor bugfixes

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-2.0.1) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-2.0.1) :: [Compare to 2.0.0](https://github.com/DDMAL/diva.js/compare/RELEASE-2.0.1...RELEASE-2.0.0)

## 2.0.0
Version 2.0 (released Fall 2012) contains many new features and improvements:

 * Support for JPEG2000 images.
 * New plug-in architecture for extending the functionality of Diva without 'hacking' the core.
 * In-browser image manipulation for adjusting brightness, contrast, and page rotation.
 * Speed improvements thanks to fewer calls to the server.
 * A cleaner default interface.
 * Built using LESS for easier style development.
 * Lots and lots of bug-fixes.

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-2.0.0) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-2.0.0) :: [Compare view](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.1...RELEASE-2.0.0)  (compared to v1.1.1)

## 1.1.1
Released August 22, 2011. Minor release with some more bug fixes.

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-1.1.1) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-1.1.1) :: [Compare view](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.0...RELEASE-1.1.1) (compared to 1.1.0)

#### Upgrading
All the changed files should be replaced.  Note that the div element `diva-zoom-slider` was renamed to `diva-slider` (as it is now being used to control both zoom level in document view  and the number of pages per row in grid view). The `pagesPerGridRow` setting was renamed to `pagesPerRow`.

#### Changed files
* [`css/diva.css`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.0...RELEASE-1.1.1#diff-0)
* [`js/diva-min.js`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.0...RELEASE-1.1.1#diff-1)
* [`js/diva-utils.js`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.0...RELEASE-1.1.1#diff-2)
* [`js/diva.js`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.0...RELEASE-1.1.1#diff-3)
* [`process.py`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.0...RELEASE-1.1.1#diff-4)

#### New features
* The zoom slider now has a different purpose within grid view (controls the pages per row instead - partial fix for issue [issue #45](https://github.com/DDMAL/diva.js/issues/45))
* Label for the slider ([issue #47](https://github.com/DDMAL/diva.js/issues/47))

#### Bug fixes
* Page number hash param no longer ignored in grid view ([issue #49](https://github.com/DDMAL/diva.js/issues/49))
* Jump to page in URL thing fixed, no longer breaks the back button by indiscriminantly adding to the browser's history ([issue #31](https://github.com/DDMAL/diva.js/issues/31))

#### Other changes
* Removed some unused portions of code for the pnotify plugin in `js/diva-utils.js`
* Use of string formatting instead of concatenation in `process.py`

#### Known issues and open feature requests
* Option to switch orientation ([issue #4](https://github.com/DDMAL/diva.js/issues/4))
* Sidebar showing thumbnails of images ([issue #16](https://github.com/DDMAL/diva.js/issues/16))
* Ctrl + zooming doesn't work in Firefox on Mac ([issue #19](https://github.com/DDMAL/diva.js/issues/19))
* JPEG2000/Djakota support ([issue #20](https://github.com/DDMAL/diva.js/issues/20))
* IE support ([issue #21](https://github.com/DDMAL/diva.js/issues/21))
* Skipping pages that do not need to be loaded ([issue #38](https://github.com/DDMAL/diva.js/issues/38))
* Spread view - recto/verso options need to be implemented ([issue #45](https://github.com/DDMAL/diva.js/issues/45))
* Page number updating in grid view buggy ([issue #48](https://github.com/DDMAL/diva.js/issues/48))

## 1.1.0
Released August 4, 2011. Minor release, new features + some bug fixes.

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-1.1.0) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-1.1.0) :: [Compare view](https://github.com/DDMAL/diva.js/compare/RELEASE-1.1.0...RELEASE-1.0) (compared to [[1.0.0]])

#### Upgrading

The changes to the HTML files are primarily for passing w3c validation and can be skipped. All other files should be replaced/added.
#### New files
* [`img/grid.png`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-4)
* [`js/diva-tests.js`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-6)
* [`tests.html`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-10)

#### Changed files
* [`css/diva.css`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-0)
* [`css/pnotify.css`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-1)
* [`double.html`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-2)
* [`example.html`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-3)
* [`js/diva-min.js`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-5)
* [`js/diva-utils.js`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-7)
* [`js/diva.js`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-8)
* [`php/divaserve.php`](https://github.com/DDMAL/diva.js/compare/RELEASE-1.0...RELEASE-1.1.0#diff-9)

#### New features
* Hash parameters in the URL, for specifying the page number, zoom level, grid view and fullscreen mode ([issue #31](https://github.com/DDMAL/diva.js/issues/31))
* More callback functions: onReady, onFullscreen
* More public functions: zoomIn() and zoomOut(), with an optional callback function, and inViewport() for checking if something (e.g. a highlight box) on a page is visible
* Grid view, with the number of pages to display per row configurable upon instantiation ([issue #24](https://github.com/DDMAL/diva.js/issues/24))
* Configurable viewport margin for smoother scrolling ([issue #44](https://github.com/DDMAL/diva.js/issues/44))
* Better mobile safari detection and panel dimension adjustment (tested on the iPad and iPhone)

#### Bug fixes
* The "go to page" input box is now part of an actual form, enabling the use of the enter key for easier form submission ([issue #39](https://github.com/DDMAL/diva.js/issues/39))
* Added bounds checking within handleZoom(), so that you can't zoom in or out more than you're supposed to
* Better horizontal scrolling support using the "go to page" feature ([issue #40](https://github.com/DDMAL/diva.js/issues/40))
* Now listens to window resize events while in fullscreen mode and adjusts the page dimensions/recenters pages accordingly ([issue #41](https://github.com/DDMAL/diva.js/issues/41))

#### Other changes

* Unit tests (with QUnit)
* Passes w3c validation
* executeCallback() helper function for easier execution of callback functions
* Better handling of invalid zoom levels in divaserve.php
* Refactoring of ajaxRequest() function (split up into multiple functions)
* Improved method of centering pages (using left: 50% and margin-left instead of using the maximum width among all the pages)

#### Known issues and open feature requests
* Back button does not behave as expected ([issue #31](https://github.com/DDMAL/diva.js/issues/31))
* Option to switch orientation ([issue #4](https://github.com/DDMAL/diva.js/issues/4))
* Sidebar showing thumbnails of images ([issue #16](https://github.com/DDMAL/diva.js/issues/16))
* JPEG2000/Djakota support ([issue #20](https://github.com/DDMAL/diva.js/issues/20))
* IE support ([issue #21](https://github.com/DDMAL/diva.js/issues/21))
* Spread view ([issue #45](https://github.com/DDMAL/diva.js/issues/45))
* Skipping pages that do not need to be loaded ([issue #38](https://github.com/DDMAL/diva.js/issues/38))

## 1.0.0
Released June 6, 2011.

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-1.0) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-1.0) :: [Compare view](https://github.com/DDMAL/diva.js/compare/cbe170ceb8020723f2b31bf2c36f44371daa08c5...RELEASE-1.0) (compared to the initial commit)