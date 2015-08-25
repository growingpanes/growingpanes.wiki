This document will tell you how to create a Foldershow, and what requirements it needs to meet in order to ensure that the system can display it properly.

At its simplest, a Foldershow is a single HTML file called `index.html` which has been compressed in to a zip archive. Because the full power of HTML is available to you, there are unlimited possibilities for what you can display. You can also use additional CSS, Javascript, image, or video files to enhance your Foldershow. There are a few requirements:

* Your Foldershow must be entirely self-contained. That means that all the other assets required by your index.html file must be included in your zip. This leads to the next two requirements:
* Assets must be referenced by relative file paths. For example "images/foo.jpeg" NOT "/images/foo.jpeg" or "http://example.com/bar.jpeg"
* No external network connections. Your Foldershow must contain all of the assets it needs to display properly. For example, this means that you cannot embed YouTube videos because that would require an external network connection to YouTube in order for the video to display.
* Your Foldershow must signal to the system when it is done displaying its content and the system should proceed to the next Presentation. If your Foldershow fails to do this, it will be considered broken and will not be displayed again until it had been updated.
* Your Foldershow must signal to the system occasionally that it is still in the process of displaying content and hasn't gotten stuck in some way. If your Foldershow fails to do this, it will be considered broken and will not be displayed again until it had been updated.
* Foldershows should be developed for 3840 x 2160 (4K) resolution.
* Foldershows may not user certain Javascript functions such as `alert()` that cause modal dialogs to display.

## Example Foldershow structure
* myfoldershow.zip
 * index.html (contains references to `images/product_image.jpeg` and `javascript/jquery.js`)
 * images/
   * product_image.jpeg
 * css/
   * styles.css
 * javascript/
   * jquery.js

## Mandatory Callbacks
Please see [[Mandatory Callbacks]] for information about the required Javascript callbacks. **Your theme will not function without implementing the callbacks.**

