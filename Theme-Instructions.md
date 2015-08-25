This technical document will tell you how to create a reusable Theme that others will be able to use for their Slideshows. Some knowledge of Javascript is required for Theme development.

## Slideshow Overview
A Slideshow initially loads as a blank Theme document in the browser. It then receives data from the system that contains the slide data that should be displayed. The theme should listen for a javascript event containing the slide data, and then use that data to display the content appropriately.

Your theme should listen for the `slideDataReady` javascript event on `document`. This event will contain a `detail` attribute with the actual `slideData` as JSON. Here's an example of the event's `detail.slideData` containing two slides:

    [
       {
          "image" : {
             "url" : "/image/197/6218608231_9d27a5218e_o.jpg"
          }
       },
       {
          "image" : {
             "url" : "/image/198/6975761622_e4a8bec612_k.jpg"
          }
       }
    ]

The `image.url` element is the full-size slide asset that was uploaded by the user.

## Mandatory Callbacks
Please see [[Mandatory Callbacks]] for information about the required Javascript callbacks. **Your theme will not function without implementing the callbacks.**

