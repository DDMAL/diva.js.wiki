> **This page is a work in progress.**

Here you will find information about how to integrate Diva into existing websites.
# Layout
## A note about Diva's CSS
Generally, CSS **classes** control the base styles of all Diva instances at once, while **IDs** control different styles for each instance. If you look at the HTML in your browser's inspector, you'll notice that classes look like `.diva-outer`, while IDs look like `#1-diva-outer`. The ID prefix allows you to control the styles of each Diva instance separately if you have multiple instances on the same page.

## Settings
Here is a selection of settings that you may wish to change in order to fully integrate Diva with your website.

#### blockMobileMove

*   Required: No
*   Default value: `true`

By default, users viewing the document from a touch device (e.g. an iPad) are unable to move the webpage, to give it more of an app-like feel. This also results in users being unable to scroll the page, which is fine if the document viewer is the only element on the page; if this is not the case, then this behaviour is undesired, in which case it can be disabled by setting `blockMobileMove` to false.

#### enableAutoHeight
*  Required: No
*  Default value: `false`

This setting controls automatic height detection.

If set to false, the document viewer will not dynamically resize based on the height of the window if you use a pixel dimension in your CSS. You can use a pixel measurement or percentage measurement in your CSS; if you use a percentage, make sure that the Diva element's parent element has a determinate height. Enabling automatic height detection is only recommended if the viewer is the only element on the page, or if there is nothing beneath it. Consequently, this is disabled by default.

Regardless of this setting, the document viewer will always fill the window in fullscreen mode.

#### enableAutoWidth
*  Required: No
*  Default value: `true`

This setting controls automatic width detection. When **enableAutoWidth** is set to true, Diva dynamically resizes to maintain its initial proportion relative to the browser window size. If the outer container has no `width` CSS property, this means the Diva element will fill the browser window width, with a margin determined by [viewerWidthPadding](#viewerwidthpadding).

When **enableAutoWidth** is set to false, Diva simply fills its parent element. You can then control Diva's width easily by setting the `width` CSS property on the Diva element. For example, to control the width of Diva in the demo (and center it on the page using `margin: auto`), our CSS would look like this:

```css
#diva-wrapper {
    width: 800px;
    margin: 0 auto;
}
```

You can also use percentage values.

#### enableAutoTitle
*  Required: No
*  Default value: `true`

If set to true, a div element containing the title of the document, with id `?-diva-title` (where ? is the number of the document viewer, 1-indexed), will be created as the first child of the wrapper element. This only needs to be set to false if you don't want the title to appear, if you want it to appear somewhere completely different in the document, or want to add something before or after the title; for the latter cases, you can get the title of the document using the `getItemTitle()` method. If you just want to change the appearance of the title you can easily do so through CSS, by targeting the `.diva-title` class.

#### enableKeyScroll

*   Required: No
*   Default value: `true`
*   Comment (in the code): Captures scrolling using the arrow and page up/down keys regardless of page 
focus. When off, defers to default browser scrolling behavior.

When set to true, the user can scroll down through the document by using the arrow, page up, and page down keys anywhere on the page. This overrides the default arrow and page up/down keys behaviour of scrolling the page (as opposed to the document viewer), and can be disabled if desired (i.e. if there is other content on the webpage that the user may wish to scroll).

#### enableSpaceScroll

*   Required: No
*   Default value: `false`
*   Comment (in the code): Scrolling down by pressing the space key

When set to true, pressing the spacebar scrolls the document viewer rather than the entire webpage.

#### viewerHeightPadding

*   **Required:** No
*   **Default value:** 15
*   **Comment (in the code):** Vertical padding when resizing the viewer, if enableAutoHeight is set

When [`enableAutoHeight`](#enableautoheight) is true, this setting determines the amount of vertical padding on the bottom of the viewer pane.

#### viewerWidthPadding

*   **Required:** No
*   **Default value:** 30
*   **Comment (in the code):** Horizontal padding when resizing the viewer, if enableAutoHeight is set

When [`enableAutoWidth`](#enableautowidth) is true, this setting determines the amount of horizontal padding on either side of the viewer pane.

## CSS
The easiest way to integrate Diva into your website is to add CSS styles after importing the existing Diva.js stylesheet. If you would like to control the default styles, you may either edit the `build/css/diva.css` file, or [edit and build from the LESS source](#build-process) if you need more power and control.

#### Build process
The CSS for the document viewer is compiled from a [LESS](http://lesscss.org/) stylesheet, enabling nesting of styles and other features. If you wish to edit the LESS source, edit the stylesheets in `source/css`, then compile `imports.less` to `build/css/diva.css`. You can easily build the LESS styles and copy them to the `build` directory by running `./build.sh less` from the project root.