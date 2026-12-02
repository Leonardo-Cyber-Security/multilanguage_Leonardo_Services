# Hybrid Services

## General features

### Supply Chain for Storage Hardware

The supply chain for the specialized storage hardware used in the context of this service is a meticulously orchestrated ecosystem designed to ensure reliability, scalability, and compliance with stringent enterprise standards.  

The hardware components—primarily high-capacity storage appliances equipped with solid-state drives (SSD) or hybrid storage configurations—are sourced through a vetted network of global manufacturers and distributors, emphasizing compatibility, resilience, and sustained performance under demanding operational conditions.  

Raw materials and core electronic components typically originate from certified suppliers with strict quality controls and compliance certifications, encompassing ISO standards for manufacturing and environmental responsibility. These parts undergo assembly and rigorous quality assurance testing in strategically located manufacturing centers equipped with state-of-the-art fabrication and diagnostics tools to meet the exacting requirements of enterprise-grade data transfer solutions.  

The finished appliances are then integrated with proprietary firmware and security modules before being provisioned at distribution hubs. These hubs serve as staging areas where customization—such as encryption key injection, network configuration, and audit logging setup—is applied in accordance with customer-specific parameters and security policies. From there, logistics chains involve carefully coordinated transportation utilizing trusted carriers capable of maintaining chain-of-custody protocols, tamper-proof packaging, and real-time tracking until delivery to the client site. 

This layered, end‑to‑end supply chain ensures that hardware is not only performant but also secure and fully traceable throughout its lifecycle, from component sourcing to customer deployment and eventual return for data ingestion and secure sanitization.

### Software Architecture and Development

The software underpinning the service is architected and developed by a dedicated specialized team comprising systems architects, software engineers, and security experts. This team typically operates within a corporate research and development environment with a focus on distributed storage systems, secure data transfer protocols, and device management frameworks. 

System architecture is designed to be modular, supporting scalability and interoperability with diverse enterprise environments and cloud storage backends. Software modules encompass embedded device firmware, secure boot and attestation layers, transfer orchestration engines, encryption key management subsystems, and centralized portals for device tracking, logging, and audit reporting.  
Development activities are governed by agile methodologies, emphasizing iterative testing, continuous integration/continuous deployment (CI/CD) pipelines, and strict adherence to internal coding standards as well as external compliance frameworks such as SOC 2, ISO/IEC 27001, and GDPR where applicable.  

Cross-functional teams collaborate closely with supply chain, security, and operations units to ensure that software updates are rigorously validated for reliability and security before full deployment.

### Software Licensing, Transparency, and Adaptability

The software components of the service embody a balanced approach to licensing and intellectual property protection, combining proprietary elements with open-source frameworks to facilitate transparency, security scrutiny, and adaptability.

Core platform components leverage mature open-source libraries and protocols vetted by the community for security and performance, enabling rights for the client or partners to audit, adapt, and extend functionalities within defined license parameters (such as Apache 2.0, MIT, or similar permissive licenses).  

For proprietary modules—particularly those dealing with encryption, device attestation, and logistics orchestration—customers and regulatory auditors are granted access to source code under non-disclosure agreements or via escrow arrangements to meet compliance and due diligence requirements. This ensures trust in the software stack’s integrity, fosters collaborative innovation in extended use cases, and mitigates vendor lock-in risks.

### Security Patch Management Capabilities Independent of Non-EU Vendors

To address geopolitical and regulatory concerns, the service provider maintains a robust local capability for developing, testing, and applying security patches independently of non-European Union (EU) vendors.  

This strategy encompasses a dedicated European-based security engineering team integrated within the broader development organization, empowered to rapidly respond to emerging vulnerabilities and compliance directives. The team employs advanced vulnerability scanning, static and dynamic code analysis, and threat modeling tools supported by incident response program.  

Patch development follows a rigorous lifecycle: discovery, analysis, coding remediation, multi-environment testing—including integration and regression—and staged rollout guided by well-defined risk criteria and communication protocols with customers.  

