_This section doesn't require any additional skills_

# Model names

In vis-brain you can adjust simulation parameters for a certain model. You can't adjust parameters to simulate without specifying the model which parameters shall be adjusted.

Each model has its own name. The name of the model is an arbitrary sequence of latin letters and digits starting from the latin letter. Example of model names: `chan_Kd`, `l23_pyr`, `l4_int`, `lgn_on` etc.

# Model prototypes

All models in vis-brain can be separated into **standard models** and **custom models**. The standard model is embedded into vis-brain or vis-brain unit. In order to start the standard model you do nothing: just launch the application and it will simulate the model. However, if you want simulate your custom model you need to load some another network model, make its exact copy (such changes include adding/removing network layers, changing parameters, setting another **child models** etc.) and change parameters of the model copy. Such a process is called **model prototyping**. The model used as a base for creation your custom model is called the **model prototype**. Both standard and custom models can be used as model prototypes but the standard model has no prototype.

In order to clarify the concept of the model prototypes let's give the following examples.

**Example 1** V1 ring model

The newest model V1 ring rate model is given [here](https://link.springer.com/article/10.1134%2FS0006350918030119). The model was constructed by small changes in profile of horizontal connections in another model presented in [Ben-Yishai paper](https://www.ncbi.nlm.nih.gov/pubmed/7731993). The ring model is taken from the rate model of the uniform population. In this case, uniform rate model is a prototype for Ben-Yishai model and the Ben-Yishai model is a prototype for the newest model.

**Example 2** V1 Conductance-based refractory density (CBRD) model

The model is developed by [A.V. Chizhov](https://link.springer.com/article/10.1007%2Fs10827-013-0473-5). However, the model is based on population model for hippocampal pyramidal neurons ([Chizhov and Graham, 2007)](http://sci-hub.tw/https://journals.aps.org/pre/abstract/10.1103/PhysRevE.75.011924) because according to Chizhov's opinion, hippocampal pyramidal neurons are good model for V1 excitatory cells. This model is in turn the reduction of another model for hippocampal pyramidal cells given in the following paper:
L. Borg-Graham, in Cerebral Cortex, edited by P. S. Ulinski,
E. G. Jones, and A. Peters Plenum Press, New York, 1999,
Vol. 13, pp. 19–138.
One shall say the Borg-Graham's model is a prototype for the model published in (Chizhov and Graham, 2007) and (Chizhov and Graham, 2007) is a prototype for (Chizhov, 2014).
Moreover recently A.V. Chizhov has been published [another network model](https://link.springer.com/chapter/10.1007/978-3-030-30425-6_19) that accounts for the direction selectivity and (Chizhov, 2014) model is a prototype for this model.

# Parent and child models

Despite of model prototyping there is another operation on models available in vis-brain: model including. For instance, when you simulate some network layer you include different cell populations into the network (e.g., populations of excitatory and GABAergic cells). In order to simulate network populations you apply different channel models. Also simulation of the network is impossible without creating connections and application some connection models. Mexican hats, Gaussians, DOGs etc. are examples of the connection models. In this case we shall say:

**Channel models** are child models to the cell population models.

The same is truth for **synaptic models**.

**Cell population models** are child models to the layer models.

**Connection models** are also child models to the layer models.

Some **layer model** is a child model for V1 model.

All models of neural networks and their constituents shall be child models for the `brain` model. If the `brain` model is absent or you don't define this the simulation process will be failed.

The concept of **parent model** is analogical:

The `brain` model is parent to the layer models.

Layer models are parent to the connection models and cell population models.

Cell population models are parent to the synaptic and channel models.

# Technical models

The brain will not work properly when this is sensorily isolated. The `brain` model will not work under deprivation in any way. The `brain` shall receive sensory information, its activity shall be recorded by some methods and analyzed by some analyzers. So, some technical models were induced:

`application` model contains general properties of the application including: input and output files, number of processes to run, integration steps etc.

`stimulus` model corresponds to the visual stimulus

`analysis` model contains tools for registration and analysis of the neuronal signal

`job` model contains how the simulation experiment will be run and how the model parameters will be changed during the simulation start

`world` model is parent to the `application`, `stimulus`, `analysis` and `job` models. You shall define the `world` model for simulation to be completed. Failure to do this will fail the simulation process. Also, only `world` model and all its child models will be simulated, the other models will be ignored.

# Where simulation parameters were saved?

The simulation parameters were written in Javascript and were saved in special JS files (files with `.js` extension). These JS files can be created or changed manually if you have initial Javascript skills. To edit these files in Linux Ubuntu one can use GNU Nano editor:

```
nano my-file.js
```

Despite this option, there is also a possibility to use GUI tools for interactive create and edit for JS files. The option will be available later.

There are several types of models distinguished by where they are saved.

1. **Standard models** (see above). All of them are located in `/usr/local/lib/vis-brain/lib.js`. They are applied only when they are not overwritten by the user, project, current models. Standard models can't be changed both manually or in GUI model. However, they can be changed during the program update.

2. **User models**. All models described in `~/.vis-brain/lib.js` file. Each user has its own user models. The user models can be changed manually only.

3. **Project models**. These models are located in `project.js` file of the current model. If this file is absent, you can create this. Project models can be changed both manually and in GUI application. However, project models created manually can be changed only manually.

4. **Current models**. The models are contained in the file that is passed to vis-brain as command line arguments or available for editting from GUI. The model can be changed both manually and from GUI.

5. **Command line models**. The models are contained in custom JS code passed through command line arguments.

6. **Models passed through JSON**. These models are created in GUI mode only.

The models with the same names overwrite each other. The overwriting rules are the following:

* User models always overwrite standard models
* Project models always overwrite user models
* Current models always overwrite project models
* Command line models always overwrite current models
* Models passed through JSON always erases all other models even though they don't overwrite them directly.

[Next](https://github.com/serik1987/vis-brain/wiki/Creating-custom-models-in-console-mode)