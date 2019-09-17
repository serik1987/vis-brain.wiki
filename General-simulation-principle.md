_Required skills for understanding: none_

The general principle of how the simulation works is depicted on the figure below. Please, open the figure in new window if this is not clear how to use it

![General simulation principle](https://github.com/serik1987/vis-brain/blob/master/general-configuration.png)

# Client/server architecture

The program simulation GUI is based on client/server architecture. This means that all PCs in your lab are divided into clients and servers. The client computer are used for small computations and the result representation including:
* reading/writing scientific papers;
* sometimes, low-level processing of experimental data;
* high-level processing of experimental and simulation data;
* plotting and saving graphs;
* creating and printing posters and presentation.

Simulation is a longtime process that is usually done in background mode, i.e., in the same time when you do activities mentioned above. Also, the simulation process doesn't stop or interrupt when you reload or shutdown your own PC. In order to solve both problems all network simulations shall be performed on another PCs which is called "servers". The servers are controlled remotedly from your own PC and, under certain priviledges, from your home or from a friedly lab. Nobody usually works on server, so keyboard, mouse or screen is not required for the server to work properly.

This is possible when the same PC is used both as server and as client. Such a way is called **standalone usage**. Another mode called **remote mode** implies that you don't work on the same PC as simulation starts and shall connect to the primary server by your institution network.

## Primary server and secondary server
When the simulation speed for the single server is not enough you can put another server in addition to the existent one. Both servers will share your computation task and will solve it in parallel which increase its speed. For the sake of security the secondary server is controlled by the primary server, not by your client computer. This is because the primary but not secondary server is responsible for authentication and for authorization.

Please, bear in mind how both servers shall be connected to. Primary server is the only server that shall be connected to your institution network. Also, another network called "brain simulation network" shall be built from all servers in your lab. This can be achievable by two methods:

1. You can attach two Ethernet cards to your primary server. The first is for connecting to the institution network and the second one is is for connecting to the switch which in turn will be connected to all secondary simulation computers. In this case please, don't forget to prohibit IP forwarding.

2. If your institution computers are interconnected to each other by means of hardware firewall you can adjust or ask to adjust the firewall properly.

## Personal advices on how to choose the Server

1) Processor: Intel Xeon. This is more suitable for floating point operations.
2) Operating memory: 32 GB minimum
3) Hard disk drive: 1TB if you don't want to save your experimental data on the server (old school method). > 10 TB if you do want this.
4) In addition the server shall be supported by the external hard disk drive. Copy all the data from the main HDD to your external HDD every weak to prevent information loss. Don't store your external HDD in the same room your server located to prevent the data loss e.g. due to fire.
5) Two ethernet on primary server and one ethernet on the secondary one. Use Gigabit ethernet.
6) Because the server doesn't use scree video adapter is optional but can be required by the motherboard. Please, bear in mind that Intel Xeon processors don't have graphical kernel.

## Physical and logical kernel.

If you read that your processor has 4 kernels and 8 threads this means that 4 kernels are physical and another 4 ones are logical. **Physical kernels** are put into your processor by the manufacturer. **Logical kernels** are created virtually by the operating system. Physically a single physical kernel will execute two jobs: the first one was sent to itself and the second one was sent to some logical kernel. However, in this case each of these jobs will be performed with slower speed. The overall speed can be either increased or decreased.

# How it works
## Application start
Application can be started in three ways
### Standalone start
In standalone start, the application will be launched on the same PC you currently work on. For standalone start, you usually open your terminal window, put the program name together with its command line options and press Enter. Then, the simulation starts.
The vis-brain is not sensitive to the HUP signal. Simply speaking, when you close your terminal window the application will not interrupt the job. The only way to stop the simulation processes is to use the  [kill](https://www.opennet.ru/man.shtml?topic=kill&category=1&russian=0) command together with [top](https://ru.wikipedia.org/wiki/Top).

### Remote start using SSH
May be inavailable from your smartphone.
In remote start, the user usually runs the SSH client by double-clicking on its icon. It usually looks like this

![PuTTY icon](https://cdn.pixabay.com/photo/2018/09/15/04/31/putty-3678638_960_720.png)

The SSH client connects to SSH server from primary server for the remote control. You will see a window looks like you Linux terminal. The following actions are the same as for standalone start: you put the program name and all its command line options. In any way you put your commands to the SSH client, the SSH client transmits them to SSH server. The SSH server runs them on your operating system which in turn 

### Start using HTTP protocol
In two previous methods the GUI interface is not available, so Linux skills and Javascript skills are required to use these methods. If you are not experienced in any of these technologies you need to use GUI interface for correct start of the simulation process. The only way to use the GUI interface is to start using HTTP protocol.

You can start GUI both in standalone or remote mode. In both ways you open your Web browser (HTTP client on the scheme). In the standalone mode you write the following code:

`http://localhost`

In remote mode you need to know IP address of the primary server within the Institution network. Ask your institute administration for it. This is important for the primary server to have static IP address within your Institution network. IP for the primary server is needed in order to create and enter the following line in the address field in your Web browser:

`http://XXX.XXX.XXX.XXX`

Substitute IP of your primary server within the institution network.

After you press Enter your HTTP client will connect to the HTTP server on the primary server and the graphical interface will be downloaded into your PC and started. You can use your GUI in order to adjust all necessary parameters. After adjustment will be completed press SIMULATE button.

During the simalation, the Web browser will transmit simulation parameters to the HTTP server. Then, HTTP server put them as command line options, create necessary command from the command line options and pass it to the operating system. The operating system will start vis-brain on the primary server.

## What is next?
### Reading simulation options
There are two formats where all simulation options will be saved.

1. Simulation options are saved as custom JS code. During their loading, the JS code loads to the V8 engine which reads the code, extracts the information about model configuration to it and passes such an information into vis-brain application.
2. JSON format. Options in JSON format are created by the HTTP client (Web browser) when you press the Simulate button. Then, these options were put into the request body and the request sends to the primary server. The HTTP server on the primary server takes the options from the request body and put them as the command options. Then, vis-brain reads the JSON line and puts then into V8 engine to parse. V8 extracts simulation options from the V8 text and puts them into vis-brain. vis-brain adjusts the neural network according to the data.

Hence, the program requires the V8 engine that shall be pre-installed.

### Creating child processes
vis-brain usually starts as a standalone process that can engage one kernel only. In order to engage all kernels the vis-brain starts another application called MPI. After such a start the vis-brain finishes the job and quites. However, MPI starts several instances of vis-brain depending on how much kernels your CPU has. Then, during the simulation process, each instance of vis-brain will perform a certain part of the simulation job while MPI will distribute the whole job among the processes and perform their intercommunication.

When the secondary server is engaged the MPI calls the SSH client on the primary server that in turn connects to the SSH server on the secondary server. The SSH server in turn starts the MPI on the secondary server and the connection between MPI on the primary server and MPI on the secondary server is established. All information transmission between vis-brain instances started on different computers will be provided by such a connection.

### Loading experimental data to fit
Experimental data are located on shared folder within on some of the servers. This is important for folder to be shared, that is to be available for any server. Also, the folder shall have the same path on all servers.
vis-brain reads the data from such a shared folder.

### Saving the simulation protocol and log files
In order to save the simulation results another empty folder shall be created for your project. The folder shall be shared for all secondary servers and must have the same absolue path on all servers. All vis-brain instances will write to this folder semi-simultaneously.