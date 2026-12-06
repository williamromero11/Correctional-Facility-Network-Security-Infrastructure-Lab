# Enterprise Network Security & Active Directory Lab

## Project Overview

Designed and implemented a virtualized enterprise network environment using pfSense and Windows Server to demonstrate network segmentation, centralized identity management, access control, and security monitoring.

The lab simulates a correctional facility IT environment with separate departmental networks, centralized Active Directory authentication, and restricted communication between network segments.

## Objectives

- Design a segmented network architecture using pfSense.
- Configure six department-specific network segments.
- Implement DHCP and centralized DNS services.
- Deploy Windows Server Active Directory Domain Services.
- Configure organizational units, domain users, and security groups.
- Implement role-based access to departmental file shares.
- Configure firewall policies to restrict unauthorized inter-network communication.
- Enable file-system auditing and validate security events.

## Technologies Used

- **Firewall:** pfSense CE 2.9.2
- **Virtualization:** Oracle VirtualBox 7.1.4
- **Server OS:** Windows Server
- **Client OS:** Windows 10 Enterprise
- **Directory Services:** Active Directory Domain Services
- **Networking:** IPv4, DHCP, DNS, TCP/IP, subnetting
- **Security:** Firewall rules, network segmentation, NTFS permissions, auditing
- **Monitoring:** Windows Event Viewer

## Network Architecture

The environment consists of a central server network and six isolated departmental networks.

| Network | Department | Subnet | Gateway |
|---|---|---|---|
| LAN | Servers / Management | 192.168.50.0/24 | 192.168.50.1 |
| OPT1 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| OPT2 | Corrections | 192.168.20.0/24 | 192.168.20.1 |
| OPT3 | Inmate Management | 192.168.30.0/24 | 192.168.30.1 |
| OPT4 | Visitation | 192.168.40.0/24 | 192.168.40.1 |
| OPT5 | Medical | 192.168.60.0/24 | 192.168.60.1 |
| OPT6 | Security Systems | 192.168.70.0/24 | 192.168.70.1 |

**Domain:** `ad.lab.arpa`  
**Domain Controller / DNS Server:** `192.168.50.10`

## Implementation

### 1. Network Segmentation and Firewall Configuration

Configured pfSense with separate interfaces for each department.

- Created independent IPv4 subnets for departmental networks.
- Configured DHCP scopes for automatic client addressing.
- Directed clients to the centralized Windows DNS server.
- Implemented firewall policies to restrict access to other internal networks.
- Allowed authorized access to required domain services.
- Configured outbound HTTP and HTTPS connectivity.

### 2. Active Directory

Deployed Windows Server Active Directory Domain Services.

- Created the `ad.lab.arpa` domain.
- Configured domain users and organizational groups.
- Joined the Windows workstation to the domain.
- Applied Group Policy security settings.
- Configured centralized authentication and account security policies.

### 3. Departmental File Shares and Access Control

Created departmental file shares under `C:\FacilityShares`.

Each department received a dedicated security group and corresponding file-share permissions.

- Configured NTFS permissions based on departmental group membership.
- Applied share permissions and Access-Based Enumeration.
- Restricted unauthorized cross-department file access.

### 4. Security Auditing

Configured Windows auditing to monitor file access and sharing activity.

- Enabled File System auditing.
- Enabled File Share and Detailed File Share auditing.
- Configured auditing for file creation and deletion activity.
- Verified relevant Security Event IDs, including 4663 and 5145.

## Validation and Testing

The lab was tested to verify network connectivity, domain services, and security restrictions.

| Test | Expected Result |
|---|---|
| DHCP address assignment | Successful |
| DNS connectivity to domain controller | Successful |
| SMB connectivity to domain controller | Successful |
| Outbound HTTPS connectivity | Successful |
| Authorized departmental share access | Successful |
| Unauthorized departmental share access | Blocked |
| Inter-network access | Blocked by firewall policy |
| Windows security auditing | Events generated and verified |

## Screenshots

Screenshots documenting the network configuration, Active Directory environment, firewall policies, and validation results will be included here.

## Disclaimer

This project was developed in a virtualized lab environment for educational and portfolio purposes. It does not represent a production deployment.
