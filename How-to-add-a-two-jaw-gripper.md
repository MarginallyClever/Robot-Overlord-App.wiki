This process will create a 2 jaw gripper where the jaws both move towards the center when they close.

## Setup
![image](https://github.com/MarginallyClever/Robot-Overlord-App/assets/1464454/1f9d6d52-5b0b-41fe-958f-d4cc4c3fddda)

- add a new entity for the gripper root.  I have named it `Gripper`.
- add a two entities under gripper.  I have named them `Jaw0` and `Jaw1`.
- add one `ShapeComponent` to the gripper root and each Jaw.  There are basic shapes like `Box`, `Sphere`, and `Cylinder`, as well as `MeshFromFile`.
- Use the **Translate** and **Rotate** tools to position the jaws in the "open" state.
- in gripper root add a `RobotGripperComponent`.

![image](https://github.com/MarginallyClever/Robot-Overlord-App/assets/1464454/b11954d7-a0ae-4255-9c1e-4bbe3582dfcb)

- in RobotGripperComponent, set the Open Distance and the Close Distance.

Here is a gripper with something to grab in the center.  The cylinder is the gripper body and the boxes are the jaws:

![image](https://github.com/MarginallyClever/Robot-Overlord-App/assets/1464454/014bd4a2-09e1-46d5-924f-3792daa2cec0)

## Attach to arm

- your gripper can now be moved to a robot arm.  Drag the Gripper entity to the end of your arm.

![2023-05-24-01](https://github.com/MarginallyClever/Robot-Overlord-App/assets/1464454/0c478d86-5091-456c-b7d3-26acfcabc9e3)

## Notes
- It is possible to put a Close Distance larger than an Open Distance and the jaws will move outwards when they close.
- At present the gripper will only grab items that are between the jaw centers.  Picking up a cylinder by opening jaws from inside will not work yet.
