## Building joint classes - the JointBuilder class, genericJoint and generated joint classes
To build joint models, this library uses an approach similar to the so-called factory design pattern. The `jointBuilder` class builds a new class, based on the specified parameters, linear model name and (optional) nonlinear model(s) and an optional user-defined class name. The newly-created class (e.g. `My_new_joint`) is derived from a generic joint class `genericJoint`, thus inheriting all of its functionality. Depending on the chosen models, the class implements different dynamics functions.

The diagram below presents an overview of the `jointBuilder` class and the resulting built classes.

[[https://cdn.rawgit.com/geez0x1/CompliantJointToolbox/master/doc/CompliantJointToolbox_classes.svg|alt=Class overview]]