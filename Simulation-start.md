In order to start the simulation process you need to adjust the simulation parameters before. Please, [go here](https://github.com/serik1987/vis-brain/wiki/Setting-model-parameters) to know how to start them.

# Console mode

_Requires Linux skills_

You can start the simulation process in the console mode. This mode can be achieved by calling the Linux Terminal when you simulate in standalone mode or SSH client (e.g., PuTTY) when you simulate in remote mode.

The simple way to start the simulation process is to use the following command:

```
vis-brain
```

The program will load all Standard, User and Project models and simulate the `world` model and all its child models. Any model that is not a child of the `world` model will be ignored.

If you want to specify current models in addition to the models mentioned above you can create new js file (let's say it as `example.js`) and describe them in this file. Then, apply the following command to take the current models into consideration

```
vis-brain --model example.js
```

If you want to change the model parameters you can specify a corresponding JS code for such a change. An example command for this is the following:

```
vis-brain --set "world.application.process_number=8;"
```

Quotting the code is important because otherwise Linux may split the code into several Syntax-incorrect pieces. The quotes will be parsed by the Bash, not by JS engine.

to print the help try the following command:

```
vis-brain --help
```

# Interaction between console and GUI
_For developers only_

When the user load the web page or updates the model parameters, HTTP server launches the vis-brain with the following command line arguments:

```
vis-brain --gui
```

In this case vis-brain doesn't start the simulation process but execute JS code in standard, user, project, current and command-line models. The resultant parameter set is represented as JSON object. The application will print it to the standard output stream (all other messages are directed to the error stream). Such a stream may read this stream and send it to the HTTP client. For instance, in PHP the following line will do this:

`print shell_exec("vis-brain --gui")`

HTTP client provides the way to interactive parameters change and sends the HTTP server another JSON data. These data shall be put by the HTTP server to the command line in the following way:

```
vis-brain --update json-data-to-update
```
``` 

[Content](https://github.com/serik1987/vis-brain/wiki/Running-the-program)
[Next](https://github.com/serik1987/vis-brain/wiki/During-the-program-job)