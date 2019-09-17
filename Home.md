# Welcome to the vis-brain!

This is a framework to construct, adjust and start all neurophysiological models in similar way. The strong feature of the program is this is not typical for a certain cellular or network model. Any models or their combinations are available for usage.

## Why vis-brain?
* vis-brain has unrestricted unlimited applicability. Any neural network model can be embedded into the vis-brain. The program supports GLM models, support for CBRD will be added in 2020, support for the other types of the models will be available later. If the single cell model is absent in the set of the standard models it can be added by writing custom vis-brain units or downloading them;
* support for parallel computation;
* support for model prototypes that facilitates the program adjustment and use the previous simulation results;
* highly scalable. Uncrease in number of cells/layer will not lead to slow in the program job in geometric progression;
* different networks constructed with different models may be effectively connected to each other;
* custom-made interprocess communication is easy to create;
* highly quick simulations + data processing;
* embedded fit to the native experimental data via machine learning will be available in 2020;
* GUI will be available in 2021;
* Remote control is possible. This is not required to go for a job in order to start the simulation process (if you ask your Instite administration to open access to the simulation server);
* Can be placed into Bash/Matlab/Python loop.

## Required skills
We tried to create this program in such a way that it has clear and comprehensive interface that doesn't require any additional computer or programming skills. However, for complete of installation and adjustment process at least one person from your lab/institute shall have the following skills:
* Advanced computer skills;
* Linux (including Linux command line);
* Javascript (initial skills + `Object.create` + `Object.assign`, DOM or Node.js is not required).