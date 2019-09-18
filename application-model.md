_Usually a parent for [world model](https://github.com/serik1987/vis-brain/wiki/List-of-all-available-models)_

the model contains general simulation parameters among which are the following ones:

`type` always `application`. Using another value will always cause an error (string parameter)

`parent` name of the parent process. Put `mpirun` if you installed MPICH as your simulation software. (string parameter)

`configuration_mode` defines the way of distribution of computation speed among primary and secondary servers.
`simple` if all job shall be executed on the single server only. `external` if the job shall be distributed among the servers (string parameter)

`source` an absolute path to the MPI configuration file. For `simple` mode this option is ignored. For `external` mode it contains list of all servers (both primary and secondary) together with number of processes for each server. See MPICH help for how to create the configuration file (string parameter)

`process_number` total number of all processes, The program will restart until actual number of all processes will not be equal to the desired one taken from this parameter (integer parameter)

`output_folder_prefix` prefix for the folder that contains input experimental data, log files and the output data. The general folder name will have the following format: folder-prefix_NNN_20190915 where NNN is some number (000 if the folder doesn't exist)

`log` child object corresponding to the logging system and where the log shall be written