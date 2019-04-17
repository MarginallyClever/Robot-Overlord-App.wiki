This page will show you how to add a robot arm of your own design to Robot Overlord by using Sixi 2 as an example.
You can find the code for Sixi 2 in [com.marginallyclever.robotOverlord.dhRobot.DHRobot_Sixi2](https://github.com/MarginallyClever/Robot-Overlord-App/blob/master/src/main/java/com/marginallyclever/robotOverlord/dhRobot/DHRobot_Sixi2.java).

## Background 

Robot Overlord has a virtual world which contains Entities.  An _Entity_ can be created and manipulated in the world.  All Entities are registered through a Service Provider.  More on that later.

Some Entities are _PhysicalObject_ having position and orientation.  

Some PhysicalObject are _Robot_, which have a network connection to a real robot in user-space and a system for recording and playing back actions.

Some Robot are _DHRobot_, which are serially-linked robots using [D-H parameters](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters) to describe their kinematic linkages.

## Specifics

Sixi 2 robot is simulated in Robot Overlord by creating a class derived from DHRobot called _DHRobot_Sixi2_.

DHRobot_Sixi2 **must** override a few methods:

* the constructor.
* a method to describe the D-H parameters.
* a method to tell the system which Inverse Kinematic Solver to use.
* a method to send a pose to the real robot connected to the user's computer.

DHRobot_Sixi2 **can** override a method to draw the robot.

### The constructor

```java
public class DHRobot_Sixi2 extends DHRobot {
	public boolean isFirstTime;

	public DHRobot_Sixi2() {
		super();
		// set the name as it will appear on the "Add Entity" panel.
		setDisplayName("Sixi 2");
		isFirstTime=true;
	}
```

### Describe the D-H parameters
```java
	@Override
	public void setupLinks() {
		setNumLinks(8);
		// roll
		links.get(0).d=13.44;
		links.get(0).theta=0;
		links.get(0).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_R | DHLink.READ_ONLY_ALPHA;
		links.get(0).rangeMin=-120;
		links.get(0).rangeMax=120;
		// tilt
		links.get(1).alpha=0;
		links.get(1).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_THETA | DHLink.READ_ONLY_R;
		links.get(1).rangeMin=-72;
		// tilt
		links.get(2).d=44.55;
		links.get(2).alpha=0;
		links.get(2).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_THETA | DHLink.READ_ONLY_R;
		links.get(2).rangeMin=-83.369;
		links.get(2).rangeMax=86;
		// interim point
		links.get(3).d=4.7201;
		links.get(3).alpha=90;
		links.get(3).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_THETA | DHLink.READ_ONLY_R | DHLink.READ_ONLY_ALPHA;
		// roll
		links.get(4).d=28.805;
		links.get(4).theta=0;
		links.get(4).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_R | DHLink.READ_ONLY_ALPHA;
		links.get(4).rangeMin=-90;
		links.get(4).rangeMax=90;

		// tilt
		links.get(5).d=11.8;
		links.get(5).alpha=0;
		links.get(5).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_THETA | DHLink.READ_ONLY_R;
		links.get(5).rangeMin=-90;
		links.get(5).rangeMax=90;
		// roll
		links.get(6).d=3.9527;
		links.get(6).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_R | DHLink.READ_ONLY_ALPHA;
		links.get(6).rangeMin=-90;
		links.get(6).rangeMax=90;
		
		links.get(7).flags = DHLink.READ_ONLY_D | DHLink.READ_ONLY_THETA | DHLink.READ_ONLY_R | DHLink.READ_ONLY_ALPHA;

		this.refreshPose();
	}
```

Recall that [D-H parameters](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters) use _d_, _h_, _theta_, and _alpha_ values to describe each link in the kinematic chain.

DHRobot assumes _at most_ one parameter in each link will change while the robot is moving.  Thus the _flags_ set which parameter can be changed.

At the end of the method `refreshPose()` is called to set the initial position of the robot.  I recommend you set this as the home position for your robot.

### Tell the system which Inverse Kinematic Solver to use
```java
	@Override
	public DHIKSolver getSolverIK() {
		return new DHIKSolver_RTTRTR();
	}
```
At this time there are four solvers:
* DHIKSolver_Cylindrical
* DHIKSolver_RTT
* DHIKSolver_RTTRTR
* DHIKSolver_SCARA

You can use one of these or build a new, custom solver derived from [com.marginallyclever.robotOverlord.dhRobot.DHIKSolver](https://github.com/MarginallyClever/Robot-Overlord-App/blob/master/src/main/java/com/marginallyclever/robotOverlord/dhRobot/DHIKSolver.java).

### send a pose to the real robot connected to the user's computer
```java
	@Override
	public void sendPoseToRobot(DHKeyframe keyframe) {
		sendLineToRobot("G0"
			+" X"+StringHelper.formatDouble(keyframe.fkValues[0])
			+" Y"+StringHelper.formatDouble(keyframe.fkValues[1])
			+" Z"+StringHelper.formatDouble(keyframe.fkValues[2])
			+" U"+StringHelper.formatDouble(keyframe.fkValues[3])
			+" V"+StringHelper.formatDouble(keyframe.fkValues[4])
			+" W"+StringHelper.formatDouble(keyframe.fkValues[5])
			);
	}
```
This method is only called when there is a single valid solution to the inverse kinematics solver AND the solution is within the rangeMin/rangeMax of each link AND the connection to the robot is open and ready to receive.

By default Robot Overlord expects to talk over USB serial at 57600 baud.  Robot Overlord waits for a ">\n" message to know when it can send more data.

`StringHelper.formatDouble(x)` shortens x to two decimal places.

### Draw the robot
```java
	@Override
	public void render(GL2 gl2) {
		if( isFirstTime ) {
			// loading models is deferred to first render so it only happens when needed.
			isFirstTime=false;
			setupModels();
		}
		// could be in the constructor.  Here for clarity.
		// Material may later include texture information.
		Material material = new Material();
		float r=1;
		float g=217f/255f;
		float b=33f/255f;
		material.setDiffuseColor(r,g,b,1);
		material.render(gl2);
		
		gl2.glPushMatrix();
			// will be expanded later to include the orientation of the robot in world-frame.
			Vector3d position = this.getPosition();
			gl2.glTranslated(position.x, position.y, position.z);
			
			Iterator<DHLink> i = links.iterator();
			while(i.hasNext()) {
				DHLink link = i.next();
				link.renderModel(gl2);
			}
		gl2.glPopMatrix();

		// draws the skeleton and the angle range limits, if toggled on.
		super.render(gl2);
	}

	public void setupModels() {
		try {
			links.get(0).model = ModelFactory.createModelFromFilename("/Sixi2/anchor.stl",0.1f);
			links.get(1).model = ModelFactory.createModelFromFilename("/Sixi2/shoulder.stl",0.1f);
			links.get(2).model = ModelFactory.createModelFromFilename("/Sixi2/bicep.stl",0.1f);
			links.get(3).model = ModelFactory.createModelFromFilename("/Sixi2/forearm.stl",0.1f);
			links.get(5).model = ModelFactory.createModelFromFilename("/Sixi2/tuningFork.stl",0.1f);
			links.get(6).model = ModelFactory.createModelFromFilename("/Sixi2/picassoBox.stl",0.1f);
			links.get(7).model = ModelFactory.createModelFromFilename("/Sixi2/hand.stl",0.1f);

			// if your STL files have the wrong origin, you can adjust it:
			links.get(0).model.adjustOrigin(new Vector3d(0, 0, 5.150f));

			// if your STL files have the wrong orientation, you can adjust it:
			links.get(0).model.adjustRotation(new Vector3d(90,90,0));
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
```
Each link in the chain can have one model.  Models at this time can be AMF, PLY, STL, or OBJ format.

`ModelFactory.createModelFromFilename("/Sixi2/anchor.stl",0.1f);` loads file _/Sixi2/anchor.stl_ at 0.1 scale.  Scale can be adjusted later with `Model.setScale()`.

The origin of the model (0,0,0) should be at the point where this link rotates.  Rotation adjustments are applied before origin adjustments. _Editor's note: confirm this is 100% accurate..._

Ideally you will not need `Model.adjustRotation()` or `Model.adjustOrigin()` or `Model.setScale()` because it should be fixed with some 3rd party tool before running Robot Overlord.

It is a good practice is to optimize your model files to have the smallest number of faces possible: remove hidden faces, reduce detail, etc.

## Registering with the Service Provider

Robot Overlord uses [Java Service Providers](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html) to determine which Entities are available for users.  The file _/src/main/resources/META-INF/services/com.marginallyclever.robotOverlord.Entity_ contains a list of Entities that can be created in the world.  Each entity should be listed once.  Whether you create the class directly in the Robot Overlord app or as a stand-alone JAR file, you must have service file and it must contain a line describing your class.  In our example, a single line containing:

`com.marginallyclever.robotOverlord.dhRobot.DHRobot_Sixi2`

would register the robot for the service.

## Final steps

If you have compiled your robot as a separate JAR file, put it in a folder that is part of the application class path.  The easiest is the same folder as the Robot Overlord JAR.

You should now be able to run Robot Overlord and select Add Entity.  Sixi 2 will appear in the list of robots.  Select it and hit OK.  There will be a brief pause as the models load and then the robot will appear in the world.

Congratulations!

For more help on this subject, please create a new issue or [join the discussion](https://www.marginallyclever.com/forums/)