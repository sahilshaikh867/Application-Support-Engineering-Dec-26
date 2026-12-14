# Chapter 02 – Traditional Computing vs Cloud Computing

**Programme:** Application Support Engineering (L1/L2)  
**Batch:** December 2026 | **Level:** Beginner to Intermediate

[Module home](../README.md) | [Previous chapter](01-Introduction-to-IT-Infrastructure.md)

## Learning objectives

- Explain traditional on-premises computing and cloud computing.
- Compare provisioning, ownership, costs, scalability, security and availability.
- Distinguish capital expenditure (CAPEX) from operational expenditure (OPEX).
- Understand how infrastructure support responsibilities change in the cloud.
- Select a suitable deployment approach based on business requirements.

## 1. Traditional computing

Traditional computing commonly refers to an organization procuring, installing and operating its own IT infrastructure, often in an office server room or data centre. The organization may also lease equipment or use a colocation facility. Traditional infrastructure can use virtualization, automation and managed services; it is not necessarily obsolete.

For example, a college running its admission portal on its own servers must arrange compute, storage, networking, power, cooling, physical security, operating systems, application deployment and maintenance.

### Typical architecture

```mermaid
flowchart TD
    U[Users] --> N[Internet or corporate network]
    N --> F[Organization firewall]
    subgraph DC[Organization data centre]
        F --> W[Web server]
        W --> A[Application server]
        A --> D[(Database server)]
        D --> B[Backup storage]
    end
    T[IT operations team] -. Maintains .-> DC
```

### Infrastructure provisioning lifecycle

1. Estimate workload and capacity requirements.
2. Approve budget and procure or lease equipment.
3. Install racks, power, cooling and network connectivity.
4. Configure servers, operating systems, storage and access controls.
5. Deploy applications and test functionality.
6. Monitor performance, patch systems and maintain backups.
7. Replace or expand hardware as requirements change.

Procurement and installation can take days, weeks or longer depending on the organization. Existing virtualized capacity may be provisioned much faster.

## 2. Cloud computing

Cloud computing is a model for enabling convenient, on-demand network access to a shared pool of configurable computing resources that can be rapidly provisioned and released with relatively little management effort or provider interaction.

Cloud customers consume services such as virtual machines, object storage, databases and networking through consoles, APIs or infrastructure-as-code tools. The provider manages underlying infrastructure; customer responsibilities depend on the service model.

### Typical public cloud architecture

```mermaid
flowchart TD
    U[Users] --> L[Cloud load balancer]
    subgraph C[Cloud environment]
        L --> W1[Application instance 1]
        L --> W2[Application instance 2]
        W1 --> D[(Managed database)]
        W2 --> D
        D --> B[Configured backups]
        W1 --> M[Monitoring]
        W2 --> M
    end
    T[Customer operations team] -. Configures and monitors .-> C
    P[Cloud provider] -. Operates underlying infrastructure .-> C
```

This is an illustrative architecture, not a default cloud configuration. Redundancy, backups, network restrictions and monitoring must be deliberately configured.

### Cloud provisioning lifecycle

1. Select a provider, account, region and service.
2. Configure identity, permissions, network and budget controls.
3. Choose resource sizes and availability requirements.
4. Provision resources through a console, API or automation.
5. Deploy and test the application.
6. Monitor health, security and cost.
7. Scale, modify or release resources when appropriate.

Cloud resources can often be provisioned within minutes, subject to quotas, capacity, approvals and configuration requirements.

## 3. Detailed comparison

| Parameter | Traditional / on-premises | Public cloud |
|---|---|---|
| Ownership | Organization owns or leases equipment | Provider operates underlying infrastructure |
| Initial investment | Often substantial hardware and facility costs | Usually lower initial infrastructure purchase cost |
| Provisioning | Procurement or existing capacity | Self-service APIs and consoles |
| Capacity | Limited by installed resources | Flexible within quotas and available capacity |
| Scaling | Add or reallocate local resources | Resize or add resources, potentially automatically |
| Physical maintenance | Organization or contracted operator | Cloud provider |
| OS maintenance | Usually organization | Customer for IaaS; varies for managed services |
| Networking | Physical and virtual networks | Software-defined networks and managed connectivity |
| Billing | Purchase, lease, power, staff and maintenance | Metered usage, subscriptions or commitments |
| Security | Organization controls its infrastructure | Shared responsibility |
| Availability | Depends on redundancy and recovery design | Depends on selected services and architecture |
| Disaster recovery | Requires alternate capacity and tested recovery | Can use multiple zones or regions with tested recovery |
| Connectivity | Local access may work without internet | Requires suitable network access, not necessarily public internet |
| Control | Greater direct hardware control | Limited by service capabilities and provider policies |
| Portability | Depends on platform and dependencies | Provider-specific services may create lock-in |

## 4. CAPEX and OPEX

**CAPEX (capital expenditure)** is spending on long-lived assets, such as purchased servers and networking equipment, typically capitalized and depreciated according to accounting rules.

