# An Overview

![CJT architecture](https://github.com/geez0x1/CompliantJointToolbox/wiki/figures/CJT_Architecture.PNG)

The toolbox architecture is illustrated in the figure above. The *Compliant Joint Toolbox* adopts a variant of the factory pattern to create compliant joint model classes with different dynamic effects and parameter sets. The `jointBuilder` class forms the basis of this creational design. It utilizes the abstract `genericJoint` class as an interface and derives particular actuator model classes from this. The user specifies the compliant joint model or an entire set of different models in terms of physical parameter sets, the actuator topology and the nonlinear dynamics to be incorporated. Next, the user instantiates a `jointBuilder` and calls the `buildJoint` factory method, which implements the compliant joint model classes according to this specification. 


# The `genericJoint` Class

# The `jointBuilder` Class

# The `datasheetGenerator` Class

# Simulation \& Control