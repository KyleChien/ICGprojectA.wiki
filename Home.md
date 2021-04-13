# Welcome to ICG2021 Project A Report

## Camera Tracing
This function controls the game's main camera so it can follow the moving car.

![](https://i.imgur.com/rvdc6nX.png)

A variable `maxOrthographicSize` is added to control the camera would not zoom too large when the car is moving very fast.

## Obstacle
This function visualizes the car's collision with the obstacles. Collision turns the obstacle to red while exiting collision turns the obstacle back to white.

![](https://i.imgur.com/flnp4Y0.png)

## Checkpoint
The checkpoint function destroys the checkpoint object (barrel) on collision while not affecting the car.

![](https://i.imgur.com/r6f6nKz.png)

## Car Motion Control
This function controls the movement of the car.

The basic functions:
### Car Model
The car rotates and translates according to the player's control.

`UpdateWheels()` function visualizes the change in wheels' angles according to the player's control.

![](https://i.imgur.com/E7Uv6in.png)

### Car Motion Behavior
Some small additions to make the car behaves more realistically:

**Friction:** When the player is not controlling the car, the car will decelerate gradually to zero velocity.

**Reversing:** The car can now move in reverse directions simply by pressing the down arrow.

### Keyboard Control
The player can speed up, slow down, reverse, turn left or right by using up, down, left, right arrow keys.

![](https://i.imgur.com/dbOLh46.png)

### Collision Detection

![](https://i.imgur.com/LZQx2XP.png)

![](https://i.imgur.com/rDX2PEI.png)

![](https://i.imgur.com/ritPRII.png)

**Collision:** When the car collided with other objects, the car stops immediately and turns the color to red to notify the player. When the car leaves the collision, its color changes back to white as a visual notification that the car is safe now.

**Checkpoint:** When entering the checkpoint object, the car turns green. When staying on the checkpoint object, the car turns red to alert the player.

## Parking Simulation

Two different parking space is provided.

![](https://i.imgur.com/m7nRXAn.png)

When the car is completely parking inside the parking space, it looks great.

![](https://i.imgur.com/zpSFQam.png)

When not, the car turns red to alert the player to park properly.

![](https://i.imgur.com/H464ta7.png)

## Work Division

**簡子堯:** code composition, parking space design

**羅昱恆:** report composition