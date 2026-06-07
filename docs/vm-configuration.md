## Overview
This document describes the virtual machine setup used in the log processing environment.

The environment consists of two virtual machines deployed in a private network. Both VMs use **static IP addresses** to ensure stable communication between pipeline components. `VM_1` generates and forwards authentication logs, while `VM_2` hosts the log processing and analytics stack.

## VM_1 - Target Node

**Hostname:** lab-vm-target  
**Role:** Log source node  
**Image:** Ubuntu Server 26.04 LTS  
**Username:** `labadmin`  
**Password:** `LabAdmin2026!`  
**Config:** 4GB RAM, 2 vCPU, 30GB disk space

### Network Configuration

* IP Address: `192.168.1.101`
* Subnet: `192.168.1.0/24`
* Gateway: `192.168.1.1`

### Installed Components

* Fluent Bit
* rsyslog 
* OpenSSH

## VM_2 - Stack Node

**Hostname:** lab-vm-stack  
**Role:** Data processing and analytics node  
**Image:** Ubuntu Server 26.04 LTS  
**Username:** `labadmin`  
**Password:** `LabAdmin2026!`  
**Config:** 16GB RAM, 4 vCPU, 80GB disk space  

### Network Configuration

* IP Address: `192.168.1.102`
* Subnet: `192.168.1.0/24`
* Gateway: `192.168.1.1`

### Installed Components

* Docker  
    * Splunk
    * Apache NiFi
    * Apache Kafka
    * Kafka UI
* OpenSSH
