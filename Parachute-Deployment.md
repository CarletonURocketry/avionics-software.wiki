### Parachute deployment 

#### General Overview
When our rocket has reached apogee, it's time to deploy the parachute. The first parachute that is released is the 'drogue'. It's a small parachute that aligns the rocket, stabilizing it from a tumble into a straight descent. This parachute slow down the rocket, but not enough to land safety. That's where the 'main' parachute comes in. The main parachute is a big parachute that is deployed when the rocket is closer to the earth's surface. If we released this parachute too early in the descent, then there is a good chance that the rocket, floating down softly towards the earth, will be pushed far far away by the gust, never to be seen again. Therefore, we want to release the main parachute as late into the descent as possible.

#### Software Overview
The deployment of the parachute is controlled by a file called 'Deployment.c'. This file depends on several other files (see fig. 1). Deployment.c relies on functions associated with the **ms5611 module** and the **mpu9250 module**. Briefly, ms5611 is the name of the altimeter that we use to measure the altitude of the rocket, and mpu9250 is the name of a 3-in-1 module that contains a 3-axis accelerator, a 3-axis gyrometer, and a compass. Both of these modules are stationed on the **Sensor board**. Note the presence of 'E-match pin 1' and 'E-match pin 2'. These are two pins that are connected to the micro controller. When the micro controller applies a voltage on these pins, it sets of a chain of events that ultimately causes the deployment of the parachute.  

<img src="https://user-images.githubusercontent.com/54005869/182970837-a2521127-01fd-419b-9309-95d8f2eacbf2.png" width="600" />

##### Figure 1: File Tree of Deployment Code 



#### Parachute Deployment Software Sequence
The state the rocket can be defined by the status of the parachute deployment system. The diagram shown below (Fig. 2) describes these states briefly. When the rocket is taken to competition, and set up at a launch site, it's in idle mode. This means that the rocket has not yet been 'armed'. Arming a rocket is like turning the keys in a car's ignition - it activates the rocket and prepares it for launch. The rocket moves from the 'idle' state to the 'armed' state when the micro controller has detected that the operator has performed the arming sequence. The arming sequence could be something as simple as turning a key, which flips a switch, which leads to a pin on the micro-controller (named the armed sense pin). When the micro-controller detects a voltage on the armed sense pin, the system transitions into the 'armed state'.

Then, the rocket stays on the launch pad until the count down sequence has terminated. Thereafter, the rocket begins to accelerate upwards. This acceleration is detected by the mpu9250, which tells the micro-controller that the rocket is now in the 'powered ascent' state. The rocket is being thrust into the sky. If, for whatever reason, the mpu9250 fails to provide us proper acceleration data, we rely on a backup. The backup is readings from the altimeter. If our altitude passes a specific threshold value, then we know, even without accelerator data, that the rocket must be in the 'powered ascent' state: how else could it be in the sky?

After the thruster has been on for a while, the rocket runs out of fuel, but will continue to climb because of inertia. We call this state 'coasting ascent'. The micro-controller knows that the rocket is in this state based on acceleration data from the mpu9250. If, for whatever reason, the data provided by the mpu9250 is wrong, then we have a backup here as well. This backup is a little more shaky then the one mentioned previously. We estimate a height that we expect the rocket to run out of propellant, and use the altimeter to see if we have reached that height. Once we have cross that threshold, we assume that the rocket must be in the coasting ascent stage of flight. Do you see any problems here? Based on Figure 2, it is clear that, if the rocket never reaches our estimated height, and begins to fall prematurely, there is no way to deploy the parachute.

Assuming the rocket has reached the 'coasting ascent' stage, the micro-controller begins to continually read altitude data from the ms5611 module. Once the micro-controller is confident that the rocket is dropping in altitude, it applies a voltage to the 'E-match' pins. When there is a voltage applied to these pins, a chain reaction is started which ultimately causes the parachute system to be deployed. Once the parachute system is deployed, the state of the rocket is now in 'Descent'.

The micro-controller continues to read altitude data from the ms5611 to determine when the altitude of the rocket has stabilized. Once the altitude of the rocket has stabilized, the micro-controller assumes that the rocket has touched down, and so the system is transitioned into the 'recovery' state. This state is completely arbitrary. There is no change in the rocket's function, as of yet, when the rocket has reached the 'recovery' state.  

<img src="https://user-images.githubusercontent.com/54005869/182971698-8d47a597-8921-449b-aac8-d20296c986c7.png" width="500" />

##### Figure 2: Finite State Machine of Deployment Sequence