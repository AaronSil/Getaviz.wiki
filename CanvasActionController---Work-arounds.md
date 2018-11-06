# The problem with intercepting mouse events
In Aframe the appropriate way to react on users mouse interaction with the 3D content is to add the corresponding EventListeners to the a-scene via AFRAME.registerComponent. However this leads to three different event objects emitted by a single "mousedown" event. From those events the AframeActionController needs to extract the triggering mouse button as well as the clicked graphics object. While the second event object holds the clicked object, the triggering mouse button is only contained in the third one. The first event object holds none of the desired information. On this page possible solutions shall be gathered and discussed.

## 1. Storing the currently hovered entity (currently in use)
On every "mouseenter" event, save the target of the emerging event object. On "mousedown"/"mouseup" add the saved entity to the event object with the .which attribute (mouse button).
Since there is no "mouseenter" event when leaving the 3D object and 'entering' the canvas the hoveredEntity variable is set to the canvas on every "mouseleave". In case a 3D object is entered while leaving another the "mouseleave" event is emitted first ultimately storing the correct object with the "mouseenter" event.

## 2. Saving a number of previous events
Since the structure of related event objects is always the same it's possible to store previous events and combine the desired information in the last one. This solution relies on being able to identify the last event object without having a real link to preceding event objects. (Which in case of "mousedown" is easy by checking for the .which attribute and adding the .target element of the preceding event object.)

## 3. Getting intersects of ray caster
Apart from just having one satisfying event object being sent out, this should be the cleanest solution. On each click event the first intersect of the ray caster is the clicked 3D object, which in turn is added to the one with the .which attribute.
###
_Unfortunately I haven't been able to get this approach working..._