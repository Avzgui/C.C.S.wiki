### Introduction

For this project we had to use different types of agents that had not at all the same behavior. A small ecosystem. 

So we've decided to find a general pattern design for programming our agents (and others). 

We thus reached a layered design, with each layer who defined a particularity of the agent.

![An agent's layered design pattern](http://avzgui.github.io/C.C.S/images/MSA_Agent_Layer_Design_Pattern.png?raw=true)

By corollary, the diagram of classes we used for the model side of our application looks like something like this.

![An agent's layered design pattern](http://avzgui.github.io/C.C.S/images/Class_diagram.png?raw=true)

### Layered Design Pattern

#### Environment

By definition an agent is dependent on its environment but an environment doesn't know and doesn't care if there are agents who navigates it or changes it.

So the environment layer is defined like this : 
* The environment can be navigated by agents.
* The environment guarantees the smooth functioning of its physical.
* The environment considers agents as any other parties making body of it.
* The environment can generate stimuli.

It's the only layer that doesn't define directly the agents, however the agents are maked to navigate on an environment, so the environment needs to be clearly defined before programming a single agent.

#### Interaction

#### Behavior

#### Reasonning

#### Memory

### Classes Definition

#### Model

#### Environment

#### Agent

#### Body

#### Brain

#### Project's Class Diagram