This autonomous ecosystem reduces dependency on foreign-sourced software updates for critical security components, minimizes patching latency, and aligns with EU data sovereignty frameworks, reinforcing trust and operational continuity for customers with stringent data protection and audit requirements.

## List of Services

The following table lists the services included in the *Hybrid* category.

| FAMILY | SERVICES |
|----------|----------|
| *Hybrid* | • [Edge Location - Pool Small (Confidential](#edge)<br>• [Bulk Data Transfer](#bulk)<br> |       
<figcaption>ist of families and related Hybrid services</figcaption>

<a id="edge"></a>

### Edge Location - Pool Small (Confidential)

[![Edge Location - Pool Small (Confidential) Interface](assets/images/extract/media/edge.png)](assets/images/extract/media/edge.png)

#### Services Description


The Edge Location Service provides a localized computing platform delivered across distributed edge locations, designed to offer low-latency processing, high availability, and centralized management.  
The virtualization layer uses Proxmox Virtual Environment (Proxmox VE) and SUSE Virtualization integrated with Rancher Suite, according to the deployed configuration. Integrated with a Leonardo Movincloud for orchestration, automation, and governance, the service enables customers to deploy, manage, and scale applications and workloads directly at the edge, close to the point of data generation or consumption.  
The edge infrastructure operates as an extension of the corporate or hybrid cloud environment, maintaining consistent operational standards, security policies, and automation capabilities.

The service is sized in host unit. A single unit is composed by 3 Hosts, with the following settings: 2x 24 Core CPU - 512 GB RAM - 32 TB SSD.

#### Features and Advantages

The main functional capabilities of the service are:

| PLATFORM CAPABILITY | DESCRIPTION |
|----------|----------|
| *Application Hosting* | • Execution of container-based and virtual machine–based applications.<br>• Support for real-time workloads, IoT scenarios, and local data processing.<br>• Automated provisioning of application environments through CMP orchestration. |
| *Multi-tenant Resource Management* | • Logical segmentation of resources across tenants and business units.<br>• Quota-based allocation of CPU, memory, storage, and network resources.<br>• Role-based access control with differentiated permissions. |
| *Automation & Orchestration* | • Automated provisioning of virtual machines, containers, and PaaS components.<br>• Standardized deployment workflows.<br>• End-to-end lifecycle management, including creation, updates, and decommissioning of workloads. |
| *Governance & Security* | • Integration with Identity & Access Management (IAM) systems.<br>• Enforcement of security and compliance policies.<br>• Centralized logging, audit trails, and continuous monitoring. |
| *High Availability & Resilience* | • High-availability clustering and automated failover through the capabilities of Proxmox VE or SUSE Virtualization integrated with Rancher Suite, according to the deployed configuration.<br>• Fault isolation and infrastructure resilience.<br>• Integrated backup and restore capabilities. |

The Architectural components are: 

| ARCHITECTURAL COMPONENT | DESCRIPTION |
|----------|----------|
| *Edge Compute Layer (Proxmox VE / SUSE Virtualization + Rancher Suite)* |  • Proxmox VE provides KVM-based virtual machines and LXC containers.<br>• SUSE Virtualization provides Kubernetes- and KubeVirt-based virtualization, integrated with Rancher Suite.<br>• Clustered resource management through the capabilities of the deployed platform.<br>• Local or distributed storage using the technologies supported by the deployed platform; Proxmox-based configurations can use Ceph, ZFS, or shared storage.<br>• Virtual networking and segmentation through the capabilities of the deployed platform, including bridges, VLANs, and SDN in Proxmox-based configurations. |
| *Movincloud Platform - Secure Cloud Management Platform* | • Central orchestration system for managing distributed edge locations.<br>• Self-service portal for tenants and administrators.<br>• Policy engine for governance, permissions, and compliance enforcement.<br>• Monitoring, metering, and alerting capabilities.<br>• APIs for integration with external systems such as CI/CD, ITSM, and ERP platforms. |
| *Networking & Connectivity* | • Secure connectivity between edge locations and datacenters through VPN, SD-WAN, or MPLS.<br>• Network segmentation through virtualization technologies.<br>• Support for public and private workload addressing. |
| *Integration with Enterprise Systems* | • Integration with corporate authentication systems such as LDAP, Active Directory, and SSO.<br>• Optional integration with Kubernetes for container-native workloads.<br>• Interoperability with public cloud platforms as part of a hybrid cloud model. |

Below are the technical and infrastructural requirements of cloud physical appliances that have been taken into consideration for the design of the technological solution for the services:

| DATACENTER REQUIREMENT | DESCRIPTION |
|----------|----------|
| *Size & Layout* | • Adequate space to accommodate the required racks.<br>• Support for standard rack sizes (42U, 45U, or 48U).<br>• Layout designed to ensure easy access for maintenance and component management. |
| *Cabling Infrastructure* | • Structured and organized cabling system.<br>• Clearly labeled and properly routed cables.<br>• Optimized layout to minimize interference and simplify maintenance activities. |
| *Ventilation & Cooling* | • Appropriate ventilation and cooling systems to maintain optimal operating temperatures.<br>• Rack placement designed to prevent overheating and ensure reliable operation of IT equipment. |
| *Physical Security* | • Protection against unauthorized physical access.<br>• Security measures such as rack locks, biometric access controls, and continuous video surveillance. |
| *Power Capacity* | • Electrical infrastructure sized to support expected workloads.<br>• Power planning based on per-rack and overall datacenter capacity requirements. |
| *Redundant Power Supply* | • High-availability power infrastructure through UPS systems and emergency generators.<br>• Business continuity ensured in the event of primary power failures. |
| *Power Management* | • Monitoring and management of energy consumption.<br>• Optimization of power utilization to improve operational efficiency and reduce costs. |
| *Energy Efficiency* | • Adoption of energy-efficient equipment and infrastructure.<br>• Alignment with datacenter energy management best practices to reduce environmental impact. |

[![Rack energy power output](assets/images/extract/media/energy.png)](assets/images/extract/media/energy.png)

[![Power and BTU of appliances](assets/images/extract/media/power.png)](assets/images/extract/media/power.png)

The service offers the following advantages:

| ADVANTAGES | DESCRIPTION |
|----------|----------|
| *Reduced Latency* | • Processing takes place closer to the data source.<br>• Improved performance for IoT, analytics, and real-time applications. |
| *Operational Continuity* | • Edge sites remain operational even during connectivity disruptions with the central datacenter.<br>• Increased service availability and business continuity. |
| *Local Data Compliance* | • Data remains within defined geographic boundaries.<br>• Facilitates compliance with regulatory and data sovereignty requirements. |
| *Accelerated Innovation* | • Rapid deployment of new services across multiple edge locations.<br>• Centralized orchestration enables faster rollout and reduced time-to-market. |
| *Unified Management* | • Single platform for managing edge and cloud resources.<br>• Automation of provisioning and routine operations reduces operational costs. |
| *Modular Scalability* | • Fast expansion of the infrastructure through the addition of new edge nodes.<br>• Consistent security policies and centralized logging across all locations. |
| *Architectural Flexibility* | • Support for virtual machine–based, containerized, and hybrid workloads.<br>• Flexible deployment model to accommodate diverse application requirements. |
| *Operational Efficiency* | • Standardized processes for deployment, lifecycle management, and governance.<br>• Simplified operations and improved consistency across distributed environments. |

<a id="bulk"></a>

### Bulk Data Transfer

#### Service Description

The Bulk Data Transfer service provides a managed solution for transferring large volumes of data using specialized high-capacity storage hardware and a secure, audited delivery process.  
The service is designed as a full-lifecycle, enterprise-grade data transfer mechanism: from sourcing and provisioning storage appliances to secure transport, data ingestion, and integration with the customer’s infrastructure. It is aimed at scenarios where massive datasets need to be moved reliably and according to strict compliance and security requirements.

#### Features and Advantages

The main features of the service are:

| FEATURE | DESCRIPTION |
|----------|----------|
| *Specialized High-Capacity Storage Appliances* | • Purpose-built storage hardware based on SSD or hybrid drive technologies.<br>• Components sourced through a vetted supply chain of certified manufacturers and distributors.<br>• Optimized for secure, high-capacity data transfer and storage. |
| *Secure Hardware Supply Chain & Lifecycle* | • Controlled sourcing of raw materials and hardware components.<br>• Quality-controlled assembly with firmware and security module integration.<br>• Tamper-proof packaging and secure chain-of-custody throughout transportation and delivery. |
| *Flexible & Modular Software Architecture* | • Modular software stack including device firmware, secure boot, and attestation mechanisms.<br>• Transfer orchestration engines and encryption key management services.<br>• Centralized portals for device tracking, logging, monitoring, and auditing. |
| *Compliance-Oriented Licensing & Transparency* | • Core components leverage open-source libraries under permissive licenses (e.g., Apache 2.0, MIT).<br>• Proprietary modules for encryption, attestation, and logistics orchestration are available under NDA or escrow agreements.<br>• Supports auditability, compliance verification, and due diligence processes. |
| *Autonomous EU-Based Security Patch Management* | • Security patches are developed, validated, and deployed by a European-based security engineering team.<br>• Eliminates dependency on non-EU vendors for critical security updates.<br>• Supports data sovereignty and compliance with European regulatory requirements. |

The main component capabilities of the service are:

| COMPONENT | DESCRIPTION |
|----------|----------|
| *Storage Hardware Appliances* | • High-capacity SSD and hybrid storage devices.<br>• Procured through a certified global supply chain.<br>• Assembled, validated, and tested prior to deployment. |
| *Firmware & Security Modules* | • Firmware provisioning tailored to customer-specific requirements.<br>• Integrated security mechanisms including Secure Boot, device attestation, and encryption key injection.<br>• Ensures trusted device initialization and secure operation. |
| *Transfer Orchestration Engine & Management Portal* | • Centralized platform for orchestrating data transfer workflows.<br>• Device tracking, status monitoring, logging, and audit capabilities.<br>• Management interfaces for provisioning and operational control. |
| *Compliance & Governance Subsystems* | • Licensing, auditing, and governance capabilities.<br>• Security patch management infrastructure.<br>• Compliance with regulatory and security frameworks such as GDPR and industry standards. |
| *Logistics & Delivery Chain* | • Secure logistics process for transporting physical storage appliances.<br>• Tamper-proof packaging and chain-of-custody procedures.<br>• End-to-end shipment tracking until delivery at the customer site. |

The service offers the following advantages:

| ADVANTAGES | DESCRIPTION |
|----------|----------|
| *Enterprise-Grade Reliability & Trustworthiness* | • Secure and traceable data transfer enabled by a rigorously controlled supply chain.<br>• End-to-end auditability ensures high levels of trust, compliance, and operational reliability. |
| *Vendor Independence & Transparency* | • Hybrid approach combining open-source and audited proprietary components.<br>• Reduces vendor lock-in while improving auditability, flexibility, and long-term adaptability. |
| *Regulatory & Compliance Readiness* | • EU-based security patch lifecycle aligned with data sovereignty requirements.<br>• Architecture designed to simplify compliance with GDPR and industry security standards. |
| *Scalability & Flexibility* | • Modular architecture supports incremental capacity expansion.<br>• Easily adapts to different workloads, business requirements, and large-scale data transfer scenarios. |
| *Reduced Operational Burden* | • Hardware sourcing, secure logistics, firmware provisioning, and security configuration are fully managed by the service.<br>• Allows customers to focus on business operations rather than infrastructure management. |