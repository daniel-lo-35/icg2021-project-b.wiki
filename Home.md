# Welcome to the ICG2021 Project B Report

## 3D Model
- We have a basic 3D crane model.
- The square box in the left is built to be the destination of lifting task for players.
![](https://i.imgur.com/dSh7D84.png)

- This function create a line renderer while player hook objects successfully.
![](https://i.imgur.com/K1Tq6nd.png)

## Physics Model
- Each part of the crane has its own collision box to simulate real physics. 
![](https://i.imgur.com/SR2Ld7X.png)

## Operation Control
- We have enabled player to control the crane through:
	- W: 
	- S: 
	- LeftArrow: to move the hook leftward
	- RightArrow: to move the hook rightward
	- UpArrow: to move the hook upward
	- DownArrow: to move the hook downward
![](https://i.imgur.com/OeGTyFc.png)
	- E: to rotate the jib counterclockwise with rotation center at tower.
	- Q: to rotate the jib clockwise with rotation center at tower.
	- Space: to hook objects
![](https://i.imgur.com/HI9x1Tt.png)
- The hook will cast a ray to detect objects, and turn the hit object color into yellow according to raycast history stored in `hit` variable.
- If the hook move away from the hit object, the color will be recovered to white.
![](https://i.imgur.com/JyNGPIV.png)

## Lifting Task
- Create configurable joint to connect hook with objects and turn the color of connected objects into red.
![](https://i.imgur.com/uInhF3U.png)

## Extra Credits

### Fancy scenes rendering

We have a road-texture floor! Very realistic

### Collision notification

The object turns red when being attached.

The camera moves with the hook, so the player can see the attach and detach more easily.

![](https://i.imgur.com/TZHHhkh.png)

### Different lifting tasks

We have randomly generated cubes and spheres to be lifted. Each time different distribution, so player can feel the difference.

![](https://i.imgur.com/JK4rZBo.png)