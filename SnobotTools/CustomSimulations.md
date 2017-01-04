
# Creating a simulator
Typically on the Arctic Warriors, we create simulator classes in the package com.snobot.simulator.robot_sim under the project 2017Simulator.  If the simulator class accesses constants or wants to downcast the RobotBase class into a certain implementation, you must update the 2017Simulator project to have a dependency to your robot

During construction of your simulator, you should set up all of the mappings between output devices (SpeedControllers, etc) and input devices (Potentiometers, Encoders, Limit Switches, etc).  See [Our Teaching example](https://github.com/ArcticWarriors/snobot-2017/blob/master/Simulator/2017Simulator/src/com/snobot/simulator/robot_sim/TeachingRobotSimulator.java)

# Standard Feedback Systems

## Hooking up a motor to a input sensor
TODO: Fill in


# Motor Simulations

## Simple Motor Simulations
You can use SimpleMotorSimulator to do a very simplistic simulation of a motor.  You can give it a max speed, and the model will assume a linear response based on the voltage given to the attached SpeedController.  That is, if you give it .5=50% voltage, it immediately go to 50% of the max speed.  If you give it -.1, it will immediately go to 10% of the max speed in the reverse direction.  This is often a good starting point for simulations if you don't know the detailed mechanical/motor constraints for the system, but is a naive approach since it does not factor in current draw, inertia, etc.

## Advanced Motor Simulations
The advanced motor simulations make an attempt to factor in some physical characteristics of the system, including the motors used and the load applied to the motor

### Constant Load
The StaticLoadDcMotor simulator can be used when the load of the system remains relatively constant.  This is a good simulator for components like the drive train, which is not effected by gravity or (usually) other outside forces.

The StaticLoadDcMotor simulator takes a DcMotorModel, and a load to simulate the movement of the system.

### Gravity Assisted Load
The GravityLoadDcMotorSim can be used with a system that moves up and down, like a simple elevator system.  Typically, without external forces like a counter-weight, the system will move faster down than it will up, and might tend to drift downwards if a brake is not applied to the speed controller.

The GravityLoadDcMotorSim takes a DcMotorModel, and a load to simulate the movement of the system.

### Rotary Load
The RotationalLoadDcMotorSim can be used when you have an arm rotating around a fixed point with a constant load about its moment.  The speed controllers units should be given in radians.  Based on the rotation of the arm, the load will be different.  For example, when it is parallel to the ground, the load will be much more than if the arm is perpendicular to the ground, as gravity will have a much larger effect.

The RotationalLoadDcMotorSim takes a DcMotorModel, a load, and uses the angle of the system to simulate the movement of the system.

# Advanced Feedback Systems
If you have the desire to simulate more advanced systems, such as "Where would the camera tell me the target is based on my current location" or anything else that is not supported by default, you can create a custom ISimulatorUpdater.  By implementing this interface, you have access to the robot so that you can ask it for subcomponents (if they are exposed), and update sensor inputs based on their results.  This is the general concept behind the TankDriveGyroSimulator and the PoteniometerSimulator, with a slightly more advanced approach