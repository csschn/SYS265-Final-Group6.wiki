[[Home]]

| Req # | Description                                                                                      | Test # |
|-------|--------------------------------------------------------------------------------------------------|--------|
| R1    | Redundant AD infrastructure. Login + AD tools must work with only DC1 or DC2 online.             | 1.1    |
| R1    | Test domain login while DC2 is offline.                                                          | 1.2    |
| R1    | Test domain login while DC1 is offline.                                                          | 1.3    |
| R2    | Redundant DHCP should lease IPs if one server fails.                                             | 2.1    |
| R2    | Shutdown DHCP1, run `ipconfig /renew` on W1.                                                     | 2.2    |
| R2    | Shutdown DHCP2, run `ipconfig /renew` on W1.                                                     | 2.3    |
| R3    | Ansible (MGMT2) controls all Linux systems (excluding firewall + Windows).                       | 3.1    |
| R3    | Run ping module from MGMT2 to all managed Linux systems.                                         | 3.2    |
| R4    | Deploy non-covered app to Util using Ansible.                                                    | 4.1    |
| R5    | All Windows systems + 1 Linux system joined to `groupname.local`.                                | [5.1](https://github.com/csschn/SYS265-Final-Group6/wiki/RVTM/_edit#51-all-windows-systems--1-linux-system-joined-to-groupnamelocal)|
| R5    | Validate domain join for W1, W2, MGMT1, Docker.                                                  | 5.2    |
| R6    | AD group `linux-admins` can sudo on a Linux system.                                              | 6.1    |
| R6    | Log in as group member and verify `sudo` access.                                                 | 6.2    |
| R7    | Install Docker on host.                                                                          | 7.1    |
| R7    | Deploy non-WordPress app/wiki on Docker.                                                         | 7.2    |
| R8    | Domain GPO enables RDP between W1 and W2.                                                        | 8.1    |
| R9    | Corporate wallpaper applied via GPO to W1, W2, MGMT1.                                            | 9.1    |
| R10   | GPO redirects user profiles to DFS share.                                                        | 10.1   |
| R11   | Use Ansible to install `apt` package on Ubuntu system.                                           | 11.1   |
| R12   | Use Ansible to install `yum` package on Rocky system.                                            | 12.1   |
| R13   | Use Ansible to create a new Linux user.                                                          | 13.1   |
| R14   | Use Ansible to create a new Windows domain user.                                                 | 14.1   |


## TASKS:

### 5.1: All Windows systems + 1 Linux system joined to `groupname.local`.

**W1:**

![{309E7513-BB12-43CE-8815-8EAE423DB46B}](https://github.com/user-attachments/assets/c77317d3-93e0-4f7c-bf75-3298adbb853d)


**W2:** 

![{810788E4-8EC3-4D90-A3CA-D18421CA526B}](https://github.com/user-attachments/assets/8b6f2fe6-e2c8-42a7-a248-7153d9de34e2)

**DC1:**

![{582D8687-9A6D-4870-A07D-165FD1440610}](https://github.com/user-attachments/assets/a4d9f29b-7bf9-43d9-993d-fe1a75215a0e)

**DC2:** 

![{AA82E6AF-6050-4B27-89DD-82AC70BAA556}](https://github.com/user-attachments/assets/3b313433-74e5-49eb-9217-67c7f94e5e8d)

**DFS1:**

**DFS2:**

**MGMT1:**

![{6A75FCE2-6D2E-404F-9769-C5A5FF981CE2}](https://github.com/user-attachments/assets/968d411c-c340-4a6b-8367-90bcdc578f90)

