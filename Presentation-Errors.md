##One or more slides failed to advance before the slide timeout was triggered.
In order to ensure that the video wall does not get "stuck" displaying one static image for too long, each presentation must check in to tell the system that it has updated the screen before the slide time limit is up (default 30 seconds). In Slideshow presentations, this should be taken care of automatically by the Theme. If a Slideshow presentation is failing with this error, it is probably a problem with the Theme. If this error occurs for a Foldershow presentation, please review the Foldershow requirements and make sure that you are triggering the appropriate update events.

##The presentation failed to signal its end before the presentation timeout was triggered.
In order to ensure that the video wall does not get "stuck" displaying one presentation for too long, each presentation must tell the system that it has completed before the presentation time limit is up (default 2 minutes).

