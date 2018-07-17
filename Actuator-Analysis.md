# Torque-Speed Diagram
![Torque-Speed Diagram](https://github.com/geez0x1/CompliantJointToolbox/wiki/images/TorqueSpeedDiagram.PNG)

The torque-speed diagram is frequently used to obtain an overview over the actuator capabilities. It illustrates the steady state operation (no acceleration) of the actuator when supplied with the rated voltage V_0. The available supply voltage is used to produce the motor current and to compensate for the back-emf voltage induced by the spinning motor. This results in the torque-speed boundary indicated by the solid black line in the figure above. The boundary connects the No-Load point characterized by the no-load torque τ_NL and the no-load speed dθ_NL with the stall point at the stall torque τ_Stall.  The intersection with the rated torque limit τ_R (blue dashed line) is the rated operating point. The speed at this point along the line is the rated speed dθ_R. The product of the two quantities is the rated mechanical power P_R,M. Operating points with a delivered mechanical power equal to the rated power are connected by a solid blue line. 

The diagram indicates the rated operating range as blue shaded area. The amount of electrically generated torque required to overcome friction is illustrated as red shaded area.
The intersection of the torque-speed boundary with the peak torque τ_max (red dashed line) defines the peak operating point. The product with the speed at this point defines the peak mechanical power (red solid curve).

The true actuator behaviour varies from the depicted nominal diagram due to parameter tolerances (winding resistance, torque constant, friction) and thermal influences (friction, permanent magnet properties) on the torque generation. 
Since the diagram ignores acceleration and deceleration of the actuator shaft, torque and speed reserves should be considered when choosing a motor based on this diagram. 

# Efficiency Diagram
![Efficiency Diagram](https://github.com/geez0x1/CompliantJointToolbox/wiki/images/Efficiency.PNG)

The actuator efficiency varies with the operating point as visible in the figure. BLDC motors display a single efficiency maximum. The efficiency at very low torques is poor, because most of the generated mechanical power is used to overcome friction. The efficiency also drops for very high torques, where electrical losses dominate. 

# Thermal Operation Characteristics
![Thermal Operation Characteristics](https://github.com/geez0x1/CompliantJointToolbox/wiki/images/thermal_characteristics.PNG)

The actuator can be continuously operated within the rated operation limits. The figure shows the rated operation limit as blue shaded area. Up to these limits, the actuator temperature will reside below the maximum admissible temperature t_max (red dashed line). 

The actuator can be intermittently overloaded up to the peak operation limits indicated by the red shaded area. During this intermittent operation, the actuator temperature will rise towards the maximum admissible temperature and eventually exceed it. For a given generated torque, the blue graph in \fig{fig:thermalChar} illustrates the time it takes the motor to heat up from ambient temperature (25 °C) to t_max. If the actuator heats up beyond this temperature, thermal wear to the windings must be expected.

Note that the characteristics displayed in the figure above must not be considered sharp boundaries. They are theoretical values considering the thermal resistances and time constants in the parameter table. Those parameters are obtained from a standardized experiment where the actuator without active cooling is mounted in free air against a plastic flange. The true thermal characteristics for a given application depends on many other parameters, such as the actuator operation history (actual winding temperature), true ambient temperature, humidity, the actual mounting and potential cooling of the motor.

# Torque-Bandwidth Map
![Torque-Bandwidth Map Locked Output](https://github.com/geez0x1/CompliantJointToolbox/wiki/images/Torque_Bandwidth_Plot.PNG)

While the torque-speed diagram considers static actuator operation, many robotic applications demand dynamic torque generation. A way to characterize the dynamic torque generation capability of an actuator consists of looking at the 3-dB cut-off frequency of the torque transfer function magnitude. Due to nonlinear friction, actuator compliance, current and voltage saturation as well as back-emf generation and the influence of the actual load, the achievable torque bandwidth of an actuator varies with the delivered torque amplitude and cannot be well characterized by just a single value.

A common technique to assess the achievable torque bandwidth of an actuator is to lock its output and control the actuator to track a sweep reference, i.e. a sinusoidal input signal with growing frequency. By determining the cut-off frequency of the resulting response, this technique yields the locked torque bandwidth of the actuator controlled by the implemented controller in the specific parameter tuning for the chosen sweep amplitude. 

The illustration in the figure above emerges from an extended procedure detailed in [1]. For any electrically generated torque between zero and peak torque, the graphic shows the 3-dB cut-off frequency that can be ideally attained with the actuator within its physical limits, irrespective of any eventual controller.

The dotted light grey line represents the case where the motor generates a sinusoidal torque with the amplitude matching the actuator rated torque. Analogously, the black dotted line corresponds to sinusoidal torque generation with the amplitude matching the actuator peak torque. The two lines indicate, the same generated torque amplitude allows to deliver different torque amplitudes at different cut-off frequencies.

The grey solid line illustrates the operation feasibility boundary. It computes from the minimum of the peak torque generation curve (black dotted line) and the back-EMF generation limit (black dashed line). The grey dashed line is the natural actuator frequency. The colour shade encodes the thermally admissible operation time at each frequency and torque amplitude considering the operation starts from motor windings at ambient temperature. The thermal restrictions apply.

In a similar way, the figure below illustrates the controller independent achievable torque bandwidth across different load inertias. This addresses fact that the actuator in practice is supposed to drive a certain link mechanism as a load. The graphic exclusively considers peak operation. The line colours from green to blue encode the ratio of the load inertia to the actuator inertia. The red solid line corresponds to the locked output case illustrated in \fig{fig:torFreqLock}, where the ratio becomes infinite. The black solid curve represents a link inertia equal to the actuator inertia, where the ratio equals one. The dashed black line is again the back-EMF generation limit for a damping-free actuator compliance. The grey dotted lines illustrate the same limit for non-zero internal damping. The set of theoretically reachable operating conditions is indicated by the red shaded area.

![Torque-Bandwidth Map Load](https://github.com/geez0x1/CompliantJointToolbox/wiki/images/Torque_Bandwidth_Plot_Moving_Load.PNG)