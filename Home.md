<p align="center">
    <a href="https://github.com/STEMS-group/trasmapi">
        <img src="https://raw.githubusercontent.com/STEMS-group/trasmapi/master/img/trasmapi_logo.png" alt="trasmapi" />
    </a>
</p>

**TraSMAPI** can be seen as a generic API for microscopic traffic that allows real-time communication between agents of urban traffic management (such as vehicles and traffic signals) and the environment created by various simulators. This tool was developed in LIACC (Artificial Intelligence and Computer Science Laboratory), University of Porto.

This API offers a higher abstraction level than most of microscopic traffic simulators in such a way that the solution is independent from the microscopic simulator to use.

[TOC]

# Supported Simulators
Currently, **TraSMAPI** only works with three microscopic simulators: [SUMO](https://github.com/STEMS-group/trasmapi-sumo), [AIMSUN](https://github.com/STEMS-group/trasmapi-aimsun) and [ITSUMO](https://github.com/STEMS-group/trasmapi-itsumo). Please have a look:
* [trasmapi-sumo](https://github.com/STEMS-group/trasmapi-sumo)
* [trasmapi-aimsun](https://github.com/STEMS-group/trasmapi-aimsun)
* [trasmapi-itsumo](https://github.com/STEMS-group/trasmapi-itsumo)

# Usage
**TraSMAPI** is implemented under the Java programming language. For using it in your Java project, create a _trasmapi_ package and clone the _genAPI_ folder into there.

## Basics and Ad-hoc Systems

As **TraSMAPI** was developed with object oriented design at its core, both the simulation objects and the simulator itself are objects of the language. 

### Initialisation and Configuration

Any system developed based on this tool will have an instance of the class _TraSMAPI_. Inside the application, it represents the simulator and any communication with the simulator in general will be made through this instance. A typical setup of the system would be the following code:

```java
TraSMAPI api = new TraSMAPI(simulatorParam); 
List<String> params = new ArrayList<String>();
params.add(stringParam);
api.launch(params);
api.connect("localhost", 8820);
```

In this example, _simulatorParam_ is used to specify the simulator **TraSMAPI** will use. Subsequently, the simulator is executed with parameters corresponding to a given _stringParam_. The parameters in particular change from simulator to simulator.
In reality, the _launch_ method is optional, as the simulator might be executed independently of **TraSMAPI**. After being executed, we request **TraSMAPI** to connect via sockets to the simulator using the method _connect_.

### Basic Simulation Controls

The basic operation in simulation control is the request to execute a new simulation step. That is achieved though the _simulationStep_ method. A typical execution cycle would look like this:
```java
while(true)
{
   if(!api.simulationStep(0))
      break;
}
api.close();
```
The _close_ method is called with the objective of closing the connection to the simulator. If the simulator was launched though the framework, then it will also be closed

### Interaction with simulation elements

The majority of the simulation elements can be manipulated by associating them with objects of the language. Please look into the documentation of each [supported simulator](#supported_simulators) in order to understand how to achieve this.

## Multi-Agent System Support

The importance of a multi-agent system (MAS) in this domain has been extensively covered in the literature. You can use **TraSMAPI**'s MAS module for developing these systems.

### Initialisation of a Multi-Agent System
The multi-agent system is composed of a main controller (an instance of the _Mas_ class) and a series of agents registered in it. (through the _addAgent_ method)
During the configuration of the system we need to instantiate several controlling elements, being the main cycle of the system similar to the one presented below:

```java
Mas mas = new Mas();
mas.addAgent(new TrafficLightAgent());
mas.start();

while(true)
{
   if(!api.simulationStep(0))
      break;
   mas.step(1);
}
        
mas.close();
api.close();
```

### Agent Specification
In the previous excerpt, please pay special attention to the use of the agent _TrafficLightAgent_. System agents correspond to classes derived of the superclass _Agent_ and implement a set of specific methods.
This would be a typical agent declaration:

```java
public class TrafficLightAgent extends Agent
{
   public void init()
   {
      (...)
   }
    
   public void action()
   {
      (...)
   }
    
   public void newMessage()
   {
      (...)
   }
    
   public void close()
   {
      (...)
   }
}
```

There are four methods that must be implemented:
* **init()** is executed when _Mas.start()_ is called. At this time, the developer must be declare the variables which correspond to simulation elements (traffic lights, lanes, induction loops, etc.). This is also where the agent should interacts with agents already in the simulation, exchanging messages relative to the strategy to be applied.
* **action()** is called at each simulation step; the agent usually queries the simulator and acts upon it.
* **newMessage()**. Although the agent might read his own inbox at the execution of the _action()_ method, this method is called whenever a new message is delivered; urgent messages that need to be processed in this simulation step shall be treated here.
* **close()**: this method is executed at the end of the simulation, when _Mas.close()_ is called. The agent must save any persistent information required for the next execution.

### Messages between Agents

Agents may exchange objects of the type _Message_ (or subclasses) between them, through the methods _broadcast(Message)_ or _sendMessage(Message, AgentId)_.

New messages may be read through the method _getMessage()_; a typical reading cycle will look like this:
```java
public void newMessage()
{
   while (getNumMessages() > 0)
   {
      Message m = getMessage();
      (...)
   }
}
```

An agent may obtain the sender through the _getFrom()_ method. As the messages may be subclasses of the class _Message_, there is no need to parse them. The sender agent encapsulates the information in variables to be read by the receiver.

# Contributing

We appreciate any help you could give by improving our code, documention, or by simpling [creating an issue](https://github.com/STEMS-group/trasmapi/issues).

## Supporting a New Simulator
We don't have any instructions for this. For the understanding of how you could do a new extension to **TraSMAPI**, have a look in the [supported simulators](#supported_simulators).

## Submitting a Pull Request
1. Fork it.
2. Create a branch (`git checkout -b my_trasmapi`)
3. Commit your changes (`git commit -am "Added message type"`)
4. Push to the branch (`git push origin my_trasmapi`)
5. Open a [Pull Request](https://github.com/STEMS-group/trasmapi/pulls)
6. Enjoy a refreshing Diet Coke and wait