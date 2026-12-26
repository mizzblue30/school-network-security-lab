# school-network-security-lab
## School Network Security Implementation

A wireless school network designed and implemented in Cisco Packet Tracer, with separate networks for teachers, students and the school's internal server.

**Network Design**
|VLAN| Users| Network
| --- | --- | --- |
|10| Teachers and printer| 192.168.10.0/24
|20| Students| 192.168.20.0/24
|30| Server| 192.168.30.0/24

Inter-VLAN routing is configured on a Cisco 1941 router to enable controlled communication between networks.

**Security Controls**

- VLAN segmentation to separate network groups.
- WPA2-PSK wireless authentication.
- Extended ACL restricting student access to teacher and server networks.
- Port security on server and printer switch ports.
- Unused switch ports administratively disabled.
- Console and enable passwords on network devices.
- Syslog for centralised event logging.
- Cisco IOS IPS configured to detect ICMP ping traffic using signature 2004.

**Testing and Evidence**

Connectivity and security controls were tested in Packet Tracer. Evidence and test results are available in the project report.

**Limitations**

- The IPS generates alerts for detected ping traffic but does not block it.
- Anyone with the teachers' Wi-Fi password can connect to the teachers' network.
- The design does not include an internet connection.
- Device passwords are shared lab credentials.

**Documentation**

See "School Network Security Project Report.pdf" for the network topology, implementation evidence, security configurations and test results.
