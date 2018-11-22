### [Home](https://github.com/geez0x1/CompliantJointToolbox/wiki) -> [Technical Documentation](https://github.com/geez0x1/CompliantJointToolbox/wiki/Technical-Documentation) -> Simulink Library

This page discusses the Simulink block library that is included in the _Compliant Joint Toolbox_.

# Simulink Library

## Models
At this moment, the CJT includes three model blocks. Two concern the electrical subsystem, and the third implements the mechanical subsystem:

- **JointElectricalSubsystem**: Implements the single-phase electrical dynamics of the joint model, the current of which is directly proportional to the generated electromotive torque `motorTorque`;
- **JointElectricalSubsystem with d-q axes**: Similar to _JointElectricalSubsystem_, however implements a two-phase model with separate d-q (direct and quadrature) currents;
- **JointMechanicalSubsystem**: Implements the mechanical dynamics of the joint model.

By connecting the `motorTorque` output of the electrical dynamics model to the `motorTorque` input of the mechanical dynamics model, and the `jointBus` output of the mechanical dynamics to the corresponding input on the electrical dynamics model, these blocks may be used in conjunction to simulate a full joint. In a similar way, the necessary controllers for position, torque, and current control may be cascaded.

The image below shows an overview of the Simulink model library.
<img src="https://github.com/geez0x1/CompliantJointToolbox/wiki/images/simulink_models.png" alt="Simulink models">

## Controllers
Test
<img src="https://github.com/geez0x1/CompliantJointToolbox/wiki/images/simulink_controllers.png" alt="Simulink controllers">

## Observers
Test
<img src="https://github.com/geez0x1/CompliantJointToolbox/wiki/images/simulink_observers.png" alt="Simulink observers">