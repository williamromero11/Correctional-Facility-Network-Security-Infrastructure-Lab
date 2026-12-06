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

## Technical Highlights

- Designed six isolated departmental IPv4 networks.
- Configured centralized Active Directory authentication.
- Implemented department-based security groups and file permissions.
- Applied least-privilege access controls to departmental resources.
- Configured pfSense firewall rules to restrict lateral network communication.
- Enabled Windows Security auditing for file-system and network-share activity.
- Verified firewall enforcement through packet logs and connectivity testing.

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

| Test | Validation Method | Result |
|---|---|---|
| DHCP address assignment | Verified DHCP leases on departmental networks | Successful |
| DNS connectivity | Tested connectivity to 192.168.50.10 on port 53 | Successful |
| SMB connectivity | Tested connectivity to 192.168.50.10 on port 445 | Successful |
| Outbound HTTPS | Tested TCP connectivity on port 443 | Successful |
| Authorized share access | Tested departmental share access | Successful |
| Unauthorized share access | Tested cross-department access restrictions | Blocked |
| Network segmentation | Verified firewall blocks in pfSense logs | Successful |
| File system auditing | Verified Windows Security Event ID 4663 | Successful |
| Network share auditing | Verified Windows Security Event ID 5145 | Successful |

## Screenshots

### Network Architecture and Interfaces

![Network topology](images/01-network-topology.png)
![pfSense interface assignments](images/02-pfsense-interfaces.png)
![WAN and LAN configuration](images/03-pfsense-wan-lan.png)
![OPT1 through OPT3 configuration](images/04-pfsense-opt1-opt3.png)
![OPT4 through OPT6 configuration](images/05-pfsense-opt4-opt6.png)

### Firewall Configuration

![WAN firewall rules](images/06-firewall-wan.png)
![LAN firewall rules](images/07-firewall-lan.png)
![OPT1 firewall rules](images/08-firewall-opt1.png)
![OPT2 firewall rules](images/09-firewall-opt2.png)
![OPT3 firewall rules](images/10-firewall-opt3.png)
![OPT4 firewall rules](images/11-firewall-opt4.png)
![OPT5 firewall rules](images/12-firewall-opt5.png)
![OPT6 firewall rules](images/13-firewall-opt6.png)

### DHCP and Active Directory

![OPT1 DHCP configuration](images/14-dhcp-opt1-lan.png)
![OPT6 DHCP configuration](images/15-dhcp-opt6-security.png)
![Domain-joined workstation](images/16-domain-joined-workstation.png)
![Departmental file shares](images/17-departmental-file-shares.png)
![Active Directory users and groups](images/22-active-directory-users-groups.png)


### Departmental File Shares and Permissions


![Medical folder permissions](images/19-medical-folder-permissions.png)

### Windows Security Auditing

![Event ID 5145 network share auditing](images/20-windows-event-5145-medical-share.png)
![Event ID 4663 file system auditing](images/21-windows-event-4663-medical-filesystem.png)

Screenshots documenting the network configuration, Active Directory environment, firewall policies, and validation results will be included here.

## Disclaimer

This project was developed in a virtualized lab environment for educational and portfolio purposes. It does not represent a production deployment.
