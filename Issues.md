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