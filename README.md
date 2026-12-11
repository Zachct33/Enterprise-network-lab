# Enterprise Network Lab

## Project Overview
- Designed, configured, and tested a redundant enterprise network using Cisco packet tracer. This project simulates a business environment with multiple departments, centralized network services, network security, dynamic routing, and high availability.

## Network Architecture 
- Two redundant layer 3 core switches
- Three access switches
- enterprise edge router
- redundant ISP routing paths
- Centralized DHCP and DNS servers
- Simulated external web server

  ## Vlan Segmentation
- vlan 10 Employees 192.168.10.0 /24
- vlan 20 Administration 192.168.20.0 /24
- vlan 30 Servers 192.168.30.0 /24

  ## Technologies implemented
  - OSPF dynamic routing
  - HSRP gateway redundancy
  - LACP EtherChannel
  - Spanning-tree
  - Inter-VLAN routing
  - VLANS and 802.1q trunking
  - DHCP and DHCP relay
  - DNS
  - PAT
  - Standard and extended ACLS
  - SSH remote management
  - Stick MAC port security
 
  - ## Network Security
  - Implemented extended ACLS to prevent employees from accessing the admin VLAN
  - Restricted Ssh access to authorized administrative devices
  - configured port security on employees access ports using sticky MAC addresses
  - Simulated an unauthorized laptop connection to test port security
 
  - ## Redundancy and Failover Testing
  - Verified HSRP failover by shutting down the vlan 10 SVI on Core 1 and confirming that Core 2 transitioned to the active state
  - Modified OSFP interface costs and verified alternate routing paths using tracert/traceroute
  - Configured primary and secondary STP root bridge priorities
  - Implemented EtherChannel to provide redundant layer 2 connectivity
 
   ## Troubleshooting
  
   ## EtherChannel instability
  - Investigated inconsistant EtherChannel interface states, LACP negotiation, and trunk configurations.
   ## DHCP Assignment Failure
  - Investigated DHCP relay configuration, VLAN connectivity, routing tables, and DHCP server reachability
   ## OSPF Path Selection
  - Analyzed OSFP routing tables, interface costs, and trace route results to understand and control routing behavior
 
   ## Incorrect ACL Placement
   - Identified that employee devices could communicate with administrative devices despite an existing ACL. Applied the extended ACL inbound on the employee VLAN interface and verified that unauthorized traffic was blocked.
 
   ## Verification
   - Included screenshots documenting network configurations, connectivity testing, routing adjacencies, security enforcement, gateway failover and troubleshooting.
 
  ## Skills Demonstrated
  - Network Design, layer 2 and layer 3 troubleshooting, dynamic routing, network security, high availability, network segmentation, and infrastructure management.
