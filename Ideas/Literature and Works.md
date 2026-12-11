
# Literature

[[UAV Literature]]
Hovering over predetermined locations (waypoints) with a resulting limited coverage.  

* From here, add timeout for sending out beacon message from the UAV
(Fit in algo for discovery and routing mechanism for INTER (Air to Ground) and INTRA (Air to Air))

//more on control: relaying another set of waypoints for the next location after missions over a range of distance is already complete 
([[Trotta, 2020]])


Recommendations of the use of SDN to establish centralized control plane over a UAV mesh - ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=6&annotation=266R|Erdelj 2017, p.6]]), [[Mesako, 2025]], [[UAV Literature]]- Source 1, ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=8&annotation=976R|p.1130]]), [[Abdullah 2026]]



### Architecture 

Bank  on the abstraction and interoperability of different layers, making the communication layer's operations and architecture fundamentally a different problem or design. - [[Son 2026]]


Decentralized communication with semi-independent operations  and coordination with other nodes [[Abdullah 2026]] 
- This comms framework, in the perspective of a UAV, necessitates information of the entire network to be 'learned' by each unit. 
		- bandwidth constrained [[UAV Literature]]
*  Fundamental characteristic of swarming based on local information to enable coordination -([[A Comprehensive Review on UAV Control Systems From Linear to Intelligent Approaches.pdf#page=19&annotation=1094R|Abdullah, p.19]]) 


Distributed system is a more scaled implementation of decentralized architecture, where controllers coordinate with each other. Necessary for highly adaptive system with real-time coordination .

A combination of adaptive hardware (covering storm-related mitigation), more agile-oriented control and routing algorithm AND a two-stage process/layer for a resilient network. - ([[Erdelj 2017]])
	- Layer 2: centralized determination of optimal relay points
	- Layer 1: decentralized correction during deployment  


The two-stage process is further recommended in distributed application - ([[Abdullah 2026]]) 
	- Layer 2: virtual system handling formation control, cooperative communication, and track planning
	- Layer 1: fault tolerance and tracking of a single UAV 


