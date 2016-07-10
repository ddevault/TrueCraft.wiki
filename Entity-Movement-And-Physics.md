Analysis is based on the decompiled source of the vanilla b1.7.3 client.

_Note: Minecraft Entity movement and physics code is a tangled mess.  To describe it well, I will need to disclose more of the actual Minecraft code structure than usual.  Method and variable names will be changed where practical._

# Entity Overview

All entities have the following properties related to movement and physics:

* `position`: The current X/Y/Z position of the entity in world space.  The position of an entity lies at the center of its bounding box along the X-axis & Z-axis, and at a variable offset from the minimum extent of entity's bounding box along the Y-axis which is referred to as the `yOffset`.  Typically an entity's `yOffset` equals its eye-height (1.62 for a player entity).  Sneaking, sleeping, dying, and other actions can change an entity's `yOffset`.
* `velocity`: Movement in Minecraft is measured in meters-per-tick.  An entity's velocity carries over between ticks.  Almost all changes to an entity's velocity are performed by adding or multiplying other values with the existing value.
* `size`: The entity's width and height.  The width value is used for both the width and depth of the entity, thus the bounding box of all entities has a square base.  An entity's size is set once during initialization.  It is 0.6w x 1.8h for a player entity.
* `boundingBox`: Axis-aligned bounding box of the entity in world space.  Because the bounding box is in world-space, Notch must keep it synchronized with entity's position (and vis-versa).  Therefore updating an entity's bounding box should also be considered to update the entity's position (and the reverse) unless otherwise noted.
* `rotationYaw`: The rotation of the entity around the vertical axis.  An entity's yaw is zero when looking in the direction of the positive Z-axis and increases as it rotates clockwise.

![](https://sr.ht/yevT.png)

Living entities (players, mobs) have additional properties:

* `moveForward`: The speed of movement in the direction the entity is currently facing within the horizontal plane.  Positive if moving forward, negative if moving backwards.  
* `moveStrafe`: The speed of movement perpendicular to the direction the entity is currently facing within the horizontal plane.  Positive if moving left, negative if moving right. 

Both values are reset each tick based on the current keys pressed (for players) or the actions of the A.I. (for NPCs).  They are then converted into a vector based on the entity's rotation and applied to the entity's velocity after which, they are not used any further for the remainder of the tick.

![](https://sr.ht/qZTy.png)


# Player Entity Movement

Player movement commands are captured once per tick by polling the state of the relevant keys on the keyboard.  Movement commands in Minecraft are as follows:

* **Move Forward/Backward**: moves in the direction that the player is looking.
* **Strafe Left/Right**: moves perpendicular to the direction that the player is looking.
* **Jump**: Applies a momentary impulse to player's vertical velocity if they are currently on the ground or in a fluid.
* **Sneak**: Reduces the player height while also slowing movement.  Also applies some other gameplay effects.

A player entity has `moveForward` and `moveStrafe` variables which are reset to 0 at the start of each tick.  If the **forward movement** key is pressed, `moveForward` is incremented by one.  If the **backwards movement** key is pressed, `moveForward` is decremented by one.  If the **strafe left** key is pressed, `moveStrafe` is incremented by one.  If the **strafe right** key is pressed, `moveStrafe` is decremented by one.  If the **sneak** key is pressed, `moveForward` and `moveStrafe` are multiplied by 0.3.

To be continued...


# Physics

Minecraft lacks a discreet physics system.  Gravity, collision, and translation of input into movement are often handled in the same methods as non-physics entity updates such as dealing fire damage when inside of a burning block.

## Collision (Movement Inhibiting)

Collision detection and resolution is primarily handled in the `Entity::moveEntity` method for collisions that inhibit entity movement.  Other types of collision, such as those that generate events, are detected elsewhere.

Given the entity's current bounding box and a proposed deltaX/Y/Z (translation) for said bounding box, this method determines what blocks or entities exist in the in-between space and modifies the deltaX/Y/Z to avoid a collision.  It then translates the entity's current bounding box by the (potentially modified) deltaX/Y/Z thereby moving the entity to its new position.

1. Create a copy of the entity's current bounding box.  Extend this bounding box by the proposed deltaX/Y/Z using the implementation shown below:

  ```
BoundingBox::extend(dx, dy, dz)
{
    if dx < 0.0 then
        minimumX := minimumX + dx;
    if dx > 0.0 then
        maximumX := maximumX + dx;
        
    if dy < 0.0 then
        minimumY := minimumY + dy;
    if dy > 0.0 then
        maximumY := maximumY + dy;
        
    if dz < 0.0 then
        minimumZ := minimumZ + dz;
    if dz > 0.0 then
        maximumZ := maximumZ + dz;
}
  ```

2. Collect all potentially colliding bounding boxes from blocks or entities within the extended bounding box from [1].  When searching the world for potentially colliding entities, Notch temporarily expands the query bounding box (from [1]) by 0.25 in all directions.

  For a player entity, the only type of entity that will be found by this query are Boats.  Although the player can collide with many other entities, a Boat is the only one that inhibits movement.  Collision with entities that can be pushed are handled later (after the pushing entity has been moved).  However, a Boat or Minecart colliding with another entity will inhibit its movement.  Therefore, the query for entities potentially colliding with a Boat or Minecart will return the bounding boxes of **all** entities within the query bounding box.

3. Iterate over all the bounding boxes from the previous step.  For each bounding box, determine whether its distance to the bounding box from [1] along the Y-axis is less than the proposed deltaY using the implementation shown below.  If the computed distance is less than the proposed deltaY, reduce deltaY to the computed distance.  At the end of this step, deltaY should be equal to the distance to the nearest bound box from the previous step along the Y-axis.  Offset the entity's bounding box (not the copy) by the final deltaY.  Repeat this step for the X-axis and Z-axis in that order.

  ```
// NearbyBoundingBox is the bounding box from the current iteration
// QueryBoundingBox is the bounding box from [1].
BoundingBox::calculateYOffset(NearbyBoundingBox, QueryBoundingBox, deltaY)
{
    // Bail out if not within the same X/Z plane.
    if QueryBoundingBox.maxX <= NearbyBoundingBox.minX or QueryBoundingBox.minX >= NearbyBoundingBox.maxX then
        return deltaY
    if QueryBoundingBox.maxZ <= NearbyBoundingBox.minZ or QueryBoundingBox.minZ >= NearbyBoundingBox.maxZ then
        return deltaY
        
    // The entity is moving UP and is currently below NearbyBoundingBox.
    if deltaY > 0 and QueryBoundingBox.maxY <= NearbyBoundingBox.minY then
    {
        let difference := NearbyBoundingBox.minY - QueryBoundingBox.maxY
        
        if difference < deltaY then
            deltaY := difference
    }
    
    // The entity is moving DOWN and is currently above NearbyBoundingBox.
    if deltaY < 0 and QueryBoundingBox.minY >= NearbyBoundingBox.maxY then
    {
        let difference := NearbyBoundingBox.maxY - QueryBoundingBox.minY
        
        if difference > deltaY then
            deltaY := difference
    }
    
    return deltaY
}
  ```