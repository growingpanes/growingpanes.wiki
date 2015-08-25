These Javascript callback requirements apply to both Themes and Foldershows. Your Theme or Foldershow must use these provided JavaScript callbacks to let the system know that the presentation is functioning correctly and that slides are being displayed. It must also signal when it is done displaying the slides so that the system can move on to the next presentation. 

* Your Theme or Foldershow should call `GrowingPanes.keepAlive()` every time new content is displayed on the screen, or not less than once every 30 seconds (default slide timeout).
* Your Theme or Foldershow must call `GrowingPanes.done()` when it has finished displaying content and the system should move on to the next presentation.

The GrowingPanes JavaScript library is included automatically and these functions should be available to any Theme or Foldershow.