---
Summary: Fundamental concepts in UAV control, limitations and challenges in current studies, and trends of research in various key aspects of a UAV-based system.
Author/s: Abdullah, Zulfiqar, Arman
Title: "[[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf]]"
Year: "2026"
Category: "[[UAV Literature]]"
Publication: ACM Computer Survey Vol. 58, No. 13
---
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=3&annotation=1025R|A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches, p.3]])
> Advanced AI and machine learning techniques are increasingly integrated into control systems to enhance autonomous decision-making [ 18], ==obstacle avoidance [ 19], and path planning [ 20], thereby expanding the operational capabilities of UAVs.==


# Fundamental Concepts in UAV Control Systems 

## Different kinds of UAV
![[Pasted image 20261201035659.png]]


> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=8&annotation=1034R|A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches, p.8]])
> 3.3 Control System Architectures UAV control systems can be organized into ==different architectures based on how control decisions are made and implemented.== The main control system architectures include:

## Architectures 

### Centralized
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=8&annotation=1037R|p.8]])
> By establishing a central core control unit, which is capable of achieving the required formation, c==entralized control primarily regulates and oversees the flight movements of **every agent inside the system.**==


* Similar to the **SDN Controller Application** if all UAV nodes are connected to the controller (already clarified)


> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=8&annotation=1040R|p.8]])
> The ability to ==guarantee the general uniformity of the system organization== is the main benefit of centralized control

* Star topology 
### Decentralized 
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=8&annotation=1046R|p.8]])
> distribute control decisions a==mong multiple controllers==, 
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=8&annotation=1049R|p.8]])
>  Decentralized systems are particularly useful for multiUAV operations, where each ==UAV operates semi-independently while coordinating with others.==





### Distributed 

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=9&annotation=1043R|p.9]])
> enabling controllers to ==communicate and collaborate dynamically.==

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=9&annotation=1055R|p.9]])
> In this architecture, c==ontrol decisions are made based on local information and interactions with neighboring controllers== [ 37]. 
* this seems like **localization** already where systems adapt
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=9&annotation=1058R|p.9]])
> daptive systems such as UAV swarms==, where realtime coordination and adaptability are crucial.== 

**Example of distributed control architecture**
* Multi-UAV fault tolerant control of quadrotor UAV 
	Top Layer - virtual system that handles formation control, cooperative communication, and track planning 
		
	Bottom Layer - manages fault tolerance and tracking of a single UAV system



## Control Systems
### Linear 
* Governed by linear equations 
* Suitable for **stable and predictable flight conditions**
1. PID Controller 
2. Linear Quadratic Regulator
3. H (inf)
4. Gain Scheduling 
### Non-linear
 * governed by non-linear equations that capture the dynamic behaviors of UAV in a variety of flying situations 
 * typically categorized as model-based non-linear control techniques 
 1. Adaptive Control
 2.  Back Stepping 
 3. Feedback Linearization 
 4.  Model Predictive Control 
### Intelligent Control 
* advanced algorithms and application of AI/ML for better flexibility and decision-making in dynamic and uncertain environments 
1. Neural Networks 
2. Fuzzy Logic 
3. Genetic  Algorithm (GA)
	* > ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=14&annotation=1061R|p.14]])
> finding t==he optimal control strategies in UAVs based on the principles underlying natural selection and genetics.==

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=14&annotation=1070R|p.14]])
> he genetic algorithm (GA) is a popular solution for ==<mark style="background:#ff4d4f">path planning issues with UAVs and mobile robots</mark>== [ 81]

4. Particle Swarm Optimization (PSO) 
	* > ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=15&annotation=1073R|p.15]])
> inspired from<mark style="background:rgba(240, 200, 0, 0.2)"><mark style="background:rgba(240, 200, 0, 0.2)"> social behavior like birds flocking or fishes schooling to optimize control parameter</mark>s for UAVs </mark>[  84  ].

 * clouds of particle sweep in a problem space where it changes trajectory concerning best-known positions of itself (particle) and of the swarm's 
 * > ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=15&annotation=1076R|p.15]])
