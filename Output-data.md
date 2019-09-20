All output data will be placed in a single output folder which will be created in the current folder. The folder will be created in such a way as no existent output folder will be overwritten. The folder created during the last program run will have a name satisfying the following template:

```
prefix_NNN_date
```

where:

`prefix` - the folder prefix which is taken from the model parameters. The parameter is: `world.application.output_folder_prefix`

`NNN` - the largest number among all folders satisfying given template

`date` - the date of the simulation start. The date has the following format: `YYYYMMDD` where `YYYY` is year, `MM` is month and `DD` is a day of month

Description of all files created in the folder will be given below

# Files containing information about the program status

`debug.log` in alpha version of the program it prints some service information for the program developers. In beta and final versions the file is absent

`simulation.log` current status of the simulation process. The only important line for this file is the last line. When the simulation is still in progress the line has the following format:
```
N:M:text
```
where `N` is number of simulation stages already completed, `M` is total number of all simulation stages, `text` is short description of the current simulation stage

`model-parameters.log` all model parameters set to the file. The parameters given in the `model-parameters.log` are different from another one set in the model by the following reasons:
1. When you miss some parameters their default values will be given
2. When you put non-necessary parameter in the model or mistyped in the parameter name the parameter will not be considered. The same is truth when you put js-files generated in new version of the program to the older version.
3. Any other reasons mentioned in warnings. These reasons are also duplicated in this file.

`warning.log` all warnings, errors and fatal errors

`failed.log` the file is created only when the program is abnormally terminated due to the fatal error. It contains the short description of the error.

[Previous](https://github.com/serik1987/vis-brain/wiki/During-the-program-job)
[Content](https://github.com/serik1987/vis-brain/wiki/Running-the-program)