> **This page is a work in progress.**

Here you will find information about how to integrate Diva into existing websites.
# Layout
## A note about Diva's CSS
Generally, CSS **classes** control the base styles of all Diva instances at once, while **IDs** control different styles for each instance. If you look at the HTML in your browser's inspector, you'll notice that classes look like `.diva-outer`, while IDs look like `#1-diva-outer`. The ID prefix allows you to control the styles of each Diva instance separately if you have multiple instances on the same page.

## Settings
Here is a selection of settings that you may wish to change in order to successfully integrate Diva with your page layout.
#### blockMobileMove
#### contained
#### enableAutoHeight
*  Required: No
*  Default value: `false`

This setting controls automatic height detection.

When enableAutoHeight is set to false, Diva will not dynamically resize based on the height of the window (only outside of fullscreen mode; the document viewer will always dynamically resize in fullscreen mode). You can set Diva's height by setting the `height` property of the `.diva-outer` class in your CSS. Currently, using percentage heights is unsupported because of the way the `#diva-inner` element works.

When enableAutoHeight is set to true, Diva will dynamically resize to maintain its initial proportion to the window height. Enabling automatic height detection is only recommended if the viewer is the only element on the page, or if there is nothing beneath it. Consequently, this is disabled by default.

#### enableAutoWidth
*  Required: No
*  Default value: `true`

This setting controls automatic width detection. When **enableAutoWidth** is set to true, Diva dynamically resizes to maintain its initial proportion relative to the browser window size. If the outer container has no `width` CSS property, this means the Diva element will fill the browser window width, with a margin determined by [viewerWidthPadding](#viewerwidthpadding).

When **enableAutoWidth** is set to false, Diva simply fills its parent element. You can then control Diva's width easily by setting the `width` CSS property on the Diva element. For example, to control the width of Diva in the demo (and center it on the page using `margin: auto`), our CSS would look like this:

    #diva-wrapper {
        width: 800px;
        margin: 0 auto;
    }

You can also use percentage values.

#### enableAutoTitle
*  Required: No
*  Default value: `true`

If set to true, a div element with id ?-diva-title (where ? is the number of the document viewer, 1-indexed) will be created as the first child of the wrapper element (the element that the document viewer is created upon), and that div will contain the title of the document. This probably only needs to be set to false if you don't want the title to appear at all, or want it to appear somewhere completely different in the document, or want to add something before or after the title; for the latter cases, you can get the title of the document using the getItemTitle() method. If you just want to change the appearance of the title you can easily do so through CSS, by targeting the `.diva-title` class.

#### viewerHeightPadding
#### viewerWidthPadding

## CSS
#### Styles on the containing element