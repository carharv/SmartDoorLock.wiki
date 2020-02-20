Welcome to the SmartDoorLock wiki!

Things to note when creating your own Smart Door Lock from this project:
* Connecting the ground from the servo to the NodeMCU ESP8266 is crucial! If they are not connected you will experience servo jitter.
* Supplying clean power to the servo and NodeMCU is also very important. If you find the lock actuating by itself or jittering, try powering the servo and NodeMCU with a USB battery bank.
* The servo detaches from the NodeMCU after it locks or unlocks the door, and reattaches before it locks or unlocks the door. This is to stop the servo gears from being stripped in the case that the lock is turned manually, and to prevent excess power drain. My servo also makes a high pitched electronics whine when it is powered which does not occur when it is detached. 
