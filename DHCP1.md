[[Home]]

## System Information
| Users |
| ------------ |
| group6 |
| deployer |

| IP Address | Hostname |
| ------------ | ------------ |
| 172.16.1.10 | dhcp01-group6 |

## Configuration

### Network:
1. Open the network settings with nmtui and configure as shown:

![image](https://github.com/user-attachments/assets/2942c728-889b-460b-bbd8-04d46a2792b8)
2. After configuring change the hostname to dhcp01-group6
3. After configuring, make sure that the connection is turned on!!

### Users
1. Create a new user with `sudo adduser group6`
2. Set the password using `sudo passwd group6`
3. Add the user to the wheel group, `sudo usermod -aG wheel group6`