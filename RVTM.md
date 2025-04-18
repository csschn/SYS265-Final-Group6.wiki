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
| R5    | All Windows systems + 1 Linux system joined to `groupname.local`.                                | 5.1    |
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