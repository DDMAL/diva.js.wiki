## 3.0

## 2.x

### 1.1.0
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

### 1.0.0
Released June 6, 2011.

[Commit tag](https://github.com/DDMAL/diva.js/tree/RELEASE-1.0) :: [Download link (ZIP)](https://github.com/DDMAL/diva.js/zipball/RELEASE-1.0) :: [Compare view](https://github.com/DDMAL/diva.js/compare/cbe170ceb8020723f2b31bf2c36f44371daa08c5...RELEASE-1.0) (compared to the initial commit)