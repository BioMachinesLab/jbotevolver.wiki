![JBotEvolver Configuration Panel](http://miguelduarte.pt/media/jbotwiki/configuration.png)

An evolution can be set up using the GUI of JBotEvolver. To launch the setup GUI navigate to the **CombinedGui** class in the "evolutionaryrobotics" package and launch the program.

You can use the **CombinedGUI** class which allows you to configure the experiment directly in an interactive way. 

## Details

### Arguments
* **Output Name:** The name of the folder that will contain the results of this simulation.

* **Robot:** Currently only DifferentialDriveRobot is available. See [[here](https://github.com/BioMachinesLab/jbotevolver/wiki/Robot)] for differential drive robot. The front of this robot is indicated by the head of the arrow.

* **Sensor:** The type of sensor that will be used by the selected Robot.

* **Actuator:** The type of actuator that will be used by the selected Robot.

* **Controller:** The type of controller that will be used by the robot.

* **NeuralNetwork:** The type of neural network that will be used. Typically the CTRNNMultilayer should be chosen.

* **Population:** The type of population that will be used by the robot. Currently only MuLambdaPopulation is available.

* **Environment:** The type of environment in which the robot will operate. See [here](https://github.com/BioMachinesLab/jbotevolver/wiki/Environment) for more on the available environments and their options.

* **TaskExecutor:** The manner in which the running evolutions will be executed. Typically, ParallelTaskExecutor should be chosen for many-core computers, whereas SequentialTaskExecutor should be chosen for those with only one core.

* **Evolution:** The type of evolution that will be preformed. Typically GenerationalEvolution should be chosen.

* **EvaluationFunction:** The evaluation function according to which offspring will be chosen to reproduce.

## Attributes List

The selected sensors and actuators will appear in this section. Double click to see a preview.

## General Guidelines

All arguments must be specified. Once an argument is selected, the corresponding options should be verified. Then click the "Add to File" button in order to confirm and add the selected items to the configuration file. Certain combinations of the Sensor, Actuator, Environment, and EvaluationFunction arguments are not valid. To test if your configurations are valid, click on the "Test File" button. To run the simulation click "Run Evolution". See [[here](https://github.com/BioMachinesLab/jbotevolver/wiki/Evolution)] for information on the Evolution tab, and [[here](https://github.com/BioMachinesLab/jbotevolver/wiki/Results)] for information on viewing the results in the Results tab.

# Running Evolutions without CombinedGui

You can also setup the configuration file manually, and run an evolution by using the existing **EvolverMain** class, where you only need to indicate the location of the file:

```java
new EvolverMain(new String[]{"configuration_file.conf"});
```

Alternatively, JBotEvolver can be used as a library. The following is an example of how an evolution can be manually ran by using various methods of JBotEvolver:

```java
JBotEvolver jBotEvolver = new JBotEvolver(args);
TaskExecutor taskExecutor = TaskExecutor.getTaskExecutor(jBotEvolver, jBotEvolver.getArguments().get("--executor"));
taskExecutor.start();
Evolution evo = Evolution.getEvolution(jBotEvolver, taskExecutor, jBotEvolver.getArguments().get("--evolution"));
evo.executeEvolution();
taskExecutor.stopTasks();
```