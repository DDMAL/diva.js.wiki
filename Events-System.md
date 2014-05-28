Diva has a simple publish/subscribe Events system that allows plugins to hook in at certain points in the document viewing process.

If you are writing your own plugins, you will likely want to subscribe to Events to fire functions in your plugin at the appropriate points, and publish Events to allow Diva and other plugins to react to changes made by your plugin.

### Using the Events System ###
#### Publish
    Events.publish(topic, args, scope)

Any arguments (`args`) you supply will be passed to subscribers of the event.
The `scope` argument is optional.

For example, we might want to create an Event for when a new Article is added, and pass the new article to any subscribers:

    Events.publish("ArticleAdded", [article])

#### Subscribe
    Events.subscribe()
For reference, the core of Diva's Events subsystem is located in ```utils.js``` on line 710.

### Core Events ###
Here find a comprehensive list of Events that Diva publishes so far:

    VisiblePageDidChange
    DocumentHasFinishedLoading
    ViewerHasFinishedLoading
    ModeDidSwitch
    ModeHasChanged
    VisiblePageDidChange
    ViewDidSwitch
    ZoomLevelDidChange
    GridRowNumberDidChange
    PageHasLoaded

### plugins/canvas.js ###
    CanvasViewDidHide
    CanvasViewDidActivate