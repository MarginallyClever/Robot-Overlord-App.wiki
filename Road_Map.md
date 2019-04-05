# Road Map

_Last updated 2019-04-03_

## Where we are (high level)

**We have a generic robot arm designed with D-H parameters.**

**We have a Sixi2 robot build from the generic robot.**

**We have full solving of forward kinematics (FK).**

**We have partial solving of inverse kinematics (IK).**
2019-04-04: we have solving of the spherical wrist, but nothing to compensate for flipping around the singularity.

We can load and display static models in the world.

## Where we are going (high level)

We need complete IK solving.  That means unraveling the spherical wrist of the robot arm.  **Solved**

Concurrently we need joystick support for joystick control.  `JInput` is what we hope to use.  We need Maven POM setup help.

Concurrently we can read sensor input from the real robot and use that to adjust the FK of the robot (sensor feedback).

When we have IK solving THEN we can move in linear paths, so we can use the joystick to move XYZ and rotate the wrist UVW.
When we can move in linear paths THEN we can record, save, load, edit, and playback those paths (path control).
When we have path control AND joystick support THEN we already have drive-to-teach.
When we have path control AND sensor feedback THEN we already have drive-to-teach.

Concurrently we can add a tool on the end of the arm and build a system to switch tools (tooling).
When we have tooling THEN we can add pick up/drop off models with the tool
When we have tooling THEN might add tool animation (gripper open/close?)

When we can switch tools AND pick up and move parts AND record the process THEN we can gamify programming tasks for the arm and build scripts to begin manufacturing.

## Where we are (code level)

`com.marginallyclever.robotOverlord.dhRobot` is the package where everything is happening right now.

`DHRobot` can render and animate a multi-axis arm with Forward Kinematics.  This is an abstract class that is never directly instantiated.
A DHRobot contains a chain of `DHLink` instances.

`DHPanel` provides on-screen controls for the DHRobot.
`DHLinkPanel` is an on-screen representation of each DHLink in the DHRobot.

`DHRSixi2` is a DHRobot that sets up a Sixi2 robot and renders the meshes (makes it look pretty).  In the app get to the world panel (may require hitting escape), then click Add > DHRSixi2.

`DHIKSolveRTT` can solve inverse kinematics for a 3-axis robot like a palletizing robot.
`DHIKSolveRTTRTR` builds on DHIKSolveRTT and should solve the spherical wrist as well.

h2. Where we are going (code level)

To finish IK, `DHIKSolveRTTRTR` needs to solve the spherical wrist.  We should be able to show that IK(FK(A))=A.

JInput library setup in Maven needs to be completed.  Currently there is a JUnit test `com.marginallyclever.convenience.JInputTest` that fails because the native drivers do not link correctly in Eclipse.

Tentatively, `DHKeyframe` should save the pose state of a DHRobot.  Stringing a series of DHKeyframes together should create an animation over time.

We have no plan of approach yet to attach a tool on the end of the arm.  it's like a DHLink that can be removed?  Does that mean any item being held by the tool is also a DHLink?