# Source map error occurs on start
Source map error: request failed with status 404  
Resource URL: http://localhost:63342/ui/libs/aframe/aframev0.8.2.min.js  
Source Map URL: aframe-v0.8.2.min.js.map
- no problems with Linux, but seemingly causes Getaviz not to work on Windows.

# AframeCanvasManipulator
- flyToEntity and resetView not working
- getCenterOfEntity not working
- add/removeElement not working
- setCenterOfRotation not working
- resetColorOfEntity only knows an objects original color, which leads to problems when hoverController and markController are used together

# AframeActionController
- keyboard events not working
## revisit click workaround
- "mousedown"/"mouseup" event objects have either no 3Dobject or no mouse button
- keeping track of hovered entity on every "mouseenter"/"mouseleave" event might not be optimal...
## revisit cursor coordinate workaround
- "mouseenter"/"mouseleave" event objects have no cursor coordinates (used in hoverController)
- keeping track of those on every "mousemove" event might not be optimal...