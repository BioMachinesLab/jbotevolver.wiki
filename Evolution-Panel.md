![JBotEvolver Evolution Panel](http://miguelduarte.pt/media/jbotwiki/evolution.png)

In the Evolution panel, you can see the progress of an ongoing evolution. The evolution should be started either:

* through the Configuration panel by clicking the "Run Evolution" button
* programmatically without a GUI, using the code that can be found in the **EvolverMain** class
```java
String[] ags = new String[]{"configuration_file.conf"};
JBotEvolver jBotEvolver = new JBotEvolver(args);
TaskExecutor taskExecutor = TaskExecutor.getTaskExecutor(jBotEvolver, jBotEvolver.getArguments().get("--executor"));
taskExecutor.start();
Evolution evo = Evolution.getEvolution(jBotEvolver, taskExecutor, jBotEvolver.getArguments().get("--evolution"));
evo.executeEvolution();
taskExecutor.stopTasks();
```

## Evolution GUI panel

In the GUI, several elements can be found:

* A graph that displays a real-time fitness plot of the completed generations
* A progress bar for the current generation and one for the overall evolution
* A button to stop the evolutionary process
* A status panel with the estimated time to finish (ETA), time elapsed, number of generations finished, and the fitness of the last generation (best, avg and worst)
* A renderer that shows a sample of the best individual from the last generation