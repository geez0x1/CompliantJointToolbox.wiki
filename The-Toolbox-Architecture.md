# An Overview

![CJT architecture](https://github.com/geez0x1/CompliantJointToolbox/wiki/figures/CJT_Architecture.PNG)

The toolbox architecture is illustrated in the figure above. The *Compliant Joint Toolbox* adopts a variant of the factory pattern to create compliant joint model classes with different dynamic effects and parameter sets. The `jointBuilder` class forms the basis of this creational design. It utilizes the abstract `genericJoint` class as an interface and derives particular actuator model classes from this. The user specifies the compliant joint model or an entire set of different models in terms of physical parameter sets, the actuator topology and the nonlinear dynamics to be incorporated. Next, the user instantiates a `jointBuilder` and calls the `buildJoint` factory method, which implements the compliant joint model classes according to this specification. 

The toolbox architecture is illustrated in the figure above. The *Compliant Joint Toolbox* adopts a variant of the factory pattern to create compliant joint model classes with different dynamic effects and parameter sets. The `jointBuilder` class forms the basis of this creational design. It utilizes the abstract `genericJoint` class as an interface and derives particular actuator model classes from this. The user specifies the compliant joint model or an entire set of different models in terms of physical parameter sets, the actuator topology and the nonlinear dynamics to be incorporated. Next, the user instantiates a `jointBuilder` and calls the `buildJoint` factory method, which implements the compliant joint model classes according to this specification. 

# The `genericJoint` Class

The `genericJoint` class is the virtual class serving as a molding blank for all actuator model classes created by `jointBuilder` class objects. It is a container for all joint parameters, assigns default values to them and defines generic methods to access the joint properties.

For a full description of `genericJoint` properties and , type: 

``` matlab
doc genericJoint
``` 

The methods of the `genericJoint` class offer the conversion between discrete and continuous time representations of state space models and transfer functions, transform reflected inertia and friction parameters between motor and load side, compute motor characteristics such as torque-speed slope, no-load speed, stall torque etc. The class can convert between numeric and symbolic model representations, if the Symbolic Math Toolbox™ is available on the user's machine.

# The `jointBuilder` Class

The number and complexity of the relevant dynamic effects vary from actuator to actuator and depending on the user's design or control objective. The same principal dynamics lead to diverse results when parametrized differently. As indicated in the bottom center of the figure above, the `jointBuilder` class assembles parameter sets, actuator types and nonlinear dynamics into `jointModel` class definitions derived from the virtual `genericJoint` class and stores them in individual m-files. 

By default, the *Compliant Joint Toolbox* locates parameter sets in the directory `toolboxroot/params`, while the actuator model types and nonlinear terms are prototyped in `toolboxroot/model/`. The `jointBuilder` stores the created m-files in the built directory specified via the `jointBuilderBuildDir`.

# The `datasheetGenerator` Class

The `datasheetGenerator` is an independent module that provides public method interface to create figures displaying the actuator characteristics such as the torque-speed curve, efficiency curve, torque bandwidth, thermal operation characteristics, etc. The graphs allow the user to investigate and analyse capabilities of an actuator or to compare a whole family of actuators as well as the impact of different dynamic effects on the actuator performance.

Beyond that, the class can generate fully formatted datasheet files for actuator models created by the `jointBuilder`. Therefore it relies on a *LaTeX*-environment installed on the user's machine. The generated datasheets comprise a table listing the parameters of the actuator along with the figures. The datasheet includes descriptions for each individual parameter and plot. 

An example datasheet for a joint class called *Example Joint* looks like this:
![Example Datasheet](https://github.com/geez0x1/CompliantJointToolbox/wiki/figures/example_datasheet.PNG)


# Simulation \& Control

Being a result of research efforts on the modelling, design and control of torque controllable robot actuators, the *Compliant Joint Toolbox* features a Simulink block library providing state of the art torque controllers. 

The controllers are implemented in discrete time masked Simulink blocks and use previously generated joint model classes for their configuration and tuning. This way the Simulink code generation and real-time control features (Mathworks® Real-time and/or Coder Toolboxes required) can be exploited with the *Compliant Joint Toolbox* to rapidly prototype a control system for an experimental hardware setup. 

The contents of the block library are summarized in the figure below.


[[https://cdn.rawgit.com/geez0x1/CompliantJointToolbox/wiki/figures/SimulinkLibrary.svg|alt=CJT Simulink Block Library]]
