The **--taskexecutor** argument indicates how the experiments will run. Three options are available: SequentialTaskExecutor, ParallelTaskExecutor, and ConillonTaskExecutor.

* **SequentialTaskExecutor**: Each sample will run sequentially, one after the other, using just one CPU core.
* **ParallelTaskExecutor**: All CPU cores will be used by executing several samples in parallel.
* **ConillonTaskExecutor**: All tasks will be executed on Conillon instead of the host computer. Check the .[https://github.com/BioMachinesLab/jbotevolver/wiki/Conilon](Conillon page) for more information.