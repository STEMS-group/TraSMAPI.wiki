<p align="center">
    <a href="https://github.com/STEMS-group/trasmapi">
        <img src="https://raw.githubusercontent.com/STEMS-group/trasmapi/master/img/trasmapi_logo.png" alt="trasmapi" />
    </a>
</p>

**TraSMAPI** is a generic API used as bridge for microscopic traffic simulators [(what is a microscopic simulator?)](https://github.com/STEMS-group/trasmapi/wiki/Simulation-Models) that allows real-time communication between agents in the urban traffic context (such as vehicles, traffic lights and pedestrians) and the environment created by  various simulators. This tool was developed at LIACC (Artificial Intelligence and Computer Science Laboratory), University of Porto.

This API offers a higher level of abstraction than most microscopic traffic simulators, in such a way that the solution is independent from the simulator in use.

# Table of contents		
	
* [Supported Simulators](#supported-simulators)
* [Usage](#usage)
 * [Basics and Ad-hoc Systems](#basics-and-ad-hoc-systems)
 * [Multi-Agent System Support](#multi-agent-system-support)
 * [Integrating TraSMAPI with JADE](#integrating-trasmapi-with-jade)
 * [Statistics Module](#statistics-module)		
* [Contributing](#contributing)		
* [Published papers](#published-papers)		
* [License](#license)		


# Supported Simulators
Currently, **TraSMAPI** only works with three microscopic simulators: [SUMO](http://www.sumo-sim.org/), [AIMSUN](https://www.aimsun.com/) and [ITSUMO](http://www.inf.ufrgs.br/maslab/traffic/itsumo/). To learn how to run the TraSMAPI API for the available simulators please have a look at their respective repository:
* [trasmapi-sumo](https://github.com/STEMS-group/trasmapi-sumo)
* [trasmapi-aimsun](https://github.com/STEMS-group/trasmapi-aimsun)
* [trasmapi-itsumo](https://github.com/STEMS-group/trasmapi-itsumo)

# Usage
**TraSMAPI** is written in Java. To use it in your project, create a _trasmapi_ folder/package and clone the _genAPI_ folder into there. After that simply implement the methods specified in the API according to the simulator you are using. As previously mentioned, this specialisation already exists for some simulators.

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

The majority of the simulation elements can be manipulated by associating them with objects of the language. Please look into the documentation of each [supported simulator](#supported-simulators) in order to understand how to achieve this.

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

## Integrating TraSMAPI with JADE 
_We are still working in this part of the documentation_

## Statistics Module
_We are still working in this part of the documentation_

# Contributing

We appreciate any help you could give by improving our code, documention, or by simpling [creating an issue](https://github.com/STEMS-group/trasmapi/issues). If you wish you can contact us at stems.group@gmail.com

## Supporting a New Simulator
We don't have any instructions for this. For the understanding of how you could do a new extension to **TraSMAPI**, have a look in the [supported simulators](#supported-simulators).

## Submitting a Pull Request
1. Fork it.
2. Create a branch (`git checkout -b my_trasmapi`)
3. Commit your changes (`git commit -am "Added message type"`)
4. Push to the branch (`git push origin my_trasmapi`)
5. Open a [Pull Request](https://github.com/STEMS-group/trasmapi/pulls)
6. Enjoy a refreshing Diet Coke and wait

# Published papers
* [Timóteo, Ivo JPM, et al. "TraSMAPI: An API oriented towards Multi-Agent Systems real-time interaction with multiple Traffic Simulators." Intelligent Transportation Systems (ITSC), 2010 13th International IEEE Conference on. IEEE, 2010.](http://www.cs.cmu.edu/~maraujo/papers/itsc10.pdf)
* [Timóteo, Ivo JPM, et al. "Using TraSMAPI for Developing Multi-Agent Intelligent Traffic Management Solutions." Advances on Practical Applications of Agents and Multiagent Systems. Springer Berlin Heidelberg, 2011. 119-128.](http://link.springer.com/chapter/10.1007%2F978-3-642-19875-5_16)
* [Timóteo, Ivo JPM, et al. "Using TraSMAPI for the assessment of multi-agent traffic management solutions." Progress in Artificial Intelligence 1.2 (2012): 157-164.](http://link.springer.com/article/10.1007%2Fs13748-012-0013-y)
* [Soares, Guilherme, et al. "An integrated framework for multi-agent traffic simulation using SUMO and JADE." SUMO2013, The first SUMO user conference. 2013.](http://paginas.fe.up.pt/~niadr/PUBLICATIONS/2013/SUMO2013b.pdf)
* [Vilarinho, C., Soares, G., Macedo, J., Tavares, J. P. & Rossetti, R. J. F. 2013. Capability-Enhanced AIMSUN with Real-Time Signal Timing Control. Procedia - Social and Behavioral Sciences, EWGT2013 – 16th Meeting of the EURO Working Group on Transportation, 262-221.](https://paginas.fe.up.pt/~niadr/PUBLICATIONS/2013/EWGT2013_AIMSUN.pdf)
* [Azevedo, Tiago, et al. "JADE, TraSMAPI and SUMO: a tool-chain for simulating traffic light control." Autonomous Agents and Multiagent Systems (AAMAS), 2014 8th International Workshop on Agents in Traffic and Transportation, ATT'14, held at the Thirteenth International Joint Conference on. 2014 ](http://agents.fel.cvut.cz/att2014/att2014_paper_16.pdf)
* [Vilarinho, C. & Tavares, J. P. 2014. Real-time traffic signal settings at an isolated signal control intersection Transportation Research Procedia (TRPRO264)](https://www.researchgate.net/publication/275529329_Real-time_Traffic_Signal_Settings_at_an_Isolated_Signal_Control_Intersection)
* [Vilarinho, C., Tavares, J. P. & Rossetti, R. J. 2015. A Conceptual MAS Model for Real-Time Traffic Control. Progress in Artificial Intelligence. Springer.](http://link.springer.com/chapter/10.1007%2F978-3-319-23485-4_17)

# License
Copyright 2016 STEMS-group

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.