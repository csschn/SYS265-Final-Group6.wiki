[[Home]]

## System Information
| Users |
| ------------ |
| group6 |
| deployer |

| IP Address | Hostname |
| ------------ | ------------ |
| 172.16.1.11 | dhcp02-group6 |
## Configuration
_Following the same configuration as dhcp01._


### Network:
1. Open the network settings with nmtui and configure as shown:
![image](https://github.com/user-attachments/assets/86410967-3136-47c7-bbdb-e82d474649b5)

2. After configuring change the hostname to dhcp02-group6
3. After configuring, make sure that the connection is turned on!!

### Users
1. Create a new user with `sudo adduser group6`
2. Set the password using `sudo passwd group6`
3. Add the user to the wheel group, `sudo usermod -aG wheel group6`

![image](https://github.com/user-attachments/assets/86410967-3136-47c7-bbdb-e82d474649b5)
