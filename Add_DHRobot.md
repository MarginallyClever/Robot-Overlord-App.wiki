# How to add a serially linked robot

This page will show you how to add a robot arm of your own design to Robot Overlord by using Sixi 2 as an example.
You can find the code for Sixi 2 in [com.marginallyclever.robotOverlord.dhRobot.DHRobot_Sixi2](https://github.com/MarginallyClever/Robot-Overlord-App/blob/master/src/main/java/com/marginallyclever/robotOverlord/dhRobot/DHRobot_Sixi2.java).

## Background 

Robot Overlord has a virtual world which contains Entities.  An _Entity_ can be created and manipulated in the world.  

Some Entities are _PhysicalObject_ having position and orientation.  

Some PhysicalObject are _Robot_, which have a network connection to a real robot in user-space and a system for recording and playing back actions.

Some Robot are _DHRobot_, which are serially-linked robots using [D-H parameters](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters) to describe their kinematic linkages.

Sixi 2 robot is simulated in Robot Overlord by creating a class derived from DHRobot called _DHRobot_Sixi2_.

`public class DHRobot_Sixi2 extends DHRobot {
	public DHRobot_Sixi2() {
		super();
		setDisplayName("Sixi 2");
	}
}`


uses [Java Service Providers](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html) to determine which robots are available for users.  
The file /src/main/resources/META-INF/services/com.marginallyclever.robotOverlord.Entity contains a list of Entities that can be created in the world.  Several of these are robot derived from DHRobot.  Each entity must be listed once, like so: `com.marginallyclever.robotOverlord.dhRobot.DHRobot_Sixi2`

