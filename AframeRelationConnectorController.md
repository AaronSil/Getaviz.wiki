# To be reviewed...
## missing functions
sourceStart-/targetEndAtParentBorder
The functions

`function calculatePositionFromParent(sourcePosition, targetPosition, sourceParent)`

and
	
`function calculateSquarePositionFromParent(sourcePosition, targetPosition, sourceParent)`

haven't been looked into because the circle function doesn't seem to work properly and the square function only says  "// To implement..."
## color
Setting the color of connectors works only with the a-scenes parameter setting: light="defaultLightsEnabled: true".
Right now this isn't the case but does not neccessarily bring any disadvantages. 
***
# sourceStart-/targetEndAt(Parent)Border
The intersections of the connectors at the surface of objects are calculated by the following function:

`function calculateBorderPosition(sourcePosition, targetPosition, entity)`

It uses a raycasting algorithm starting at the 3d point sourcePosition heading in direction targetPosition-sourcePosition and checks for intersections with the entities mesh (document.getElementById(entity.id).object3DMap.mesh). The entity argument has the type of an entity from the model. This approach should apply to all kinds of shapes and can be used for all possible configs within this controller, given the entity is contained within the model.
The ParentBorder use-case is still to be implemented, because the current aframe model has only innerRelations.