The **--environment** argument specifies which Environment class will be loaded during simulation, and what arguments will be used to create it. The environment refers to the physical space where the robots move during a simulation, and can have other physical objects, such as a nest, preys, walls, etc.

In order to create a different environment, the Environment class should be extended. By convention, we append the word "Environment" to the class name of new environments, such as SquareEnvinronment, for instance.

Two main functions are needed for the environment to work properly:

# setup

This function should **always** call the setup function defined in the super Environment class, since it executes instructions necessary for the simulation to start correctly. After calling super.setup, you are free to create any object that should be placed in the environment, as well as move the robots around for the start of the simulation.

Below is an example of changing the robots' positions at the start of simulation and adding a nest:

```java
public void setup(Simulator simulator) {
	super.setup(simulator);
	for(Robot r : simulator.getRobots()) {
		double randomX = simulator.getRandom().nextDouble()*getWidth();
		double randomY = simulator.getRandom().nextDouble()*getHeight();
		double randomOrientation = simulator.getRandom().nextDouble()*2*Math.PI;
		r.moveTo(new Vector2d(randomX,randomY));
		r.setOrientation(randomOrientation);
	}
		
	Nest nest = new Nest(simulator, "Nest", 0, 0, 0.5);
	addObject(nest);
}
```

# update

The update function is called every timestep (control cycle) of the simulation, and allows you to make checks regarding the status of the environment or make changes. For instance, if the robot brings a prey to the nest, you might want to teleport the prey to a different position, or if the robot goes to a specific part of the environment, you might want to trigger an event.

Below is an example of teleporting the prey that is carried by the robot if the robot is involved in a collision:

```java
public void update(Simulator simulator) {
	for(Robot robot: robots){
		PreyCarriedSensor sensor = (PreyCarriedSensor)robot.getSensorByType(PreyCarriedSensor.class);
		if (sensor.preyCarried() && robot.isInvolvedInCollison()){
			PreyPickerActuator actuator = (PreyPickerActuator)robot.getActuatorByType(PreyPickerActuator.class);
			Prey preyToDrop = actuator.dropPrey();
			preyToDrop.teleportTo(newPreyPosition());
		}
	}
}
```

## Programmed Robots

If needed pre-programmed robots can also be added to the environment on the setup method.

```java
public void setup(Simulator simulator) {
	super.setup(simulator);

	//Reads the choosen argument from the configuration file
	Arguments programmedRobotArguments = simulator.getArguments().get("--programmedrobots");
	//Create the robot with the previous arguments
	Robot robot = Robot.getRobot(simulator, programmedRobotArguments);
	//Sets the controller for the robot
	robot.setController(new StayStoppedController(simulator, robot, programmedRobotArguments));
	//Sets the new robot position
	robot.setPosition(new Vector2d(-0.15, 0.04));
	//Add the programmed robot to the environment
	addRobot(robot);

}
```