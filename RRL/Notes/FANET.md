---
Bibtex1: "@INPROCEEDINGS{9199627,\r

  \  author={Al-Emadi, Sara and Al-Mohannadi, Aisha},\r

  \  booktitle={2020 3rd International Conference on Advanced Communication Technologies and Networking (CommNet)}, \r

  \  title={Towards Enhancement of Network Communication Architectures and Routing Protocols for FANETs: A Survey}, \r

  \  year={2020},\r

  \  volume={},\r

  \  number={},\r

  \  pages={1-10},\r

  \  keywords={Routing protocols;Drones;Ad hoc networks;Topology;Network topology;Base stations;Routing;Ad hoc networks;Flying ad hoc network;FANETs;Drones;Routing protocols;Network architecture;Reactive routing;Proactive routing;Dynamic topology;Scalability;Unmanned Aerial Vehicles;Drone ad hoc network;Rapid mobility;Clustering},\r

  \  doi={10.1109/CommNet49926.2020.9199627}}"
Title1: "[[Towards_Enhancement_of_Network_Communication_Architectures_and_Routing_Protocols_for_FANETs_A_Survey.pdf]]"
Bibtex 2: "@INPROCEEDINGS{10047757,\r


  \  author={Bhatia, Tarandeep Kaur and Tyagi, Sona and Gusain, Aayushman and Sharma, Kulbhushan},\r

  \  booktitle={2022 11th International Conference on System Modeling & Advancement in Research Trends (SMART)}, \r

  \  title={A Study on the Flying Ad-hoc Networks: Related Challenges, Routing Protocols and Mobility Models}, \r

  \  year={2022},\r

  \  volume={},\r

  \  number={},\r

  \  pages={438-444},\r

  \  keywords={Energy consumption;Mobility models;Autonomous aerial vehicles;Market research;Ad hoc networks;Routing protocols;FANETs;Routing Protocols;Unmanned Aerial Vehicle;Mobility Model;MANETs;VANETs},\r

  \  doi={10.1109/SMART55829.2022.10047757}}"
Title 2: "[[A_Study_on_the_Flying_Ad-hoc_Networks_Related_Challenges_Routing_Protocols_and_Mobility_Models.pdf]]"
---

> ([[Towards_Enhancement_of_Network_Communication_Architectures_and_Routing_Protocols_for_FANETs_A_Survey.pdf#page=1&annotation=120R|p.1]])
> With the born of UAVs’ communication, MANETs have a sub-field focused on FANETs network communication[6]. H<mark style="background:#fff88f">ence, FANETs share some of the MANETs features such as operating in an adhoc manner, the lack a central control and having a self-organising topology</mark>[5]. 


## UAV Ad Hoc Network 
* > ([[Towards_Enhancement_of_Network_Communication_Architectures_and_Routing_Protocols_for_FANETs_A_Survey.pdf#page=2&annotation=111R|p.2]])
>  The UAV Ad-hoc network is m<mark style="background:#fff88f">ade up of a number of drones with an ongoing internal connection and have a connection with a backbone drone.</mark> Hence, in order to communicate the data outside the UAV network, the backbone drone would act as a gateway between the other UAVs and the base station. 

* Suitable only for small-sized FANETS since mobility patters such as speed and direction need to be the same for all connected UAVs

 Backbone drone = Gateway  = Star

## Multi-group UAV Ad-hoc, Multi-layer UAV Ad-hoc
* Similar to the ad hoc network, contains single point of failures known as the backbone/ gateway drone
x`

# Proposal
*  A topology where backbone drones are assigned to different units of drone, mitigating the 'single' point of failure that causes network downtime
* The use of Cluster Heads (CH) and Alternative Cluster Heads (ACH ) 
![[Pasted image 20261201134954.png]]

### Proposed Routing Mechanism 
Interconnection to adjacent UAVs - ZRP 
Intraconnection - TSODR
> ([[Towards_Enhancement_of_Network_Communication_Architectures_and_Routing_Protocols_for_FANETs_A_Survey.pdf#page=9&annotation=123R|p.9]])
> The selection is based on the fact that this routing protocol have proven its efficiency and effectiveness in very dynamic environment. Additionally, since there does not need to be an ongoing connection between all the CHs in the proposed FANET network, this routing protocol will avoid the limitation of the proactive routing protocols. Furthermore, if the entire network is subject to scalability, where new clusters will join or leave, there will not be a great distribution on the current links between the active clusters. Hence, ensuring the optimal performance of the network in terms of delay, throughput, network overhead and packet delivery ratio.

(**Malabnaw ang basis) **)


--- 
Other sources
### [[FANET]]
> ([[Wireless Ad Hoc Network of MANET_ VANET_ FANET and SANET A Review.pdf#page=3&selection=67,0,119,14&color=yellow|p.3]])
> ==FANET is a special class of MANET that resembles VANET [39].== In other words, there is also the commonality of mobility in FANET, as it is in MANET and VANET [40]. FANET is a type of network that consists of mobile agents called ==micro aerial vehicles (MAVs) [41]==. These flying agents make up a group of small MAVs connected on an ad hoc basis to communicate for the required purposes. ==The existence of these flying agents typically results in the frequent changes of FANET’s network topology [42].== Figure 3 depicts a FANET architecture.


# Source 2: [[A_Study_on_the_Flying_Ad-hoc_Networks_Related_Challenges_Routing_Protocols_and_Mobility_Models.pdf]]

> ([[A_Study_on_the_Flying_Ad-hoc_Networks_Related_Challenges_Routing_Protocols_and_Mobility_Models.pdf#page=1&annotation=668R|p.1]])
> Scalable: Big UAVs only allow for a limited increase in coverage. Multiple UAV systems, on the contrary, can quickly expand the operation’s scalability

Small UAVs -> cheaper cost -> more versatile in the air -> better coverage compared to less numbered, large ones 

> ([[A_Study_on_the_Flying_Ad-hoc_Networks_Related_Challenges_Routing_Protocols_and_Mobility_Models.pdf#page=1&annotation=671R|p.1]])
> Increased efficiency: It has been proved that with a significant increase of UAVs, activities may be completed quicker [7].

 **FANET nodes are far more mobile than VANET or MANET nodes.**

> ([[A_Study_on_the_Flying_Ad-hoc_Networks_Related_Challenges_Routing_Protocols_and_Mobility_Models.pdf#page=2&annotation=680R|p.2]])
> Similar to wireless communications [11]. It gathers information from the surroundings and communicates it to the command central station. ==As a result, FANET should simultaneously handle both merges cast traffic and peer-to-peer interactions.==


### Threats and Challenges 
> ([[A_Study_on_the_Flying_Ad-hoc_Networks_Related_Challenges_Routing_Protocols_and_Mobility_Models.pdf#page=2&annotation=683R|p.2]])
> Wi-Fi-connected UAVs are thought to become less safe than those linked to mobile networks 

> ([[A_Study_on_the_Flying_Ad-hoc_Networks_Related_Challenges_Routing_Protocols_and_Mobility_Models.pdf#page=3&annotation=686R|p.3]])
>  ==The distinctive characteristics such as movement in 3 dimensions, mobility aspects and topology distinction of the UAVs make this process the most challenging as well as demanding work in FANETs.==

### Mobility Models 