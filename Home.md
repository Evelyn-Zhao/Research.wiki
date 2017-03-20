
***
# 3/20/2017 

## Goal: to implement at least two scenes

### 1. What is the comfortable distance of canvas?

#### Assumption: z: 3 & scale: x: 0.001 y: 0.001

#### Testing: y : 0.2 (sitting) z: 2 & scale: x: 0.001 y: 0.001

### 2. How to let the canvas always in the front?

#### Assumption: 1. create two camera, one is for UI, and the other one is for everything excePt UI [Reference](http://answers.unity3d.com/questions/878667/world-space-canvas-on-top-of-everything.html)

#### Testing: UI Camera does not have to be the child of Main camera as all cameras have the same positions in the Hololens. I think the internal script gets all cameras in the scenes and render it simultaneously. 

### 3. The event camera of the canvas?

#### Assumption: 1. the objects can be seen in event camera allow users to interact with.

#### Testing: UI Camera does not have to be the child of Main camera as all cameras have the same positions in the Hololens. I think the internal script gets all cameras in the scenes and render it simultaneously.

### 4. Whether the camera could see the UI elements will affect the trigger of UI events?

#### Assumption: 1. the objects can be seen in event camera allow users to interact with.

#### Testing: It does not seem like the culling mask will affect the interaction
