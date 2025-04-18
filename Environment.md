[[Home]]

| System   | Description                                                        | Notes                                          | IP Address     | Documentation     |
|----------|--------------------------------------------------------------------|------------------------------------------------|----------------|-------------------|
| **FW1**  | PFSense Firewall between SYS265-WAN and GROUP-LAN                   | WAN on 10.0.17.200, LAN on 192.168.1.1        | 192.168.1.1    | [[FW1]]           |
| **Docker** | Ubuntu                                                           | Dockerized CMS                                 | 192.168.1.110  | [[Docker]]        |
| **DHCP1**  | RockyOS                                                           | Redundant DHCP, Controlled by Ansible via SSH/RSA Keys | 192.168.1.90   | [[DHCP1]]         |
| **DHCP2**  | RockyOS                                                           | Redundant DHCP, Controlled by Ansible via SSH/RSA Keys | 192.168.1.100  | [[DHCP2]]         |
| **DC1**   | Server 2019 Core                                                  | Redundant ADDS and DNS Services               | 192.168.1.30   | [[DC1]]           |
| **DC2**   | Server 2019 Core                                                  | Redundant ADDS and DNS Services               | 192.168.1.40   | [[DC2]]           |
| **MGMT1** | Server 2019 GUI                                                   |                                                | 192.168.1.10   | [[MGMT1]]         |
| **W1**    | Windows 10                                                         | DHCP Client/Domain Joined                     | DHCP (.100-.150)| [[W1]]            |
| **W2**    | Windows 10                                                         | DHCP Client/Domain Joined                     | DHCP (.100-.150)| [[W2]]            |
| **MGMT2** | Ubuntu                                                             | Ansible/Network Management (Pick a free IP outside DHCP scope) | 192.168.1.20   | [[MGMT2]]         |
| **DFS1**  | Server 2019 Core                                                  | Distributed File System that Stores Domain User Profiles & Desktop | 192.168.1.70   | [[DFS1]]          |
| **DFS2**  | Server 2019 Core                                                  | Distributed File System that Stores Domain User Profiles & Desktop | 192.168.1.80   | [[DFS2]]          |
| **Util**  | RockyOS                                                           | Domain Joined                                  | 192.168.1.120  | [[Util]]          |

