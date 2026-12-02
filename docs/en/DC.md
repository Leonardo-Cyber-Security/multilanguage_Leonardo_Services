# Data Centers Description

## General architecture

The Cloud Services described in the relevant categories are hosted in three Data Centers located in Italy and organized into three geographically distributed Regions: A, B, and C. Each Region includes one Data Center, as illustrated in the following architecture diagram.

[![Data Center Architecture and Interconnection](assets/images/extract/media/DC_design.png)](assets/images/extract/media/DC_design_light.png)

Each Region currently consists of an Availability Zone (AZ) with a Data Center configured for business continuity. We are working to expand each Region to three AZs, each with three Data Centers, separated as the crow flies by tens of kilometers.

Specifically, the following table shows the currently DC association for each region:

| Region   | List of Data Centers |
| -------- | ----------- |
| Region A | [DC MI 1 Bergamo](#MI1) |
| Region B | [DC GE 1 Fiumara](#GE1) |
| Region C | [DC RM 1 Rome](#RM1) |
<figcaption>Nomenclature of DCs for each Region</figcaption>

The three Regions are interconnected through dedicated interregional backbones using IP/MPLS transport. As shown in the diagram, redundant bidirectional links connect Region A with Region B and Region A with Region C, supporting communication between the regional infrastructures.

The following table summarizes the approximate geographical distances between the three Regions hosting the platform infrastructure:

| SOURCE REGION | DESTINATION REGION | DISTANCE |
|----------|----------|----------|
| Region A | Region B | > 100 km |
| Region A | Region C | > 400 km |
| Region B | Region C | > 500 km |

Each Data Center provides the technical infrastructure required to host cloud workloads, including power supply, cooling, connectivity, physical security, and monitoring systems. Site-specific characteristics and certifications are described in the technical specifications below.

Within each Data Center, infrastructure redundancy and High Availability mechanisms support local service continuity according to the deployed configuration. Geographic resilience and Disaster Recovery/Business Continuity (DR/BC) scenarios rely on the distribution of resources and the recovery arrangements configured across Regions.

Data replication and workload recovery are implemented according to the architecture and supported capabilities of the selected services, taking into account interregional connectivity and service-specific continuity requirements.

The Leonardo Movincloud platform standardizes service delivery across all Regions by exposing a unified API framework and a single management portal. This guarantees homogeneous provisioning, automation, monitoring, and failover operations, enabling consistent DR/BC plan design and execution regardless of workload placement.

## Network description

The network is structured around three main components: 

- Data Center Interconnection
- Wide Area Network
- Local Area Network

### Data Center Interconnection (DCI)

Interconnection between the Data Centers relies on a high-capacity transport infrastructure built to ensure minimal latency, fault tolerance, and uninterrupted service.  
Key elements include:

### Network Architecture Components

| COMPONENT | DESCRIPTION |
|----------|----------|
| *IP/MPLS backbone* | Fully redundant backbone infrastructure optimized for reliable, resilient, and high-performance routing across the network. |
| *DWDM technology* | Dense Wavelength Division Multiplexing (DWDM) technology supporting high-capacity optical transmission with very low latency and high bandwidth availability. |
| *VLAN-based segmentation* | Provides logical traffic isolation through VLANs, enabling secure multi-tenant environments and separation of traffic domains across different Organizations. |
| *Traffic management policies* | Controls routing behavior, traffic prioritization, and bandwidth allocation to ensure predictable performance and efficient resource utilization. |

The DCI enables operation in a multi-region configuration with three Availability Zones, essential for high availability, synchronous/asynchronous replication, and business continuity.

### Wide Area Network (WAN) 

The WAN provides secure, high-performance connectivity to external networks, supporting access to the services. It includes:

| CATEGORY | DESCRIPTION |
|----------|----------|
| *Shared Internet connectivity* | Offers controlled access to platform services through shared Internet connectivity. |
| *Traffic management* | Provides traffic profiling tools for bandwidth management, flow optimization, and congestion prevention. |
| *Security and performance monitoring* | Includes IDS systems for threat detection and APM systems for application and service performance monitoring. |
| *Dedicated connectivity services* | Supports dedicated line aggregation, VPN connectivity, special-purpose links for data migration, and hosting of termination routers directly within the facilities. |

The WAN ensures each Organization has isolated, secure channels for interacting with the infrastructure while maintaining high security and reliability.

## Data Centers characteristics and technical specification

This section lists the general characteristics and technical specifications of the Data Center.

### General requirements and site criteria

The architecture is designed to meet high standards for security, resilience, and sustainability, aligned with TIER III certifications and current regulatory requirements.  

The Data Centers are selected and designed to reduce environmental and external risks:

- Located in seismic zones classified as zone ≥3.
- Sited away from coasts, major rivers, and heavily trafficked areas.
- Positioned near metropolitan zones while maintaining low risk.
- Equipped with independent power feeds, not derived from the same medium/high-voltage substation.

Compliance with key regulations is ensured.

### Technical specifications

This section lists the technical specifications for each Data Center.

#### The Region A Data Centers 

<a id="MI1"></a>

##### DC MI 1 Bergamo

**General Specifications**

| PARAMETER | VALUE |
|----------|----------|
| Total surface area | 17,600 m² |
| Data hall surface area | 8,050 m² |
| Number of independent data rooms | 10 |
| Seismic risk profile | Secure location |
| Hydro-geological risk profile | Secure location |

**Building**

| PARAMETER | VALUE |
|----------|----------|
| Data hall height | 3.5 m |
| Upper plenum height | 2.5 m |
| Lower plenum height | 2.0 m |
| Raised floor load capacity | 2,000 kg/m² (distributed load); 1,000 kg/m² (concentrated load) |
| External firewalls | REI 240 |
| Internal firewalls | REI 120 |
| Insulation system | Double insulation with defrost system |
| Loading bays | Double loading bay |

**Certifications & Compliance**

| CERTIFICATION / STANDARD | DESCRIPTION |
|----------|----------|
| ANSI/TIA 942-B-2017 Rating 4 | Formerly Tier IV |
| GO | Guarantee of Energy Origin |
| Code of Conduct for Data Center Energy Efficiency | Energy efficiency best practices |
| ISO 9001 | Quality management system |
| ISO 14001 | Environmental management system |
| ISO 22237 | Data centre facilities and infrastructure |
| ISO 27001 | Information security management |
| ISO 50001 | Energy management system |
| ISO/IEC 27017 | Cloud security controls |
| ISO/IEC 27018 | Protection of personal data in cloud environments |
| ISO/IEC 27035 | Security incident and event management |

**Connectivity**

| PARAMETER | VALUE |
|----------|----------|
| Points of entry | 4 |
| Entrance rooms | 2 |
| Main Distribution Areas (MDA) | 2 |
| Carrier neutrality | Carrier-neutral data center |
| Managed connectivity | Available |
| Internet exchange connectivity | Dual transmission system to Milan Internet eXchange (MIX) |

**Energy**

| PARAMETER | VALUE |
|----------|----------|
| Utility connection points | 2 |
| Total IT power | 12 MW IT (2N redundant) |
| UPS redundancy | 2N+1 |
| UPS type | Double-conversion static |
| Individual UPS power | 500 kVA |
| UPS runtime | 15 minutes (emergency conditions); 40 minutes (standard conditions) |
| Generator redundancy | 2N |
| Generator type | Diesel generator units |
| Full-load autonomy | 26 hours (emergency conditions); 52 hours (standard conditions) |

**Cooling**

| PARAMETER | VALUE |
|----------|----------|
| Cooling technology | Chilled water; water-to-water; water-to-air |
| Primary cooling mode | Groundwater cooling system |
| Heat exchanger redundancy | 2N |
| Groundwater extraction wells | 5 |
| Emergency cooling mode | Air/water chiller |
| CRAH redundancy | 2N |

**Security**

| FEATURE | DESCRIPTION |
|----------|----------|
| CCTV | Continuous video surveillance |
| Physical security | 24x7x365 on-site security personnel |
| Parking areas | Separate parking for employees and visitors |
| Perimeter protection | Vehicle bollards |
| Access control | Separate entrances for visitors and goods |
| Secure access points | Mantraps with anti-tailgating and anti-piggybacking systems |
| NOC | Network Operations Center |
| SOC | Security Operations Center |
| FOC | Facility Operations Center |
| BMS | Building Management System |

**Fire Prevention System**

| PARAMETER | VALUE |
|----------|----------|
| Air replacement rate | 2 volumes/hour |
| Extinguishing system | Inert gas |
| Extinguishing gas | IG-541 |
| Cylinder redundancy | 2N |
| Smoke detection | Highly sensitive smoke detection system |
| Liquid leakage detection | Available |
| Module-level protection | Dedicated fire detection and extinguishing system for each module |
| Generator protection | Standalone fire detection and extinguishing system for each generator unit |

#### The Region B Data Centers 

<a id="GE1"></a>

##### DC GE 1 Fiumara

**Building**

| PARAMETER | VALUE |
|----------|----------|
| Data center classification | Tier II |

**Certifications & Compliance**

| CERTIFICATION | DESCRIPTION |
|----------|----------|
| ISO 27001 | Information Security Management |

**Connectivity**

| FEATURE | DESCRIPTION |
|----------|----------|
| Redundant dark fiber connectivity | Two redundant dark fiber links (100 + 100 Gbps) between GE1 and GE2. |

**Energy**

| CATEGORY | FEATURE |
|----------|----------|
| Power Supply | Two power supply branches (A and B) connected to the same substation, delivering up to 1 MW (500 kW + 500 kW). |
| Substation Infrastructure | 3 × 1600 kVA transformers. |
| | 1 medium-voltage main switchboard. |
| | 2 low-voltage switchboards. |
| | 824 kW generator. |
| | 320 kW UPS. |
| Roadmap | Upgrade to Tier III standards planned for completion in 2026. |

**Cooling**

| FEATURE | DESCRIPTION |
|----------|----------|
| Cooling system | Air cooling system composed of 7 CDZ units with water-based technology (chilled water) and liquid cooling capabilities. |

**Security**

| CATEGORY | FEATURE |
|----------|----------|
| Physical Security | Perimeter walls. |
| | Reception area. |
| Access Control | Fingerprint or badge-based access control. |
| Monitoring & Surveillance | Internal VDS system protecting the data center. |
| | Internal armed surveillance service operating 24x7. |

**Fire Prevention System**

| FEATURE | DESCRIPTION |
|----------|----------|
| Fire suppression system | Gas-based extinguishing system with NOVEC 1230 agent. |

#### The Region C Data Centers 

<a id="RM1"></a>

##### DC RM 1 Rome
**General Specifications**

| PARAMETER | VALUE |
|----------|----------|
| Total surface area | 10,730 m² |
| Data hall surface area | 3,120 m² |
| Number of independent data rooms | 6 |
| Floors hosting data halls | 3 |
| Seismic risk profile | Secure location |
| Hydro-geological risk profile | Secure location |

**Building**

| PARAMETER | VALUE |
|----------|----------|
| Data hall height | 3.5 m |
| Upper plenum height | 1.4 m |
| Lower plenum height | 1.95 m |
| Raised floor load capacity | 2,000 kg/m² (distributed load); 1,000 kg/m² (concentrated load) |
| External firewalls | REI 240 |
| Internal firewalls | REI 120 |
| Insulation system | Double insulation with defrost system |
| Loading bays | Double loading bay |

**Certifications & Compliance**

| CERTIFICATION | DESCRIPTION |
|----------|----------|
| ANSI/TIA 942-C-2024 Rating 4 | Formerly Tier IV |
| ISO 9001 | Quality of services offered |
| ISO 14001 | Environmental management system |
| ISO 22237 | Data Center Lifecycle Management |
| ISO 27001 | Information security management |
| ISO 45001 | Workplace health and safety management system |
| ISO 22301 | Business continuity management system |
| ISO 20000-1 | IT service management |

**Connectivity**

| CATEGORY | FEATURE |
|----------|----------|
| Infrastructure | 6 Points of Entrance (PoE) |
| | 2 Entrance Rooms |
| | 2 Main Distribution Areas (MDA) |
| Services | Carrier-neutral data center |
| | Provision of managed connectivity |

**Energy**

| PARAMETER | VALUE |
|----------|----------|
| Total IT power | 6 MW IT (2N redundant) |
| UPS redundancy | 2N+1 |
| UPS type | Double-conversion static |
| Individual UPS power | 500 kVA |
| UPS runtime | 15 minutes at full load in emergency conditions; 30 minutes in standard conditions |
| Generator redundancy | 2N |
| Generator type | Diesel generator units |
| Full-load autonomy | 24 hours in emergency conditions; 48 hours in standard conditions; fuel refill within 12 hours |

**Cooling**

| PARAMETER | VALUE |
|----------|----------|
| Cooling type | Chilled water, water-to-air system |
| Normal operating mode | Air/water chiller with indirect free cooling |
| Chiller redundancy | 2N |
| CRAH redundancy | 2N |

**Security**

| CATEGORY | FEATURE |
|----------|----------|
| Physical Security | CCTV |
| | 24x7x365 on-site security |
| | Separate parking areas for employees and visitors |
| | Vehicle bollards |
| | Separate entrance gates for visitors and goods |
| | Mantrap for visitors and goods with anti-tailgating protection |
| Operations Centers | Network Operations Center (NOC) 24x7x365 |
| | Security Operations Center (SOC) 24x7x365 |
| | Facility Operations Center (FOC) 24x7x365 |
| Facility Management | Building Management System (BMS) |

**Fire Prevention System**

| CATEGORY | FEATURE |
|----------|----------|
| Fire Suppression | Inert gas extinguishing system (IG-541) |
| | Redundancy of extinguishing cylinders: 2N |
| Air Management | Air exchange rate: 2 volumes/hour |
| Detection & Protection | Highly sensitive smoke detection system |
| | Underfloor liquid loss detection system |
| | Fire detection and extinguishing system in each individual module |
| | Standalone fire protection system for every generator unit |