> **This page is a work in progress.**

Here you will find information on how to integrate Diva into existing websites.
# Layout
## Settings
Here is a selection of settings that you may wish to change in order to successfully integrate Diva with your page layout.
#### blockMobileMove
#### contained
#### enableAutoHeight
*  Required: No
*  Default value: `false`

This setting controls automatic height detection.

When enableAutoHeight is set to false, Diva will not dynamically resize based on the height of the window (only outside of fullscreen mode; the document viewer will always dynamically resize in fullscreen mode).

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
#### viewerHeightPadding
#### viewerWidthPadding

## CSS
#### Styles on the containing element