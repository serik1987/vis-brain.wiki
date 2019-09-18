# Simulation parameters
Here you can see reference manual on all simulation parameters. How to adjust these parameters is given in the previous section.

So, let's start...

# world model

This is a standard model. When you start your application only this model and all its children will be simulated.
Absence of this model will fail the simulation process. The model can be overwritten by adjusting the following properties:

`application` child model that contains general simulation parameters (number of processes to start, integration steps etc.). [Click for details](https://github.com/serik1987/vis-brain/wiki/application-model)

`brain` child model describing configuration of the simulated network and properties of its units

`stimulus` configuration of the stimulus that will be applied to the network

`analysis` list of analyzing tools

`job` general simulation flow parameters
