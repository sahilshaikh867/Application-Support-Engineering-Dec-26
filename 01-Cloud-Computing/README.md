# Module 01 – Cloud Computing Fundamentals

**Programme:** Application Support Engineering (L1/L2)  
**Institute:** TechRel Training & Placement, Pune  
**Trainer:** Sahil Shaikh  
**Batch:** December 2026 | **Level:** Beginner to Intermediate

[Course home](../README.md) | [Daily class updates](../07-Daily-Class-Updates/Day-01.md)

## About this module

This module introduces modern IT infrastructure and cloud computing from an application support perspective. Students learn how applications are hosted, how infrastructure components interact, and how to investigate common operational issues before progressing to Linux, AWS and DevOps.

## Learning outcomes

By the end of the module, students should be able to:

- Explain IT infrastructure, client-server architecture and data centres.
- Compare traditional computing with cloud computing.
- Explain virtualization, hypervisors and virtual machines.
- Distinguish IaaS, PaaS and SaaS, and cloud deployment models.
- Identify major cloud providers and their core service categories.
- Explain scalability, elasticity, high availability and fault tolerance.
- Describe cloud networking, storage, shared responsibility and billing.
- Trace requests through three-tier applications and perform initial support checks.

## Curriculum and notes

The following roadmap follows the main course curriculum. Links are added as chapters are published.

**Theory progress:** 2 of 14 chapters published (14.3%).

| Chapter | Topic | Status |
|---|---|---|
| 01 | [Introduction to IT Infrastructure](Notes/01-Introduction-to-IT-Infrastructure.md) | Available |
| 02 | [Traditional Computing vs Cloud Computing](Notes/02-Traditional-vs-Cloud-Computing.md) | Available |
| 03 | Virtualization, Hypervisors and Virtual Machines | Planned |
| 04 | Introduction to Cloud Computing, Characteristics, Advantages and Limitations | Planned |
| 05 | Cloud Service Models: IaaS, PaaS and SaaS | Planned |
| 06 | Cloud Deployment Models | Planned |
| 07 | AWS, Microsoft Azure and Google Cloud | Planned |
| 08 | Cloud Networking Fundamentals | Planned |
| 09 | Cloud Storage Fundamentals | Planned |
| 10 | Scalability and Elasticity | Planned |
| 11 | High Availability, Fault Tolerance and Disaster Recovery | Planned |
| 12 | Cloud Security and Shared Responsibility | Planned |
| 13 | Cloud Pricing and Billing | Planned |
| 14 | Three-Tier Architecture and Application Support | Planned |

## Module organization

| Directory | Purpose |
|---|---|
| [Notes](Notes/) | Chapter-wise theory, diagrams and examples |
| [Practicals](Practicals/) | Guided hands-on exercises |
| [Assignments](Assignments/) | Student tasks and revision |
| [Interview-Questions](Interview-Questions/) | Technical and scenario-based preparation |

Dedicated practical, assignment and interview files will be published progressively. Chapter 01 already contains a guided lab and revision exercises.

## Learning workflow

```mermaid
flowchart TD
    A[IT infrastructure] --> B[Traditional computing and virtualization]
    B --> C[Cloud fundamentals and models]
    C --> D[Cloud networking and storage]
    D --> E[Availability security and billing]
    E --> F[Application architecture and support]
    F --> G[Linux and AWS modules]
```

## Prerequisites

Basic computer knowledge, internet access and a GitHub account. An AWS account is needed for later authorized cloud labs, not for reading the theory. Use a trainer-approved Linux lab for command exercises.

## Practical roadmap

| Lab | Objective | Status |
|---|---|---|
| 01 | AWS and GitHub account setup, MFA and learning repository | [Day 01 instructions](../07-Daily-Class-Updates/Day-01.md) |
| 02 | Read-only Linux infrastructure inspection | [Chapter 01 guided lab](Notes/01-Introduction-to-IT-Infrastructure.md#10-guided-lab-read-only-linux-health-checks) |
| 03 | Client-server and three-tier architecture mapping | Planned |
| 04 | Virtualization and cloud service model comparison | Planned |
| 05 | Cloud console and billing overview | Planned |

## Student guidelines

- Read the assigned chapter before performing its practical.
- Record commands, observations, errors and resolutions in your personal learning repository.
- Enable MFA and never commit credentials, tokens or private keys.
- Review AWS account plan and billing conditions before creating resources; follow trainer instructions and clean up authorized lab resources when finished.
- Perform troubleshooting only in authorized environments and follow approval procedures for changes.
- Complete assignments and practice explaining concepts in your own words.

## Application support focus

For every infrastructure topic, ask: What does this component do? How can I verify its health? What symptoms appear when it fails? What evidence should I collect before escalation?

## Official references

- [NIST SP 800-145 – Definition of Cloud Computing](https://doi.org/10.6028/NIST.SP.800-145)
- [AWS – What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/)
- [Microsoft Learn – Azure fundamentals](https://learn.microsoft.com/en-us/training/azure/)
- [Google Cloud documentation](https://cloud.google.com/docs)
- [GitHub documentation](https://docs.github.com/)

## Next module

After completing cloud fundamentals, continue with [Linux Operating System](../02-Linux-OS/).

---

**Application Support Engineering Training | December 2026**
