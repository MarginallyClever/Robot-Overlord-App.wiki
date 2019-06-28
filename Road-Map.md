_Last updated 2019-04-08_

## Where we are (high level)

**We have a generic robot arm designed with D-H parameters.**

**We have a Sixi2 robot build from the generic robot.**

**We have full solving of forward kinematics (FK).**

**We have full solving of inverse kinematics (IK).**
2019-04-04: we have solving of the spherical wrist, but nothing to compensate for flipping around the singularity.
2019-06-25: we have solved the spherical wrist correctly.

We can load and display static models in the world.

We have need joystick support [#27](https://github.com/MarginallyClever/Robot-Overlord-App/issues/27) for joystick control [#28](https://github.com/MarginallyClever/Robot-Overlord-App/issues/28).

## Where we are going (high level)

We will read sensor input from the real robot and use that to adjust the FK of the robot (sensor feedback ).  [#29](https://github.com/MarginallyClever/Robot-Overlord-App/issues/29)

Concurrently we will find Jacobians for Sixi2 and solve force, velocity, acceleration, and dynamics. [#30](https://github.com/MarginallyClever/Robot-Overlord-App/issues/30)

When we have Jacobians THEN we can _safely_ move in linear paths over time.  [#31](https://github.com/MarginallyClever/Robot-Overlord-App/issues/31) 2019-06-28: Well no, that's not what jacobians are for.  We can detect forces on the arm as well as push thing with the arm at a controlled amount of force.

THEN we can record, save, load, edit, and playback those paths (path control) [#4](https://github.com/MarginallyClever/Robot-Overlord-App/issues/4).  2019-06-28: Well no, we don't need jacobians for that.

When we have path control AND joystick support THEN we can have drive-to-teach [#32](https://github.com/MarginallyClever/Robot-Overlord-App/issues/32).  

When we have path control AND sensor feedback THEN we can have push-to-teach [#33](https://github.com/MarginallyClever/Robot-Overlord-App/issues/33).


Concurrently we can add a tool on the end of the arm and build a system to switch tools (tooling).  [#34](https://github.com/MarginallyClever/Robot-Overlord-App/issues/34)

When we have tooling THEN we can add pick up/drop off models with the tool (Part handling) [#35](https://github.com/MarginallyClever/Robot-Overlord-App/issues/35). When we have tooling THEN might add gripper open/close? (tool animation) [#36](https://github.com/MarginallyClever/Robot-Overlord-App/issues/36).

When we can switch tools AND pick up and move parts AND record the process THEN we can gamify programming tasks for the arm and build scripts to begin manufacturing (Gamification 1) [#37](https://github.com/MarginallyClever/Robot-Overlord-App/issues/37).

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