**OPEX (operational expenditure)** is spending associated with ongoing operations, such as electricity, support contracts and many cloud service charges.

On-premises environments have both CAPEX and OPEX. Cloud consumption is often treated as OPEX, but accounting treatment depends on contracts, implementation costs and applicable standards.

### Illustrative three-year cost comparison

The following values are hypothetical teaching assumptions in INR, not provider quotes.

| Cost item | On-premises | Cloud |
|---|---:|---:|
| Initial equipment/setup | ₹3,00,000 | ₹30,000 |
| Monthly operating cost | ₹15,000 | ₹22,000 |
| 36 months of operating cost | ₹5,40,000 | ₹7,92,000 |
| Total illustrative cost | ₹8,40,000 | ₹8,22,000 |

Formula: total cost = initial cost + monthly cost × number of months.

At these assumptions, cloud is ₹18,000 cheaper over three years. The break-even point is approximately 38.6 months: (300000 − 30000) / (22000 − 15000). Beyond that point, on-premises becomes cheaper in this simplified model.

Real total cost of ownership (TCO) must include comparable capacity, availability, staffing, licenses, taxes, network transfer, backups, security, migration, depreciation and equipment replacement. Cloud is not automatically cheaper.

## 5. Scalability and elasticity

Scalability is the ability to adjust capacity to meet workload requirements. Vertical scaling increases the capacity of a resource; horizontal scaling adds resources. Elasticity dynamically adjusts capacity to demand, including releasing excess capacity.

```mermaid
flowchart LR
    A[Normal demand] --> B[Two application instances]
    C[Peak demand] --> D[Four application instances]
    E[Demand returns to normal] --> F[Two application instances]
    B --> D --> F
```

Example: an e-commerce website normally needs two application servers but requires four during a festival sale. A traditional environment may use spare local capacity or procure additional equipment. A cloud environment can use configured autoscaling, subject to quotas, startup time and application design. Database bottlenecks and stateful sessions must also be considered.

## 6. Security and shared responsibility

In a typical public-cloud IaaS deployment, the provider secures physical facilities, hardware and the virtualization layer. The customer secures guest operating systems, applications, identities, data and network configurations. Managed services shift some operational duties to the provider, but customers remain responsible for appropriate access and data protection.

| Responsibility | On-premises | Cloud IaaS |
|---|---|---|
| Physical security | Organization/operator | Provider |
| Hardware maintenance | Organization/operator | Provider |
| Guest OS patches | Organization | Customer |
| Application security | Organization | Customer |
| Identity and permissions | Organization | Customer |
| Data classification and access | Organization | Customer |
| Backup configuration and recovery testing | Organization | Customer, using available services |

Exact responsibilities vary by provider, service and contract. Never assume a cloud resource is secure merely because it is hosted by a major provider.

## 7. Availability and disaster recovery

High availability reduces downtime through redundancy and failover. Fault tolerance aims to continue operating despite specified component failures. Disaster recovery restores services after a disruptive event.

- RTO (Recovery Time Objective): target time to restore a service.
- RPO (Recovery Point Objective): target maximum acceptable data loss measured in time.

For example, RTO of two hours and RPO of fifteen minutes mean the recovery plan targets restoration within two hours and no more than fifteen minutes of lost data. These are objectives, not guarantees.

Both traditional and cloud environments can implement redundancy and backups. Cloud regions and availability zones provide building blocks, but a single virtual machine in one zone is still a potential single point of failure.

## 8. Advantages and limitations

### Traditional computing

Advantages: direct hardware control, predictable capacity for stable workloads, local operation where external connectivity is limited, and flexibility for specialized hardware or legacy systems.

Limitations: procurement delays, capacity planning, physical maintenance, upfront investment and the need to arrange recovery facilities.

### Cloud computing

Advantages: rapid provisioning, flexible capacity, managed services, automation and access to geographically distributed infrastructure.

Limitations: variable bills, provider dependencies, quotas, network dependencies, configuration risks and possible data residency or compliance constraints.

## 9. Real-world business examples

| Scenario | Suitable approach | Reason |
|---|---|---|
| Startup launching an uncertain-demand application | Public cloud | Fast provisioning and flexible capacity |
| Factory control system requiring local low-latency operation | On-premises or edge | Local operation and predictable latency |
| Retailer with seasonal online sales | Cloud or hybrid | Elastic capacity for variable demand |
| Bank with legacy core systems and new digital services | Hybrid may be suitable | Integrates existing systems with new services, subject to compliance |
| Research team with temporary compute requirements | Cloud may be suitable | Temporary resources without permanent hardware purchase |

These are illustrative choices. Actual decisions require workload measurements, security review, cost analysis and organizational approval.

## 10. Migration overview

Moving an application to the cloud is not simply copying files to a virtual machine.

