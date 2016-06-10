## Documentation of the Compliant Joint Toolbox
This Wiki is meant to document the Compliant Joint Toolbox (CJT) and coordinate its work progress.

This is work that has just started off and is under heavy development. Expect fundamental changes here.

## TODO
The list below contains major tasks to be done soon prior to publication of the toolbox.

* Add individual function documentation
* Add global concept documentation (graphics)
* Set up unit test framework
* Remove inconsistencies in the code (naming, function calls, etc.), check modifications against unit tests
* Create examples and tutorial 
       1. Single joint with some controller (simplest example) 
       2. Drive a robot from the Robotics Toolbox by Peter Corke (how to connect with RTB)
       3. Join two actuators to act on one mechanism (create a joint actuation with an interaction input)
          For this, we need to modify the model structure. In particular, we need to add 3 lines to the B vector 
          along with the adjustments that follow from that. 
* Fix Headers in existing files (wrong license information, consistent headers), use genericJoint.m as example

