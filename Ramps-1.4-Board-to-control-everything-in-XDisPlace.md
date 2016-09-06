The question is, why this board and not an TinyG or Smoothiboard. Cuz it is what it is :) We use [g2core](https://github.com/synthetos/g2/tree/edge-100) as firmware, i can change the methods very easy and the best point. It is not neccessary that i have an event system in chilipeppr. 

Put a Dispenser Drop ... old flavor:
1. Move machine to XYZ of SMD Pad
2. Pause main controller
3. Start dispenser stepper from a second arduino
4. unPause main controller
5. move to next position

Put a Dispenser Drop ... ramps flavor:
1. Move machine to XYZ of SMD Pad and start Stepper E to dispense

**The good thing, every action is written in G-Code and it's not neccessary to handle some events and so on. **

Planned Pinout for XDisPlace:
* XYZ Steppers => XYZ Stepper
* E0 => Pick and PLace Rotate Stepper
* E1 => Auger Pump Stepper
* Servo1 => Spindle Blocker
* FET E0 => PCB Solder Station
* FET E1 => Vacuum solenoid
* Fan => Cool down for soldered PCB

![MKS Board](http://reprap.org/mediawiki/images/thumb/0/07/MKS_GEN-1.jpg/800px-MKS_GEN-1.jpg)