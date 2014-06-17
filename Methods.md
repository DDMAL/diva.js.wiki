> **This documentation is in progress.**

## Public Methods

You can call these public methods on a diva instance using jQuery, as below. This code returns the Diva instance instantiated on the `<div>` element with ID `#diva-wrapper`:
```
$('#diva-wrapper').data('diva')
```

```
destroy
enterFullscreenMode
enterGridView
getCurrentPage
getCurrentPageDimensionsAtCurrentZoomLevel
getCurrentPageFilename
getCurrentPageIndex
getCurrentPageNumber
getCurrentURL
getInstanceId
getInstanceSelector
getItemTitle
getMaxZoomLevel
getMaxZoom
getMinZoomLevel
getNumberOfPage
getPageDimensionsAtZoomLevel
getPageIndex
getSettings
getState
getURLHash
getZoomLevel
gotoPageByIndex
gotoPageByName
gotoPageByNumber
highlightOnPage
highlightOnPages
inViewport
isReady
leaveFullscreenMode
leaveGridView
removeHighlightsOnPage
resetHighlights
setState
setZoomLevel
toggleFullscreenMode
toggleGridView
zoomIn
zoomOut
```