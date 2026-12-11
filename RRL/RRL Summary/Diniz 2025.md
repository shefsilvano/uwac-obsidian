---
Summary:
Author/s:
Title: "[[Comparative_Performance_Analysis_of_Olsr_Batman-Adv_and_Babel_in_Uav_Mesh_Networks.pdf]]"
Year: "2025"
Category: "[[Algorithms]]"
Publication:
tags:
  - analysis
Bibtex: |-
  @INPROCEEDINGS{11007820,
    author={Diniz, Beatriz Aparecida and Ferrã, Isadora Garcia and Silva, Leandro Marcos da and Branco, Kalinka Castelo},
    booktitle={2025 International Conference on Unmanned Aircraft Systems (ICUAS)}, 
    title={Comparative Performance Analysis of Olsr, Batman-Adv, and Babel in Uav Mesh Networks}, 
    year={2025},
    volume={},
    number={},
    pages={496-503},
    keywords={Hands;Mesh networks;Network topology;Random access memory;Routing;Routing protocols;Stability analysis;Topology;Standards;Thermal stability},
    doi={10.1109/ICUAS65942.2025.11007820}}
---
# NSDB

## Needs 
* 
## Solutions 
* proactive routing protocol comparative analysis only 

## Differentiation
* 3-node mesh network with comparative analysis of three proactive routing protocols 
* analysis of the computational resource consumption i.e. RAM usage, CPU usage, energy consumption, and computer(RPi) temp when operating in a mesh 
## Benefits 


## Gaps 
* <mark style="background:#ff4d4f">External environmental factors were not considered </mark>during testing of the protocols
* Limited hardware/WiFi capabilities from on-board RPi since it was only tested indoors
# Methodology 


## Hardware

| Component      | Brand/Model                     | Remarks                                |
| -------------- | ------------------------------- | -------------------------------------- |
| Microcomputer  | Raspberry Pi 4B                 |                                        |
| WiFi Interface | RPi integrated dual-band module | 2.4 GHz, 5.0 GHz, IEEE 802.11 b/g/n/ac |



Each protocol tested under identical conditions.
 
Data collection over the mesh were implemented using Python Scripts
  - ping and iperf3 under different loads  (ideal, low-load, moderate-load, critical )
1. Bandwidth - iperf3
	Load conditions- [[Comparative_Performance_Analysis_of_Olsr_Batman-Adv_and_Babel_in_Uav_Mesh_Networks.pdf#page=3&selection=28,22,28,23&color=yellow| p.3]]
	1. Baseline - highest available bandwidth as performance benchmark 
	2. Low-load - limited to 1 Mbps 
	3. Moderate load- - 10 Mbps transmission rate 
	4. High-load  - 100 Mbps threshold to identify performance bottlenecks and stress points
2. Traffic condition - test latency under different load conditions, transmission interval, and packet sizes 
	1. Baseline  - default settings 
	2. Low-load - 128- byte packet, 0.1s interval
	3. High-load - 45000 bytes, 0.01 s interval 
	4. High-load - 65507 bytes, 0.001 s interval



Ranked 1 
> ([[Comparative_Performance_Analysis_of_Olsr_Batman-Adv_and_Babel_in_Uav_Mesh_Networks.pdf#page=8&annotation=151R|p.8]])
> Thus, <mark style="background:#ff4d4f">the OLSR protocol is generally regarded as the most stable and efficient under varying network loads,</mark> especially in scenarios with static or moderately dynamic topologies.
- Overhead problem with scaling number of nodes

Ranked 2 -Babel as alternative to highly dynamic topology 

Ranked 3 - BATMAN-adv due to high resource consumption and route instability


