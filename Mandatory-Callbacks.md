These Javascript callback requirements apply to both Themes and Foldershows. Your Theme or Foldershow must use these provided JavaScript callbacks to let the system know that the presentation is functioning correctly and that slides are being displayed. It must also signal when it is done displaying the slides so that the system can move on to the next presentation. **If your presentation fails to do the callbacks it will marked as a malfunctioning slideshow and not be played again until it is fixed.**

* Your Theme or Foldershow should call `GrowingPanes.keepAlive()` every time new content is displayed on the screen, or not less than once every 30 seconds (default slide timeout). Here's the simplest possible thing you could embed in your HTML file to call the callback once every 10 seconds:
```html
    <script>
        setInterval(function() {
            GrowingPanes.keepAlive()
        }, 10000)
    </script>
```
However, this defeats the purpose of the callback, which is to ensure that static images do not stay on the screen too long. Your code should call `keepAlive` only when the content on the screen has changed, like when you advance slides. This is what the built-in slideshow themes do.
* Your Theme or Foldershow must call `GrowingPanes.done()` when it has finished displaying content and the system should move on to the next presentation.  Here's the simplest possible thing you could embed in your HTML file to call the callback after 90 seconds:
```html
    <script>
        setTimeout(function() {
            GrowingPanes.done()
        }, 90000)
    </script>
```
However, this defeats the purpose of the callback, which is to ensure that one presentation does not stay on the screen too long. Your code should call `done` when your presentation has reached the end of its content, like after displaying the last slide in a slideshow. This is what the built-in slideshow themes do.

The GrowingPanes JavaScript library is included automatically and these functions should be available to any Theme or Foldershow.