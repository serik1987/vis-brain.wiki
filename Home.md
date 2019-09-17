# Welcome to the vis-brain wiki!

This is a manual on how to simulate the data effectively.

On this page we will compare our software with the other different simulation softwares
and you will sure that this is a great idea to use exactly our software.

1. NEURON.
+ Very strong for cellular and subcellular models
+ Supports multi-processing computation
+ Parameter prototypes
- No scaleability
- Hybrid models (HH + non-HH) are created with very high complexity
- Enormously hard custom inter-processing communication
? uneffective and useless GUI

2. NEST.
+ Very strong for network apiking models (i.e., IF)
+ Supports multi-processing computation
- Model prototypes are absent
? Scaleability is under the question
- Hybrid models (IF + non-IF) are created with moderate complexity (OOP is not supported)
- Hard custom inter-processing communication
? No any GUI

3. Brain (by A.V.Chizhov)
+ Very strong for CBRD models, the only application that supports such models
- Doesn't support multi-processing communication, can't be run on clusters
- Changing network configuration is not available
+ Scalable
- Hybrid models are not supported
- No any multi-processing
+ Simple and highly functional GUI

4. vis-brain
+ Very strong for CBRD models, but other models were also supported
+ Supports multi-processing communication
+ Model prototypes are key feature of the model
+ Highly scalable
+ Hybrid models (GLM + CBRD) is a key feature of this application
+ Allows custom multi-processing (Use: Application::getCommunicator(), Application::lock, Application::unlock)
? GUi WEB application can be attached and is under constructionb