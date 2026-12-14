# Chapter 01 – Introduction to IT Infrastructure

**Programme:** Application Support Engineering (L1/L2)  
**Batch:** December 2026 | **Level:** Beginner

[Module home](../README.md) | [Course home](../../README.md)

## Learning objectives

- Identify the hardware, software, networking and storage components of IT infrastructure.
- Explain how clients, servers and data centres work together.
- Trace a web request through a three-tier application.
- Perform basic, read-only infrastructure health checks and document findings.

## 1. What is IT infrastructure?

IT infrastructure is the collection of physical and virtual resources, software, networks and supporting facilities used to deliver and operate IT services. A banking application, for example, needs servers to execute code, databases to store transactions, networks to connect components, and monitoring to detect failures.

## 2. Core components

| Component | Purpose | Examples |
|---|---|---|
| Compute | Execute instructions | Physical server, virtual machine |
| CPU | Process instructions | Processor cores |
| RAM | Hold active data temporarily | 8 GiB memory |
| Storage | Persist data | SSD, HDD, network storage |
| Network | Connect systems | Switch, router, firewall |
| Operating system | Manage hardware and processes | Linux, Windows Server |
| Application | Deliver business functionality | Web portal, API |
| Database | Store and retrieve data | MySQL, PostgreSQL |
| Monitoring | Observe system health | CloudWatch, Prometheus |

RAM is volatile: its contents normally disappear when power is lost. Persistent storage retains data across normal restarts. A backup is a separate recoverable copy, not simply another folder on the same disk.

## 3. Hardware and software

Hardware consists of physical components such as processors, memory, disks and network interfaces. Software consists of instructions and programs, including operating systems, drivers, middleware and applications.

The operating system schedules processes, manages memory, provides file systems and controls access to devices. Middleware provides supporting capabilities such as web serving, messaging or application runtimes.

## 4. Clients and servers

A client requests a service; a server processes requests and returns responses. These are roles, not necessarily distinct types of hardware. A server can also act as a client when calling another service.

```mermaid
flowchart LR
    A[Browser client] -->|HTTPS request| B[Web server]
    B -->|HTTP response over TLS| A
```

Examples: a browser requests a web page; an SSH client connects to a Linux server; an application connects to a database server.

| Server type | Responsibility | Example |
|---|---|---|
| Web | Serve web content or proxy requests | Nginx, Apache |
| Application | Execute business logic | Node.js, Java runtime |
| Database | Manage persistent structured data | PostgreSQL |
| DNS | Resolve domain names | DNS resolver or authoritative server |
| File | Provide shared files | NFS server |

## 5. Networking fundamentals

An IP address identifies a network interface within a network context. DNS resolves names to records such as IP addresses. A port identifies a transport-layer service endpoint. TCP provides reliable ordered byte streams; UDP sends datagrams without built-in delivery guarantees.

| Protocol | Common port | Purpose |
|---|---:|---|
| HTTP | TCP 80 | Web communication |
| HTTPS | TCP 443 | Encrypted web communication |
| SSH | TCP 22 | Secure remote administration |
| DNS | UDP/TCP 53 | Name resolution |
| MySQL | TCP 3306 | Database connections |
| PostgreSQL | TCP 5432 | Database connections |

These are conventional defaults, not mandatory configurations. HTTPS can also use HTTP/3 over QUIC (UDP 443). A firewall controls permitted traffic; a router forwards packets between networks; a switch connects devices within a local network.

## 6. Servers and data centres

A data centre is a facility housing computing, storage and networking equipment, with supporting power, cooling, physical security and connectivity. Racks organize equipment; UPS systems provide temporary power during interruptions; generators may provide longer backup power. Redundant components reduce some failure risks but do not guarantee uninterrupted service.

On-premises infrastructure is operated in facilities controlled by an organization. Cloud infrastructure provides resources through a service model, often using provider-operated data centres. Virtualization enables multiple isolated virtual machines to share physical hardware; it is covered in a later chapter.

## 7. Three-tier application architecture

```mermaid
flowchart LR
    U[User browser] -->|HTTPS| W[Presentation tier]
    W -->|Application request| A[Application tier]
    A -->|Database query| D[(Data tier)]
    D --> A
    A --> W
    W --> U
```

- Presentation tier: user interface and web delivery.
- Application tier: validation, authentication and business logic.
- Data tier: persistent data and queries.

