## Introduction

The results of a completed or in progress simulation can be seen by clicking on the Results tab.

## Overview of Files and Folders

In the directory tree navigate to the JBotEvolver directory. Inside this directory find a directory containing your results. The name is what was entered in the "Output Name" text field in the Configuration tab for the simulation. The file with this name followed by a ".conf" extension contains the configurations used in that simulation. It can be viewed by highlighting it and clicking on the "Edit" button.

### Inside the Results Folder

* arguments.conf This file also contains the chosen configuration for this simulation. Highlight and click the "Edit" button to view.

* fitness.log This file contains the numerical data of the simulation, including the average and worst fitness of each generation, as well as the date and time on which the evolution was run. Highlight and click the "Edit" button to view.

* showbest_current.conf Double click on this file to enable viewing the best current evolution. See below for detailed controls.

* Click Plot Fitness at any time to see a graphical plot of the fitness for each generation.

### Viewing Previous Evolutions

* The Start/Pause button This button plays and pauses the progress of the evolution.

* Sleep between control steps (ms) This slider adjusts the speed. The more ms between each control step, the slower the progress displays.

* Play position This slider allows one to jump to different points in time of the evolution.

* Control step This text field shows the current control step