1. Inventory applications, dependencies and data.
2. Assess compatibility, compliance, performance and costs.
3. Select a migration strategy (for example, rehost, replatform or refactor).
4. Design identity, networking, backups and monitoring.
5. Test migration in a non-production environment.
6. Plan cutover, rollback and data synchronization.
7. Validate application functionality and operational readiness.
8. Monitor and optimize after migration.

## 11. Application Support Engineer perspective

| Task | Traditional environment | Cloud environment |
|---|---|---|
| Server unavailable | Check host, power, network and virtualization console | Check instance state, provider health, network and guest OS |
| High CPU | Inspect processes and available capacity | Inspect metrics, processes and scaling configuration |
| Storage full | Inspect file systems and storage arrays | Inspect file systems, volume capacity and storage metrics |
| Network failure | Check switches, routers and firewalls | Check routes, security groups, DNS and connectivity |
| Backup failure | Check backup server, media and jobs | Check backup policies, jobs, permissions and retention |
| Cost or capacity issue | Review hardware utilization and procurement | Review usage, billing, quotas and idle resources |

### Scenario: application unavailable after migration

A website worked on-premises but returns a timeout after moving to a cloud virtual machine.

```mermaid
flowchart TD
    A[Record incident and impact] --> B[Check DNS and endpoint]
    B --> C[Check provider health and instance state]
    C --> D[Check network routes and access rules]
    D --> E[Check application listener and logs]
    E --> F[Check database and dependencies]
    F --> G[Follow approved resolution or escalate]
    G --> H[Verify recovery and document findings]
```

Collect timestamps, error messages, affected users, recent changes and relevant monitoring data. A timeout alone does not identify the root cause. Do not open all firewall ports, disable security controls or restart production systems without approval.

## 12. Guided classroom exercise – compare deployment options

No cloud resources or paid services are required.

1. Assume a college admission portal receives 100 concurrent users normally and 1,000 during admission week.
2. Draw an on-premises architecture and a cloud architecture.
3. Identify compute, storage, network, database and monitoring components.
4. Explain how each architecture handles peak demand and a server failure.
5. Calculate the three-year cost using the illustrative values in Section 4.
6. List at least three security responsibilities and two recovery requirements.
7. Recommend an approach, state assumptions and explain trade-offs.

**Expected deliverable:** a comparison table, two architecture diagrams, cost calculation and a short recommendation. Do not claim that concurrent users directly determine server count without load testing.

## 13. Interview questions and answers

1. **What is traditional computing?** An approach in which an organization typically procures or leases and operates its own infrastructure.
2. **What is cloud computing?** On-demand network access to configurable computing resources that can be rapidly provisioned and released.
3. **What is the main difference?** Infrastructure ownership, delivery model and operational responsibility differ.
4. **What is CAPEX?** Expenditure on long-lived assets, subject to accounting rules.
5. **What is OPEX?** Ongoing operational expenditure.
6. **Is cloud always cheaper?** No; compare equivalent workloads and total cost of ownership.
7. **Can traditional infrastructure be virtualized?** Yes, virtualization is not exclusive to cloud computing.
8. **What is horizontal scaling?** Adding more resource instances.
9. **What is vertical scaling?** Increasing the capacity of an existing resource.
10. **What is elasticity?** Dynamic adjustment of capacity to demand.
11. **Who patches an IaaS virtual machine?** Typically the customer patches the guest OS; the provider manages underlying infrastructure.
12. **Does cloud guarantee high availability?** No; availability depends on service selection, configuration and architecture.
13. **What is vendor lock-in?** Difficulty moving workloads due to provider-specific technologies, contracts or dependencies.
14. **What is hybrid cloud?** An integrated arrangement of distinct cloud environments; commonly private and public cloud.
15. **How would you investigate a cloud application timeout?** Check impact, DNS, endpoint, provider health, network rules, service status, logs and dependencies; follow the approved runbook.

## 14. Student assignments

1. Write ten differences between traditional and cloud computing.
2. Draw both architectures for a hospital appointment portal.
3. Calculate 12-, 36- and 60-month costs using Section 4 assumptions.
4. Explain why a backup is not the same as high availability.
5. Compare customer and provider security responsibilities for IaaS.
6. Prepare an incident ticket for a cloud-hosted website timeout.
7. Recommend a deployment approach for a small business with stable demand and explain your assumptions.

## 15. Chapter summary

Traditional computing provides direct infrastructure control, while cloud computing offers on-demand service delivery and flexible resource consumption. Neither is universally superior. Business requirements, cost, security, reliability, latency and operational skills determine the appropriate approach. Application Support Engineers must understand both environments and troubleshoot systematically.

## References

- [NIST SP 800-145 – Definition of Cloud Computing](https://doi.org/10.6028/NIST.SP.800-145)
- [AWS – What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/)
- [AWS – Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Pricing Calculator](https://calculator.aws/)

[Previous chapter](01-Introduction-to-IT-Infrastructure.md) | [Module home](../README.md)
