> **This page is a work in progress.**

Here you will find information on how to integrate Diva into existing websites.

# Layout

## Settings
#### blockMobileMove
#### contained
#### enableAutoHeight
#### enableAutoWidth
*  Required: No
*  Default value: `true`

When **enableAutoWidth** is set to `true`, Diva resizes itself to maintain its initial proportion relative to the browser window size. If the outer container has no `width` CSS property, this means the Diva element will fill the browser window width, with a margin determined by [viewerWidthPadding](#viewerwidthpadding).

When **enableAutoWidth** is set to `false`, Diva simply fills its parent element. You can then control Diva's width easily by setting the `width` CSS property on the Diva element. For example, to control the width of Diva in the demo (and center it on the page using `margin: auto`), our CSS would look like this (you can also use percentage values):

    #diva-wrapper {
        width: 800px;
        margin: 0 auto;
    }



#### enableAutoTitle
#### viewerHeightPadding
#### viewerWidthPadding

## CSS
#### Styles on the containing element