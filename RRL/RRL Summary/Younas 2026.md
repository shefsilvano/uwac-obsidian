---
Summary: Established an XML-based  structure/architecture for various operations of multi-UAV to operate/sync, allowing interoperability.
Author/s: Younas, Ruiz, Lee,  Iqbal, Ahn
Title: "[[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf]]"
Year: "2026"
Category: Drone Prototype
Publication:
Bibtex: |-
  @Article{s26165155,
  AUTHOR = {Younas, Bushra and Ruiz, Jessika Delgado and Lee, Joong-Lyul and Iqbal, Jamshed and Ahn, Sungsoo},
  TITLE = {NDIEM: A Networked Drone Information Exchange Model for Heterogeneous UAV Interoperability and Communication},
  JOURNAL = {Sensors},
  VOLUME = {26},
  YEAR = {2026},
  NUMBER = {16},
  ARTICLE-NUMBER = {5155},
  URL = {https://www.mdpi.com/1424-8220/26/16/5155},
  PubMedID = {42655463},
  ISSN = {1424-8220},
  ABSTRACT = {The rapid adoption of small drones for applications such as surveillance, disaster response, and infrastructure inspection has increased demand for coordinated multi-drone operations, in which information exchange is essential. However, effective collaboration across different drones remains challenging due to differences in information exchange and communication protocols. This paper proposes a Networked Drone Information Exchange Model (NDIEM), an XML-based model that enables interoperability of the structural information. NDIEM defines five essential element categories: Identification, Telemetry, Command and Control, Sensor, and Mission. NDIEM can be used with protocol-specific adapters for exchanging information in multi-drone operations. The proposed model has been implemented and evaluated on three different drones (an ArduPilot-based Hexacopter, a Crazyflie 2.1, and a Tello EDU) using real sensor telemetry captured under controlled conditions, in which each platform’s onboard sensors were manipulated to generate representative telemetry variation. Experimental results demonstrate information interoperability with 0.013–0.019 ms processing overhead, 0.049–0.073 ms transformation latency per message, and XSD schema validation compliance, achieving 69.7% transformation completeness for telemetry data. These findings show that NDIEM can provide a practical and scalable foundation for software development for drone collaboration and interoperability.},
  DOI = {10.3390/s26165155}
  }
tags:
---
> ([[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf#page=1&annotation=690R|p.1]])
> <mark style="background:#fff88f">NDIEM can be used with protocol-specific adapters for exchanging information in multi-drone operations. </mark>

Establishes a bridge or common interface for  heterogenous multi-UAV system . aka **Interoperability**


> ([[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf#page=2&annotation=693R|p.2]])
> Interoperability refers to the ability of different UAV systems to understand one another consistently across all systems and environments


Unified semantic structure for platform-level communication between UAVs with different communication protocols. 

Semantic structure  = data presetnation 

# Differentiation 

> ([[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf#page=2&annotation=696R|p.2]])
> . The proposed model<mark style="background:#fff88f"> separates data representation from platform-specific communication protocols and enables standardized information exchange through a unified semantic structure</mark>


> ([[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf#page=2&annotation=699R|p.2]])
>  NDIEM provides syntactic and partial semantic interoperability between heterogeneous UAV systems 

# Methodology 

> ([[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf#page=10&annotation=702R|p.10]])
> heterogeneous UAV systems are <mark style="background:#fff88f">modeled as abstract data-generating and data-consuming entities</mark>

> ([[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf#page=10&annotation=705R|p.10]])
> n addition to general heterogeneous UAV communication settings, a<mark style="background:#ff4d4f"> wildlife emergency response scenario is introduced to provide a practical conceptual context for the proposed model.</mark>


> ([[NDIEM-A Networed Drone Information Exchange Model for Heterogenous UAV Interoperability and Communication.pdf#page=13&annotation=708R|p.13]])
> This prototype thus operates NDIEM as a data interoperability pipeline rather than a physical system deployment. 


# To use 