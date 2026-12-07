---
Bibtex 1: "@ARTICLE{7317490,\r

  \  author={Gupta, Lav and Jain, Raj and Vaszkun, Gabor},\r

  \  journal={IEEE Communications Surveys & Tutorials}, \r

  \  title={Survey of Important Issues in UAV Communication Networks}, \r

  \  year={2016},\r

  \  volume={18},\r

  \  number={2},\r

  \  pages={1123-1152},\r

  \  keywords={Mobile computing;Topology;Network topology;Mesh networks;Routing protocols;Routing;Unmanned Aerial Vehicle;UAV;Multi-UAV Networks;ad hoc networks;communication networks;wireless mesh networks;software defined network;routing;seamless handover;energy efficiency;Unmanned Aerial Vehicle;UAV;Multi-UAV Networks;ad hoc networks;communication networks;wireless mesh networks;software defined network;routing;seamless handover;energy efficiency},\r

  \  doi={10.1109/COMST.2015.2495297}}"
---
# Source 1: [[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf]]


**Challenges for UAV Networks**
1. 
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=2&annotation=895R|p.1124]])
> The fluid topology, the vanishing nodes and finicky links would all challenge the designer to ==go beyond the normal ad hoc mesh networks==.


2. > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=2&annotation=898R|p.1124]])
> the routing protocol ==cannot be a simple implementation of a proactive or a reactive scheme==. 

- Optimizing chose metric while packet route changes 

2. > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=2&annotation=901R|p.1124]])
> ==maintain users’ sessions== by transferring them seamlessly from an out of service UAV to an active UAV


**Motivation and Key Issues**
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=2&annotation=904R|p.1124]])
> Does this apply to the UAV networks as well? 
*  Noes joining and leaving the network, suitability of ad hoc for such behavior 

Mobility model - 3D movement as opposed to 2D in VANET and MANET
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=2&annotation=907R|p.1124]])
> The UAVs could m==ove randomly or in organized swarms not only in two but also in three dimensions== with rapid change in position.


Topology- VANET - Start with RSU (Road Side Units) and Ad-hoc for Vehicle-to-Vehicle 

Topology Change - 'may be flow in controlled swarms. Network is prone to ==partitioning=='

Energy constraints affected by weight and flight time

MANET mobility - street random and Manhattan model 


> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=2&annotation=910R|p.1124]])
> The network being ﬂuid, the mobile stations that are locked on to a particular UAV for communication access would need to be transferred to another UAV seamlessly, without disrupting user sessions.

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=3&annotation=913R|p.1125]])
> The ro==uting protocols need to use energy efﬁciently so as to prolong the stability of the UAV network==

**for Multi-UAV Network**
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=3&annotation=919R|p.1125]])
> The ==UAV networks would require changes at the MAC and network layers, have self-organizing capabilities, be tolerant to delays, have a more flexible and automated control through SDN== and employ energy saving mechanisms at various layers [5], [6


## Multi-UAV Network


 

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=3&annotation=922R|p.1125]])
> In most multi-UAV systems, the communication network, proving communication among UAVs and between the UAVs and the ground nodes, becomes an important constituent. ==These UAVs can be configured to provide services co-operatively and extend the network coverage by acting as relays.== 

 **InterUAV communication UAV-to-Ground Communication**

Hovering around an area --- slow dynamic 
Dynamic if the drones need replacement from the base station to replenish battery. 


> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=3&annotation=925R|p.1125]])
>  **the protocols deployed need to take care of the issues like c==hanging topology, mobility and power constraints.==**


> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=4&annotation=928R|p.1126]])
>  Mergenthaler et al. in [8], adding more UAVs to the network can relatively easily extend communication umbrella provided by a multi-UAV system. ==Missions are generally completed more speedily, efficiently and at lower cost with small UAV systems as compared to a single UAV system [9].== 



> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=4&annotation=934R|p.1126]])
> In UAV networks, ==the UAV nodes are usually servers,== either routing packets for clients or relaying sensor data to control centers.


> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=4&annotation=937R|p.1126]])
>  Many applications require UAV nodes to act as base stations in the sky to provide communication coverage to an area. Thus, unlike MANET and VANET ad hoc networks, the UAV networks could behave more like infrastructurebased networks for these applications. These would have UAVs communicating with each other and also with the control center. Such a network would resemble the fixed wireless network with UAVs as base stations except that they are aerial. There is, however, a class of applications where the nodes would be highly mobile and would communicate, cooperate and establish the network dynamically in an ad hoc manner.


**Mesh definition**: > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=5&annotation=940R|p.1127]])
>  In case of mesh networks the UAVs are interconnected and a small number of UAVs may connect to the control center [16].

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=5&annotation=943R|p.1127]])
> The routing protocol should ensure delivery of packets from source to destination through intermediate nodes. 

Ground Control Station - *> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=5&annotation=946R|p.1127]])
> The ==control center can process data to extract information for the support of decisions during emergency== [17].


> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=5&annotation=949R|p.1127]])
> The extent of disruption depends on how mobile the UAVs are, the power transmitted, inter-UAV distances and extraneous noise. 

 Hovering - lower probability of disruptions


## Categorization
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=5&annotation=952R|p.1127]])
><mark style="background:#fff88f"> Disaster struck areas, remote villages or deep sea oil rigs would all require quick deployment of a UAV </mark>based network that could p<mark style="background:#ff4d4f">rovide voice, video and data services. </mark>

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=5&annotation=955R|p.1127]])
> <mark style="background:#ff4d4f">In these applications the UAVs hover over an area and are virtually stationary</mark>. These can be considered to be cellular towers or wireless access points in the sky. 

fast moving drones - military 

### **Self-organization in Mesh Networks**
* Self-forming and reorganization 

1. Neighbor discovery process 
2. Establishment of connectivity between nodes during self-organization through local connectivity and path establishment
3. Service recovery management - network disruption avoidance and recovery from local failures 
	1. Energy management - load balancing of data forwarding and reducing energy consumption

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=7&annotation=958R|p.1129]])
> Wireless mesh networks are prone to link failure due to interference, mobility or<mark style="background:#ff4d4f"> bandwidth demand</mark>.


> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=7&annotation=961R|p.1129]])
> The above problems could be tackled by building in the capability of **deﬁning the protocol stack in software.**

* Solves the interoperability of different networks that operate with different protocols above and on the access layer.
* > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=7&annotation=964R|p.1129]])
><mark style="background:#fff88f"> SDN provides a way to programmatically control networks, </mark>making it easier to deploy and manage new applications and services, as well as tune network policy and performance [22], [23]

* ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=7&annotation=967R|p.1129]])
> the use of SDN can help in path selection and chan- nel selection.

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=7&annotation=970R|p.1129]])
> Such a network may be formed by<mark style="background:#fff88f"> mounting the data plane or the OpenFlow switches on the UAVs and the control facility on a centralized ground controller or distributed control on UAVs</mark>.
*  Study with SDN switching application at the GCS and UAV nodes -  [[Mesako, 2025]]  
* OpenFlow - separates data plane(forwarding through switches) and control plane
	* OpenFlow switches contain flow tables and protocol for communication
	* > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=7&annotation=973R|p.1129]])
> 	The actions in the flow tables define processing that would be applied to the identified set of packets. Actions could be filtering, forwarding a particular port, header rewriting 
* Control plane - centralized, distributed, or hybrid 

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=8&annotation=976R|p.1130]])
> <mark style="background:#fff88f">They observe that SDN-based routing (in VANET) outperforms the other traditional Ad hoc routing protocols</mark> in terms of packet delivery ratio at various speeds.

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=8&annotation=979R|p.1130]])
> n [29] the authors summarize the current situation by saying that SDN offers enhanced configuration, improved performance and encourages innovation but it is still in infancy

# Routing

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=8&annotation=982R|p.1130]])
> Although conventional ad hoc routing protocols are designed for mobile nodes,<mark style="background:#fff88f"> they are not necessarily suitable for airborne nodes</mark> because of varying requirements of dynamicity and link interruptions

* Need to find an ad-hoc comm protocol for the 
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=8&annotation=985R|p.1130]])
> There still exists a need for a routing protocol tailored to the particular needs of air- borne networks that adapts to high mobility, dynamic topology and different routing capabilities [30].

Issues with: 
1. Scalability 
2. Loop freedom 
3. Energy conservation 
4. and use of resources 
## Routing Protocols 
1. Proactive - table-based 
2. Reactive - on-demand
	1. Scalability and bandwidth issues 
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=9&annotation=988R|p.1131]])
> usefulness for UAV Networks: 
> 
> 1) Static protocols
> 2) Proactive protocols 
> 3) On-demand or Reactive protocols, and 
> 4) Hybrid protocols.


### Static Routing Protocols 
1. Load Carry and Deliver Routing 
	*  > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=9&annotation=991R|p.1131]])
> 	 It is possible to use this for <mark style="background:#fff88f">delay tolerant and latency insensitive bulk data transfer</mark>

* One UAV carrying data to a destination
	
2. Multi Level Hierarchical Routing (MLHR)
	* Use of clusters and cluster heads for large-scale vehicular networks that increases size and operation area 

3. Data Centric Routing
	* one to many transmission  (infrastructure-like)
	* cluster-head based information dissemination 

