---
Summary: Classified different types of disasters and stages of disasters and provided challenges and architecture recommendations accordingly.
Author/s: Erdelj, Natalizio, Chowdhury, Akyildiz
Title: "[[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf]]"
Year: "2017"
Category: "[[UAV Literature]]"
Publication: IEEE CS
tags:
  - Architecture
  - Problems
  - Literature
---
x## Motivation 
([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=1&annotation=227R|p.1]])
> <mark style="background:#fff88f">leveraging the latest advances in wireless sensor network (WSN) technology and unmanned aerial vehicles (UAVs)</mark> to enhance the ability of network-assisted disaster prediction

> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=1&annotation=233R|p.1]])
> <mark style="background:#ff4d4f">The major problem is the lack of communication and situational awareness during a disaster,</mark> forcing first responder teams to improvise and thus degrading the efficiency of the rescue mission



> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=1&annotation=230R|p.1]])
> In this context, t<mark style="background:#ff4d4f">he first 72 hours after the disaster hits are the most critical, which means that search and rescue (SAR) operations must be conducted quickly and efficiently</mark>



## Features of UAV Networks
1. Energy-effectiveness 
2. Dynamic topologies 
	 - > ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=2&annotation=239R|p.2]])
> Protocols that rely on next-hop forwarding, link layer retransmissions, and error control, among other approaches, must adjust to these situations in real time
	-  to inaccuracies in a priori placement optimizations and localization in an on-field with dynamic and changing conditions
3.  Multi-objective downtimes  
	- a challenge on network redundancy or self-healing or adaptive redundancy (during drone charging)


> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=3&annotation=242R|p.3]])
><mark style="background:#fff88f"> Commercial UAVs should be used for disaster management because of their availability, affordability, and ease of use.</mark> Once our proposed approach for disaster management involving commercial UAVs has been implemented, it’s possible that future applications could employ even more powerful and durable quadcopters and fixed-wing UAVs.


## Disaster Stages 
1. Pre-disaster preparation 
2. Disaster assessment- provide situational awareness during disaster in real time
3. Disaster response and recovery - SAR mission support from UAVs 
![[Pasted image 20261201111847.png]]

# Utilization of WSN Infrastructure and UAV network

**for different stages in a disaster**

# Types of Disasters 
1. Type A - > ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=3&annotation=257R|p.3]])
> geophysical (earthquake, tsunami, volcano, landslide, avalanche) or hydrological (flash-floods and debris flow)

2. Type B - > ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=3&annotation=260R|p.3]])
> climatological (extreme temperature, drought, wildfire), hydrological (floods), or human-induced (industrial hazard, structural collapse, power outage, fire, hazardous material contamination);

3. Type C - > ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=4&annotation=263R|p.4]])
> meteorological (tropical storm, hurricane, sandstorm, heavy rainfall).



### Pre-disaster Preparation
> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=5&annotation=245R|p.5]])
> UAVs can be called into active operational <mark style="background:#fff88f">service to perform the function of so-called data mules.</mark>


Utilize WSN on ground for data acquisition and data analysis


### Disaster Assessment

> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=5&annotation=248R|p.5]])
> it’s possible to <mark style="background:#fff88f">partition the physical space into known regions and assign one or more UAVs per region</mark>

> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=5&annotation=251R|p.5]])
> the<mark style="background:#ff4d4f"> UAVs must first establish an aerial mesh that allows a fully connected network through local coordination</mark> (see Figure 4).
* Through established multiple UAV stations that are strategically deployed over a wide geographical area

> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=5&annotation=254R|p.5]])
> Given the particular nature of<mark style="background:#ff4d4f"> type C disasters</mark>, there are instances of violent turbulence, strong winds, and other weather-related artifacts that don’t allow safe airborne operation of the UAVs during the assessment phase. 


### Disaster Response and Recovery 


> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=6&annotation=266R|p.6]])
> An interesting new paradigm will emerge at the crossroads of<mark style="background:#ff4d4f"> wireless software-defined networking (WSDN) </mark>and the need to establish the aerial connectivity plane, especially in large-scale disasters with thousands of affected users. <mark style="background:#fff88f">This scenario can be envisaged as a set of open-flow switches embedded inside the UAVs, whose routing functions can be dynamically altered through commands issued by a remote controller.1</mark>


> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=7&annotation=269R|p.7]])
> An <mark style="background:#ff4d4f">existing WSN can also contribute to the on-the-fly establishment of multihop wireless access networks</mark>

### For Type A and B disasters 
> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=7&annotation=272R|p.7]])
> Creating and maintaining the information relay network.  The relaying net- work formed by the UAVs is completely aerial and must have a high level of resilience toward link outages owing to motionrelated changes or energy-level changes among the UAVs. <mark style="background:#fff88f">Addressing this issue requires a two-stage process: an initial round of centralized determination of optimal relay points (which we call  anchors) that connect the disaster region to the nearest RAN, followed by a round of decentralized correction during deployment</mark>

### For Type C disasters 
> ([[Help_from_the_Sky_Leveraging_UAVs_for_Disaster_Management.pdf#page=7&annotation=275R|p.7]])
> Therefore, it’s important to focus on the development of specialized hardware suitable for disaster environ- ments, as well as control algorithms that could improve the collective behavior and agility of a UAV network
