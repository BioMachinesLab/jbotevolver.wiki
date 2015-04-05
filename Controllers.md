The **--controllers** argument set specifies what is going to control the robots defined with the **--robots** argument set. A separate copy of the controller will be instantiated for each robot. The controllers can be anything - preprogrammed, neural networks, etc.

## Artificial Neural Networks

Most of the work that we do with the simulator is related with neuroevolution. Therefore, neural networks play a big role. In order to setup an experiment with neural networks, it is necessary to select the NeuralNetworkController and choose which type of network to use. Most of the times, we use a continuous-time recurrent neural network. It can be configured like so:

```
--controllers
 	classname=NeuralNetworkController,
	network=(
		classname=CTRNNMultilayer,
		hiddennodes=10,
		inputs=auto,
		outputs=auto
	)
```

The number of hidden neurons can be also chosen with the *hiddennodes* argument. If the *auto* option is used, the input and output neurons of the network will be selected automatically from the robot's sensors and actuators. Otherwise, the inputs and outputs can be configured manually. Below is an example of manually choosing the inputs and outputs of the network:

```
--controllers
 	classname=NeuralNetworkController,
	network=(
		classname=CTRNNMultilayer,
		hiddennodes=10,
		inputs=(
			PreyCarriedNNInput=(
				classname=SensorNNInput,
				id=1
			),
			NestNNInput=(
				classname=SensorNNInput,
				id=2
			),
			PreyNNInput=(
				classname=SensorNNInput,
				id=3
			),	
		),
		outputs=(
			TwoWheelNNOutput=(
				classname=TwoWheelNNOutput,
				id=1
			),
		)
	)
```

### Creating an Input Neuron

For most sensors, the SimpleNNInput can be used. If you create a new sensor that requires multiple input neurons, create an NNInput with the same name as the sensor. Example: ExampleSensor -> ExampleNNInput. It is necessary to implement the **getNumberOfInputValues** and the **getValue** functions.

### Creating an Output Neuron

Every new actuator needs an output neuron class. Use the same name as the actuator for the output neuron (ExampleActuator -> ExampleNNOutput). It is necessary to implement the **getNumberOfOutputValues**, **setValue** and **apply** functions.

## Preprogrammed Controllers

A preprogrammed controller can be easily implemented by extending the Controller class. The most important function, which is called every timestep of the simulation, is **controlStep(double time)**. It is important that you **do not** try to implement control loops in this function. For instance, do not have code that loops until the robot moves X cm, since the robot will not actually move during the execution of the function. You should make decisions regarding the actuations of the robot only for the current timestep, and based on the robot's sensory readings, as they will only be applied later during the control cycle.