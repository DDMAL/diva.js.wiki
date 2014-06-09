Diva has a publish/subscribe Events system that allows plugins to hook in at certain points in the document viewing process.

If you are writing your own plugins, you will likely want to subscribe to Events to fire functions in your plugin at the appropriate points, and publish Events to allow Diva and other plugins to react to changes made by your plugin.

## Using the Events System ##
### Publish
    diva.Events.publish(topic, args, scope)

Any arguments (`args`) you supply will be passed to subscribers of the event. Arguments must be passed in as an array.

The `scope` argument is optional. Using the `scope` argument, you may supply an Object (for example, the default `this`) within which the Event can be subscribed to.

For example, we might want to create an Event for when a new page has loaded, and pass the new page index, filename, and selector (stored in the variables pageIndex, filename, and pageSelector respectively) to any subscribers:

    diva.Events.publish("PageDidLoad", [pageIndex, filename, pageSelector])

### Subscribe
    diva.Events.subscribe(topic, callback)

In our PageDidLoad example, we might want to call a function every time a page has loaded:

    diva.Events.subscribe("PageDidLoad", highlight)

In the instance above, `highlight(pageIndex, filename, pageSelector)` will be called every time a page loads. This is because the PageDidLoad event publishes `[pageIndex, filename, pageSelector]`. For a list of default events and what they publish, see [Core Events](#core-events).

`diva.Events.subscribe` returns a `handle` that we can use when unsubscribing from the Event.

### Unsubscribe and Event Handlers
    diva.Events.unsubscribe(handle, completely)

The `handle` argument is an array of the form `[topic, callback]`. In our PageDidLoad example, this array would look like `["PageDidLoad", highlight]`. We can pass the handle in manually, or we can use the handle returned by `diva.Events.subscribe`.

For example, when subscribing, we could write:

    var myHandle = diva.Events.subscribe("PageDidLoad", highlight)

Then to unsubscribe from the same event:

    diva.Events.unsubscribe(myHandle)

(For further reference, the core of Diva's Events subsystem is located in `utils.js` on line 700.)

## Core Events ##
Here find a comprehensive list of Events that Diva publishes so far. Subscribe to these in your plugin, and/or fork `diva.js/develop` and add more! 

    DocumentDidLoad [settings.lastPageLoaded, fileName]
    ViewerDidLoad [settings]
    PageWillLoad [pageIndex, filename, pageSelector]
    PageDidLoad [pageIndex, filename, pageSelector]
    ModeDidSwitch [settings.inFullscreen]
    ViewDidSwitch [settings.inGrid]
    VisiblePageDidChange [pageToConsider, filename]
    ZoomLevelDidChange [null]
    ViewerDidZoomIn [z] (new zoom level)
    ViewerDidZoomOut [z] (new zoom level)
    GridRowNumberDidChange [null]
    ViewerDidScroll [settings.topScrollSoFar]
    ViewerDidScrollUp  [settings.topScrollSoFar]
    ViewerDidScrollDown [settings.topScrollSoFar]
    ViewerDidJump [pageIndex]

### plugins/highlight.js
#### HighlightCompleted
If the highlight plugin is loaded, this event fires when the highlight function has finished highlighting the current page. The highlight function is called every time the current page changes, regardless of whether there is anything to be highlighted on the current page (it is itself subscribed to the **PageWillLoad** event).

### plugins/canvas.js
    CanvasViewDidHide
    CanvasViewDidActivate