> heir ==quick convergence to high-quality solutions== makes them excellent for real-time control in dynamic ==and uncertain environments for UAVs.==


## Key Technologies 
### Sensors and Navigation 
1. IMU sensors 
2. LiDAR
3. Cameras - land mapping, object localization, and surveillance for navigation purposes 
4. **Common Navigation Algorithms** 
	1. Kalman Filter - sensor fusion (GPS and IMU) to estimate the UAV's state.
	2.  Path Planning Algorithms - generate optimal paths or trajectories while avoiding obstacles and adhering to mission constraints
### Actuators 
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=17&annotation=1079R|p.17]])
> The systems that regulate things like landing gear system operation, engine power adjustment via throttle movement, whitewood control with rudder (for yaw input), and wingspan angle setting are comprised of servos, electric motors, and hydraulic systems


### Communication Systems 
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=17&annotation=1082R|p.17]])
> Reliable communication is essential for transmitting commands, receiving telemetry data, and facilitating coordination and collaboration in multi-UAV missions [ 112 ].


1. RF - short range ( usually for UAV to ground stations)
2.  5G - > ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=17&annotation=1088R|p.17]])
> real-time video streaming, command and control, and secure data transmission, making it ideal for urban UAV operations, aerial surveillance, and emergency response [ 115 ],

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=17&annotation=1085R|p.17]])
> Cross-layer optimization connects the location and the route of the UAV (application layer) with the UAV communication (physical/MAC/network layers).

3. Satellite comms - beyond line-of-sight for limited ground-based infra 


## Current Trends

### Autonomous Navigation 
1. Obstacle avoidance 
2. Path Planning Behavior - > ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=19&annotation=1091R|p.19]])
> enables UAVs to choose the best routes to take between “waypoints” while eschewing obstructions and adhering to mission requirements.
- take account ==moving obstacles and terrain elevation==
3. Simultaneous Localization and Mapping - produce a map of the surroundings using mutual localization inside constructed maps 


### Swarm Robotics 
* > ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=19&annotation=1094R|p.19]])
> involves ==coordinating multiple UAVs (or robots) to perform collaborative tasks,==


> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=19&annotation=1097R|p.19]])
> Swarm robotics relies on decentralized control algorithms that enable UAVs to coordinate their actions locally based on local information and simple rules, leading to emergent collective behaviors and self-organization [143]. **aka Localization**


### UAV-based Communication Optimization

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=19&annotation=1100R|p.19]])
> Such network==s create dynamic communication frameworks that adapt to changes in swarm configurations== to optimize latency and maximize network throughput.

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=20&annotation=1103R|p.20]])
> UAVs <mark style="background:#ff4d4f">are used as a flying base station to provide coverage to the rescue personnel so that they can communicate and relay data over existing links</mark>. 


## Applications
### Surveillance and Security 
> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=21&annotation=1106R|p.21]])
>  military operations for <mark style="background:#fff88f">intelligence, surveillance, and reconnaissance (ISR)</mark>

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=21&annotation=1109R|p.21]])
> ==UAVs serve as public safety tools that help emergency responders during disasters and search and rescue missions, as well as firefighting==. With thermal cameras and gas sensors, UAVs can promptly evaluate disaster zones, discover missing persons, and recognize potential dangers, thereby enhancing response time and protecting rescue teams [161].


## Challenges and Limitations 

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=22&annotation=1112R|p.22]])
> Signal interference can, and often does, produce communication outages, loss of control, and poor performance. 


> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=23&annotation=1115R|p.23]])
> developing UAV systems which are able to work effectively and reliably in all weathers is still a major issue for the industry.

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=23&annotation=1118R|p.23]])
> Special communication protocols capable of avoiding EMI, along with the covering of shields onto sensitive system parts, are necessary to deal with such

> ([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=24&annotation=1121R|p.24]])
> . Comparably, combining intelligent algorithms with conventional control methods can improve real-time decision-making and flexibility.
