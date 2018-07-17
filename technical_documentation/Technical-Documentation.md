### [Home](https://github.com/geez0x1/CompliantJointToolbox/wiki) -> Technical Documentation

The following pages provide an overview over the features and basic principles of the _Compliant_Joint_Toolbox_. 

The _Compliant Joint Toolbox_ is implemented in MATLAB/Simulink, which is a proprietary software suite for technical computing and rapid algorithm prototyping. The MATLAB language is interpreted, requires low learning efforts, ships with numerous state-of-the-art algorithms and visualization tools and therefore has a short time to productivity.

The Python language shares most of the features above. Being non-proprietary, Python would have been the author’s preferred choice to implement Compliant Joint Toolbox and make it available to the community entirely for free. However, the crucial aspect that has triggered the decision against a purely non-proprietary solution is the lack
of a mature and sufficiently powerful open alternative for the features offered by the Simulink Real-Time Toolbox.
It offers the chance to quickly interface with the actuator hardware based on standard industrial protocols. This
allows to rapidly develop, deploy, tune and test models and controllers on different actuator hardware and even with the actuator hardware-in-the-loop. Minimizing the time and effort required to port developed concepts from simulation to experiments, improves realism in research.

The remainder of this tour has the following outline:

## [The Toolbox Architecture](https://github.com/geez0x1/CompliantJointToolbox/wiki/The-Toolbox-Architecture)
This section of the Wiki introduces the reader into the basic design concept behind the _Compliant Joint Toolbox_ along with its core modules.

## [Directory Structure](https://github.com/geez0x1/CompliantJointToolbox/wiki/Directory-Structure)
Explains how the toolbox is organized in different directories.

## [Actuator Analysis](https://github.com/geez0x1/CompliantJointToolbox/wiki/Actuator-Analysis)
This section of the Wiki explains, how the _Compliant Joint Toolbox_ can be used for model based analysis and control development of compliant actuators. 

## [Interfacing with Hardware](https://github.com/geez0x1/CompliantJointToolbox/wiki/Interfacing-with-Hardware)
Briefly describes how the _Compliant Joint Toolbox_ can be used to interface actuator hardware.

## [Examples](https://github.com/geez0x1/CompliantJointToolbox/wiki/Inspect-Examples)
Explains, how to get access to examples and further information.

## [Dependencies and Compatibility](https://github.com/geez0x1/CompliantJointToolbox/wiki/Compatibility-and-Dependencies)
Lists dependencies to required MATLAB toolboxes and other software required to use particular features of the _Compliant Joint Toolbox_.
