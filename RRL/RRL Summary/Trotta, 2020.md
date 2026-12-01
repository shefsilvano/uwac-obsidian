---
Title: "[[A_GPS-Free_Flocking_Model_for_Aerial_Mesh_Deployments_in_Disaster-Recovery_Scenarios.pdf]]"
Author/s:
Year: "2020"
Bibtex: "@ARTICLE{9092984,\r

  \  author={Trotta, Angelo and Montecchiari, Leonardo and Felice, Marco Di and Bononi, Luciano},\r

  \  journal={IEEE Access}, \r

  \  title={A GPS-Free Flocking Model for Aerial Mesh Deployments in Disaster-Recovery Scenarios}, \r

  \  year={2020},\r

  \  volume={8},\r

  \  number={},\r

  \  pages={91558-91573},\r

  \  keywords={Unmanned aerial vehicles;Quality of service;Robot sensing systems;Wireless communication;Wireless sensor networks;Legged locomotion;Spread spectrum communication;Unmanned aerial vehicles (UAVs);disaster recovery;multi-hop communication;swarm mobility;localization;simulation},\r

  \  doi={10.1109/ACCESS.2020.2994466}}"
Summary:
Category: "[[Algorithms]]"
---
Theoretical basis of autonomous drone operation given an area with unknown number of help requesters and rescuers within the same area 

Simulation-based performance evaluation of the architecture using Markov-Gaussian mobility model for the the help requesters and Random-direction mobility model for the Rescue Personnels. 

Used OMNET++ for the simulations

# Motivation/Needs 
> ([[A_GPS-Free_Flocking_Model_for_Aerial_Mesh_Deployments_in_Disaster-Recovery_Scenarios.pdf#page=2&annotation=534R|p.91559]])
> On the one hand, the performance of Air to Ground (AtG) and multi-hop Air-to-Air (AtA) links has been assessed through small-case testbeds, by considering the impact of **FANET- speciﬁc parameters like the 3D mobility, the antenna models, and the UAV speed** [3].


UAV Swarms problem were **focused on optimization** on three aspects,
1. connectivity
2. coverage
3. collision avoidance 

Furthermore, swarm intelligence algorithms 

Dynamic Routing studies lead to bio-inspired phenomenon such as flocking 

QoS for wireless links (AtA and AtG)

Localization for GPS-free or for poor GPS-covered devices
# Contributions / Differentiation 
> ([[A_GPS-Free_Flocking_Model_for_Aerial_Mesh_Deployments_in_Disaster-Recovery_Scenarios.pdf#page=2&selection=92,0,140,45&color=yellow|p.91559]])
>* We extend the QoS-aware UAV swarm mobility model in [28] for disaster environments: the distributed algorithm aims to maximize the number of connected MGNs, while guaranteeing the quality of the AtA and AtG links. In addition, it ensures mesh connectivity and collision avoidance among the UAVs. 
> 
> * We investigate the implementation of the proposed swarm mobility algorithm on scenarios where geolocation capabilities are not available: to this aim, two distributed neighbour localization schemes are presented, one based on local sensor data processing (e.g. IMU and Wi-Fi RSSI values) and the other on cooperative mechanisms. The operations of the proposed algorithms are further enhanced by means of error filters and computational swarm intelligence techniques. 
> 
>* We validate the proposed solutions through a twofold evaluation. We consider large-scale OMNeT++ simulations of the ELAPSE framework, and measure its performance in terms of localization accuracy, and coverage under varying node density conditions. In addition, we validate the effectiveness of the QoS-aware mechanism on a small ground robotic test-bed. 




# 
