## Introduction

JBotEvolver is modular, and its core is composed of two different projects. If you intend on using the simulator to evolve controllers, both projects should be checked-out from the repository. You can then use them as external libraries and create your own project that uses and extends the simulator's capabilities.

JBotSim - responsible for the simulated environment, robot models, controllers, physics, rendering, etc.
JBotEvolver - responsible for evolution-related code, such as evolutionary algorithms, evaluation function, populations, etc.