### Proactive Routing Protocols
* tables update when topology changes 
* not suitable for UAV network since there are up-to-date number of messages to be exchanged between nodes 
1.  Optimized Link State Routing (OLSR)
	*  most employed routing algorithm for ad hoc networks
	* flooding strategy / broadcasting of link-state costs of its neighboring nodes (similar to Dijkstra shortest path algorithm )
	**Optimization** 
	1. Global State Routing - restrict update messages between intermediate nodes
	2. Fisheye State Routing - reduce overhead from GSR with frequent small updates 
	3. Source-tree Adaptive Routing - conditional updates that increases processing and memory overhead 
	4. Distance routing effect algorithm for mobility (DREAM) - each node with GPS coordinates coordinated and stored in a routing table 
		*  More scalable ; drone velocity is used to calculate the maximum possible distance that the destination could move. 
		* > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=10&annotation=994R|p.1132]])
> 		<mark style="background:#fff88f"> However, the authors in [126] have found that the complexity of DREAM does not appear to provide benefits over a simple flood.</mark>

2. Destination Sequenced Distance Vector (DSDV)
	* table-driven that mainly uses Bellman-Ford algorithm with small adjustment 
	* > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=10&annotation=997R|DSDV uses sequence numbers to determine freshness of the routes and avoid loops.]])
	*  Still requires large network bandwidth for periodic updates; utlizies full dump or incremental dump (only when topology changes )

3. BABEL - suitable for unstable networks prone to routing loops and black holes during re-convergence 
	* Can implement Dijkstra or use a metric
	* Still periodic updates of the routing table
4. Better Approach to Mobile Ad Hoc Network (BATMAN)
	* > (s[[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=10&annotation=1000R|tatistical analysis of protocol packet loss and propagation speed and does not depend on state or topology information from other nodes.]])
	* decentralization of the knowledge about the best route, no single node has all the data 
	* [[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=10&annotation=1003R|A network of collective intelligence is created. This approach has shown in practice that it is reliable and loop-free [39].]]
	* [[https://www.open-mesh.org/projects/|batman-adv]] source link was claimed to be better than BATMAN. 


### Reactive Routing Protocol 
 * solves the overhead/bandwidth problem from proactive 
 * but it introduces latency due to the routing complexity/ its sped in finding routes 
#### Source Routing 
* Contains the source and destination addresses so immediate nodes can process immediately 
#### Hop-by-hop routing
* Only contains the destination and next-hop addresses 
* Might implement beacon messages to learn about its surrounding neighbors 
* Suitable for dynamically changing environment 



1. Dynamic Source Routing (DSR)
	* self-organizing and self-healing ad hoc routing for MANETs 
	* Has 'route discovery' and 'route maintenance' mechanisms for routing
	*  guarantees loop-free routing that may be used for load balancing
	* **unsustainable for large and fluid networks**
2. Ad hoc On-Demand Distance Vector (AODV)
	* similar to DSR but only passes destination address 
	* for dynamic environments that overcomes overhead due to frequency topology change with the use of limited duplicate flooding and clustering

### Hybrid Routing Protocols
 the use reactive and proactive routing protocols that resolves latency as well as overhead/bandwidth utilization
 * inter-zone : reactive
 * intra-zone : proactive 

1. Zone Routing Protocol - zone is a predefined set of nodes
	* > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=11&annotation=1036R|p.1133]])
> However, the cost of ZRP is increasing com- plexity, and in the cases where ZRP performs only slightly better than the pure protocol components, one can specu- late whether the cost of added complexity outweighs the performance improvement
2. Temporarily Ordered Routing Algorithm (TORA)
	* utilizes link-reversal algorithm that builds a loop-free, multipath route to forward packets to a destination ---- may initiate routes that are invalid temporarily
	* the longer routes are often used to reduce network overhead


 3. Geographic 2D or 3D
	 - greedy forwarding in geographic routing forwards data to a node closest to the destination based on the local information
	 - may get stuck to the local minima (the locally-known next destination) which are answered by
	 1. Greedy-Hull-Greedy 
	 2. Greedy-Random-Greedy 
	 3. Multihop Delaunay triangulation - > ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=12&annotation=1045R|pg.1134]])
> 	 simulation results that show that MDT provides better routing stretch compared to a number of 2-dimensional and 3-dimensional protocols. They also show its suitability for dynamic topologies with changes in the number of nodes and links.


## Routing in Delay and Disruption-Prone Networks 

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=12&annotation=1048R|p.1134]])
> , it is now concerned with interconnecting highly heterogeneous networks together.

Delay/disruption-tolerant Networks 
> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=12&annotation=1051R|p.1134]])
> when disaster strikes, and normal communication breaks down, lack of information flow could cause delay in rescue and recovery operations. In ==such situations a UAV network with delay tolerant features is considered to be one of the most effective communication methods [49]==

> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=12&annotation=1059R|p.1134]])
> ==The traditional routing protocols such AODV and OLSR also do not work properly during disruptions==


> ([[Survey_of_Important_Issues_in_UAV_Communication_Networks.pdf#page=12&annotation=1062R|p.1134]])
> . While traditional solutions do not guarantee connectivity, the protocol used in UAV networks <mark style="background:#ff4d4f">==should in some way allow buffering and forwarding of packets.==</mark>


