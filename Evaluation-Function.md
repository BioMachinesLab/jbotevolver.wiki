The **evaluation argument** specifies which Evaluation Function class will be loaded during simulation, and what arguments will be used to create it. The evaluation function refers to the function according to which offspring will be chosen to reproduce.

In order to create a different evaluation function, the EvaluationFunction class should be extended. By convention, we append the word "EvaluationFunction" to the class name of new evaluation function, such as ForagingEvaluationFunction, for instance.

Two main functions are needed for the environment to work properly:

# update

The update function is called every timestep (control cycle) of the simulation, rewarding robots according the specified function. An example of a fitness function for a foraging task, should be a big reward according the number of preys consumed and a small reward for robot to get close to preys, creating a gradient towards the goal.
To know more about the bootstrap problem, see [here](https://github.com/BioMachinesLab/jbotevolver/wiki/Useful-Information).

Below is an example of a fitness function for a foraging task:

```java
	@Override
	public void update(Simulator simulator) {			
		int numberOfRobotsWithPrey       = 0;
		int numberOfRobotsBeyondForbidenLimit       = 0;
		int numberOfRobotsBeyondForagingLimit       = 0;
		
		double forbidenArea =  ((RoundForageEnvironment)(simulator.getEnvironment())).getForbiddenArea();
		double foragingArea =  ((RoundForageEnvironment)(simulator.getEnvironment())).getForageRadius();	

		for(Robot r : simulator.getEnvironment().getRobots()){
			double distanceToNest = r.getPosition().distanceTo(nestPosition);

			if(distanceToNest > forbidenArea){
				numberOfRobotsBeyondForbidenLimit++;
			} else 	if(distanceToNest > foragingArea){
				numberOfRobotsBeyondForagingLimit++;
			}
			
			if (((PreyCarriedSensor)r.getSensorByType(PreyCarriedSensor.class)).preyCarried()) {
				numberOfRobotsWithPrey++;
			}
		}
		fitness += (double) numberOfRobotsWithPrey * 0.001 + numberOfRobotsBeyondForbidenLimit * -0.1 + numberOfRobotsBeyondForagingLimit * -0.0001;
		numberOfFoodForaged = ((RoundForageEnvironment)(simulator.getEnvironment())).getNumberOfFoodSuccessfullyForaged();
	}
```

## getFitness

The getFitness method is called on the end of the each generation and should return the final fitness of the evolving controller. In this method the return value can be simply the fitness obtained during the current generation or can be the fitness obtain plus something, for example the number of preys consumed. 

An example of this method for a foraging task could be:

```java
	@Override
	public double getFitness() {
		return fitness + numberOfFoodForaged;
	}
```