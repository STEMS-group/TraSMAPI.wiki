# TraSMAPI - The basics

This document aims to provide the reader the knowledge required for the development of applications using TraSMAPI from a practical point of view. For the understanding of this document, we consider essential for the reader to be familiar with the JAVA programming language.

## Basics and ad-hoc systems
As TraSMAPI was developed with object oriented design at its core, both the simulation objects and the simulator itself are objects of the language. However, the configuration of the simulator will not be tackled in this tutorial.

### Initialization and configuration
Any system developed based on this tool will have an instance of the class _TraSMAPI_. Inside the application, it represents the simulator and any communication with the simulator in general will be made through this instance.
A typical setup of the system would be the following code ([utility class SumoConfig can be seen here](https://gist.github.com/tjiagoM/08e436e7e37f8fa006ac)):

        // Sumo initialization.
        Sumo sumo = new Sumo("guisim");
        List<String> params = new ArrayList<String>();
        params.add("-c=TlMap/map.sumo.cfg");
        
        try {
            SumoConfig conf = SumoConfig.load("TlMap/map.sumo.cfg");
            sumo.addParameters(params);
            sumo.addConnections("localhost", conf.getLocalPort());
        } catch (Exception e) {
            e.printStackTrace();
        }

        // TraSMAPI initialization.
        final TraSMAPI api = new TraSMAPI(); 
        api.addSimulator(sumo);
        api.launch();
        api.connect();
        api.start();  

In this example, TraSMAPI was setup to work with the graphical version of the SUMO simulator. Subsequently, the simulator is executed with parameters corresponding to a given road network. The parameters in particular change from simulator to simulator and won't be analyzed in this tutorial. After being executed, we request TraSMAPI to connect via sockets to the simulator using the method _connect_.

### Basic simulation controls
The basic operation in simulation control is the request to execute a new simulation step. That is achieved though the _simulationStep_ method. A typical execution cycle would look like this:

        while(true)
        {
            int currentStep = SumoCom.getCurrentSimStep();
            if(!api.simulationStep(0))
                break;
        }
        api.close();

The _close_ method is called with the objective of closing the connection to the simulator. If the simulator was launched though the framework, then it will also be closed.


### Interaction with simulation elements
The majority of the simulation elements can be manipulated by associating them with objects of the language. Examples include induction loops, traffic lights and vehicles. In the rest of the section, we will use a traffic light to illustrate this interaction.

Relating an object with a simulation element is a simple task, as long as the programmer knows the associated identifier.

    TrafficLight tl = new SumoTrafficLight("tl0"); 

This shows how to associate an object, _tl_, a _TrafficLight_, with a Sumo traffic light whose identifier is _tl0_.
Some simulators offer the possibility of listing the elements of  given type. Whenever that is possible, static methods have been implemented in the corresponding classes. This methods are considered an extra to the basic functionality and should be avoided as they compromise portability. For reference, this would be the aspect of an invocation of this kind:

    String[] tlIdList = SumoTrafficLight.getTrafficLightsIDList();

Modifying the state of a traffic light implies the definition of its colour for each of its lanes. The instantiation of the class _Lane_ is made similarly to that of other objects, and will not be detailed.

The _TrafficLight_ object has a method dedicated to change its colour for a given set of lanes. This method receives a vector of the lanes and the corresponding colour, for example:

    Lane[] horLanes = {new SumoLane("1i_0"),new SumoLane("2i_0")};
    tl.changeTrafficLightLanes(horLanes, 'G');


## Development of multi-agent systems
The importance of multi-agent systems in this domain has been extensively covered in the literature. Using the framework to develop this systems does not require a complete restructure of the application, as the fundamental principles have been kept.

**(WE ARE STILL WORKING IN THIS PART OF THE TUTORIAL)**