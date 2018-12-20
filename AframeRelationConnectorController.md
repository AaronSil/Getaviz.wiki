# To be reviewed...
## fixPositionZ changed to fixPositionY
The original fixPositionZ parameter caused the z coordinate to be set true if itself was true leading to a 3D point (x, y, true) which makes no sense. For the city model I saw the purpose for this boolean in equating the height of related objects if it is true.

## missing functions
sourceStart-/targetEndAtParentBorder
The functions

`function calculatePositionFromParent(sourcePosition, targetPosition, sourceParent)`

and
	
`function calculateSquarePositionFromParent(sourcePosition, targetPosition, sourceParent)`

haven't been looked into because the circle function doesn't seem to work properly and the square function only says  "// To implement..."
***
# sourceStart-/targetEndAt(Parent)Border
The intersections of the connectors at the surface of objects are calculated by the following function:

`function calculateBorderPosition(sourcePosition, targetPosition, entity)`

It uses a raycasting algorithm starting at the 3d point sourcePosition heading in direction targetPosition-sourcePosition and checks for intersections with the entities mesh (document.getElementById(entity.id).object3DMap.mesh). The entity argument has the type of an entity from the model. This approach should apply to all kinds of shapes and can be used for all possible configs within this controller, given the entity is contained within the model.

The algorithm fails at calculating intersections with object surfaces for the Aframe RD Model since this contains 2D shapes as of yet.