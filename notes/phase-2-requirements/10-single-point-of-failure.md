# Topic 10: Single Point of Failure (SPOF)

## 1. What is a Single Point of Failure?

A Single Point of Failure (SPOF) is one component whose failure can cause the entire system, or a critical part of it, to stop working.

## 2. Real-World Example

Imagine a computer lab with 50 computers but only one network switch.

If that switch fails, all 50 computers may lose network access.

That switch is a SPOF.

## 3. Examples of SPOF

| System | Possible SPOF |
|---|---|
| Website | Only one web server |
| Database | Only one database server |
| Network | Only one central router |
| Application | One critical service required by all features |

## 4. How to Prevent SPOF

### Redundancy
Add backup components so the system does not depend on only one component.

### Load Balancing
Distribute traffic across multiple servers.

### Replication
Maintain copies of important data.

### Failover
Automatically switch to a healthy backup when a component fails.

### Distributed Architecture
Avoid depending on one critical component for the entire service.

## 5. System Design Example

Poor architecture:
- One web server
- One database server
- No backup

If the database server fails, the application may stop working.

Better architecture:
- Multiple web servers
- Load balancer
- Database replication
- Backup and recovery
- Monitoring and failover

Important: Multiple web servers do not eliminate every SPOF if they still depend on one database server or network switch.

## 6. SPOF vs Fault Tolerance

| SPOF | Fault Tolerance |
|---|---|
| A critical weakness | Ability to handle failures |
| One component may stop the service | Service continues despite certain failures |
| Should be eliminated where practical | Achieved using redundancy and failover |

## 7. Key Takeaway

A SPOF is a component whose failure can stop a critical system.

System designers identify SPOFs and reduce their impact using redundancy, replication, failover, and recovery mechanisms.