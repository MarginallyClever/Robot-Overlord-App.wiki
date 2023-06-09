# Setup

![image](https://github.com/MarginallyClever/Robot-Overlord-App/assets/1464454/8b835707-1243-483f-b7c6-ae19e97f17a1)

- run Robot Overlord.
- In the top-right Entity Manager, click on `Scene` and then the `+` above.
- Select the new Entity.  We will refer to this as the robot's Root Entity.
- in the bottom-right Component Manager, click on `+` and add a `RobotComponent`.  Some additional required Components will automatically be added.
- in the Component Manager, scroll down to the RobotComponent.  Click `Edit Arm`.  A new window will appear.

# Edit Arm panel

![image](https://github.com/MarginallyClever/Robot-Overlord-App/assets/1464454/d684126d-3f08-4dd8-973c-32a3fd5a3f8d)

**\# Joints**: the number of joints in this robot arm.
**Texture**: a quick way to set a single texture file for the entire robot.
**File**: the 3d mesh for the base of the robot arm.
**Show DH**: when selected, will illustrate the DH parameters in the 3D view.
**All meshes...**: Do not select this if your meshes have origins at their axis of rotation.

The table then has _\# Joints_ rows with the following values:

- **Max, Min**: The joint range limits.  All values should be within -360 and +360.  All joints are assumed to be revolute joints, not prismatic.
- **Home**: The value of theta when the robot "goes home".
- **Mesh**: The 3d mesh for this joint of the robot arm.
- **D, R, Alpha, Theta**: [DH parameters](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters).  Theta should be the angle of the arm in your design.  During normal operation Theta cannot be set outside the max/min limits.  It is best if you set the max/min before setting theta.

# Share your robot with everyone

- [create a new github project](https://docs.github.com/en/issues/planning-and-tracking-with-projects/creating-projects/creating-a-project)
- remove any non-essential items from your scene including floor and Main Camera.
- save your project to `$USERPATH/RobotOverlord/Scene`.
- copy the contents of `$USERPATH/RobotOverlord/Scene` to your gibhub project folder.
- undo to restore your non-essentials.
- in our gibhub project folder add a `robot.properties` file that follows the [robot library specification](https://github.com/MarginallyClever/Robot-Overlord-App/wiki/Robot-Library-Specification)

```
name=[your robot name]
version=1.0.0
author=[your name]
maintainer=[your name] <[your email]>
sentence=[one sentence description]
paragraph=[longer description appears after one sentence]
image_url=[128x128 image]
url=[your website or the github url]
```

- commit your changes but do not publish yet.
- tag your last github commit same as the robot.properties `version`.
- publish to github.
- make a Pull Request to https://github.com/MarginallyClever/robotoverlordarms/ and add your github URL to the `all_robots.txt` file.

Your robot will be available to everyone once the master list is updated.  Congratulations!

# Notes

- When the panel is opened several new Entities and Components are added to the robot's Root Entity if they are not detected.
- Robot Overlord measures everything in centimeters, so if your model is 10x too large, you may be exporting in mm.  If it is 2.54x too large, you are exporting in inches.  Please use Blender or some other program to resize your models.
- if you lower the number of joints the builder will not remove the extra Entities and Components.

_last reviewed version: 2.6.2_