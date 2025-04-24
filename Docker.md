[[Home]]

## System Information
| Users |
| ------------ |
| group6 |

| IP Address | Hostname |
| ------------ | ------------ |
| 172.16.1.5 | docker01-group6 |

# Docker01
Docker01 is a Ubuntu system that will connect to the domain and be hosted with Docker.

## Configuration

For the network configuration we followed these steps:

1. Change the directory to `/etc/netplan` 
2. Next, edit the configuration file `00-installer-config,yaml `, using nano or vi. Here is our netplan:

![image](https://github.com/user-attachments/assets/b91c9ce4-9715-4886-a1aa-e01ac2dd3c26)

3. Save the changes and apply with sudo netplan apply.

![image](https://github.com/user-attachments/assets/5175959b-4326-46b9-b31f-da7c8a0b606c)

Next, to create a new user with elevated privileges:
1. Create a new user with 'sudo adduser group6'
2. Set the password 'passwd group6'
3. Next add the new user to the sudo group with `sudo usermod -aG sudo group6`