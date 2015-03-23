The **evaluation** argument specifies which evaluation/fitness function class will be loaded during simulation, and what arguments will be used to create it. The evaluation function refers to the function that measures controller performance and will have an impact on which controllers will be selected for reproduction in the next generation.

In order to create a different evaluation function, the EvaluationFunction class should be extended. By convention, we append the word "EvaluationFunction" to the class name of new evaluation function, such as ForagingEvaluationFunction, for instance.

Two main functions are needed for the environment to work properly:

# update

The update function is called every timestep (control cycle) of the simulation, rewarding (or penalizing) controllers according the specified function. An example of a fitness function for a foraging task, should give a large reward according the number of preys consumed, and a small reward for robots getting close to preys. The smaller component is called a *bootstrap*, and makes it easier for the evolutionary process to find solutions by creating a gradient towards the goal. To know more about the bootstrap problem, see the [Useful Information wiki page](https://github.com/BioMachinesLab/jbotevolver/wiki/Useful-Information).

Below is an example of a fitness function for a foraging task:

```java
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

It is important to understand that the update function is called *every timestep*. This means that there are several strategies to calculate the fitness score. One alternative is to calculate a small contribution at every timestep. This will give you an average of the performance of the controller over all timesteps of the simulation. The other alternative is to calculate the fitness only at the end. This will give you less information about *what* the robots did, not *how* they did it, which might make evolution more difficult in some cases.

## getFitness

The getFitness method is called on the end of the each sample and should return the final fitness of the evolving controller. In this method the return value can be simply the fitness obtained during the current timestep, or it can be the result of some calculation.

An example of this method for a foraging task could be:

```java
@Override
public double getFitness() {
	return fitness + numberOfFoodForaged;
}
```