For an e-commerce login, the browser sends a request, the application validates the input and checks the relevant account data, then returns a response. Passwords should be verified using secure password hashes, never stored as plaintext. Database access should be restricted to authorized application components.

## 8. Availability, performance and security

Availability describes whether a service is usable when needed. Performance includes response time, throughput and resource utilization. Security protects confidentiality, integrity and availability. Monitoring, access control, patching, backups and tested recovery procedures help support these goals.

A healthy server does not necessarily mean a healthy application. An application may fail because of an expired certificate, unavailable database, incorrect configuration or dependency outage.

## 9. Application Support Engineer responsibilities

L1 support typically receives alerts and tickets, performs approved initial checks, records evidence and escalates when necessary. L2 support typically performs deeper log, configuration and dependency analysis and implements authorized resolutions. Exact responsibilities depend on organizational procedures.

### Scenario: website unavailable

1. Record the time, affected URL, symptoms and business impact.
2. Check whether the problem affects one user or many.
3. Check DNS resolution and HTTP response.
4. Review infrastructure health and application monitoring.
5. Check service status, resource utilization and relevant logs.
6. Investigate dependencies and recent approved changes.
7. Escalate or follow an approved runbook; verify recovery and document findings.

Do not restart production services, change firewall rules or delete logs without authorization.

## 10. Guided lab: read-only Linux health checks

**Prerequisite:** an authorized Linux lab machine (Ubuntu or Amazon Linux 2023), with the relevant utilities installed. No AWS resources need to be created. Replace example service names with those actually installed.

| Command | Purpose | What to inspect |
|---|---|---|
| `hostname` | Identify host | Expected hostname |
| `cat /etc/os-release` | Identify OS | Distribution and version |
| `uptime` | Check uptime and load | Load averages in context of CPU count |
| `lscpu` | Inspect CPU | Logical CPUs and architecture |
| `free -h` | Inspect memory | Available memory and swap |
| `df -h` | Inspect file systems | Usage and available space |
| `ip addr` | Inspect interfaces | Assigned IP addresses |
| `ip route` | Inspect routing | Default route if applicable |
| `ss -lnt` | Inspect TCP listeners | Expected listening ports |
| `getent hosts example.com` | Test name resolution | Returned address records |
| `curl -I --max-time 10 https://example.com` | Test HTTPS response | HTTP status or connection error |
| `systemctl status nginx --no-pager` | Inspect example service | Active state or unit not found |

Run each command separately and record actual output. A missing utility or service is not proof of an outage. A failed external request may reflect DNS, routing, proxy, TLS or remote-service issues. Do not share sensitive addresses, credentials or logs publicly.

## 11. Interview questions and answers

1. **What is IT infrastructure?** Resources and supporting systems used to deliver and operate IT services.
2. **What is the difference between RAM and storage?** RAM holds active data temporarily; persistent storage retains data across restarts.
3. **What is a server?** A system or process that provides services to clients.
4. **What is DNS?** A distributed naming system that resolves names to records, including IP addresses.
5. **What is a data centre?** A facility housing IT equipment and supporting power, cooling, security and connectivity.
6. **What are the three application tiers?** Presentation, application and data.
7. **What is a firewall?** A control that permits or blocks network traffic according to rules.
8. **Does HTTP 200 prove the entire application is healthy?** No; it confirms a successful response to that particular request.
9. **How do you check Linux disk usage?** Use `df -h` for file-system capacity and usage.
10. **What should L1 do when a production incident cannot be resolved?** Document evidence, impact and checks, then escalate according to the runbook.

## 12. Assignment

- Draw a client-server diagram and a three-tier architecture.
- Compare CPU, RAM and persistent storage with examples.
- Explain five common network protocols and their default ports.
- Run the read-only lab and submit a sanitized table of observations.
- Write a sample incident ticket for an unavailable website, including impact, checks and escalation criteria.

## 13. Summary

IT infrastructure is the foundation of application delivery. Understanding compute, storage, networking, operating systems and application dependencies enables systematic troubleshooting rather than guesswork.

## References

- [IBM – IT infrastructure](https://www.ibm.com/think/topics/infrastructure)
- [MDN – How the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works)
- [Linux manual pages](https://man7.org/linux/man-pages/)

[Return to module home](../README.md)
