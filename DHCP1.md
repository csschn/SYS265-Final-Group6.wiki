[[Home]]

## System Information
| Users |
| ------------ |
| group6 |
| deployer |

| IP Address | Hostname |
| ------------ | ------------ |
| 172.16.1.10 | dhcp01-group6.group6.local |

## Configuration

### Network:
1. Open the network settings with nmtui and configure as shown:

![{1CDD6A1F-1811-435B-A448-7C12EC2035D9}](https://github.com/user-attachments/assets/26295c90-8fe3-463d-908d-ab9658ea8a51)
2. After configuring change the hostname to dhcp01-group6.group6.local
3. After configuring, make sure that the connection is turned on!!

### Users
1. Create a new user with `sudo adduser group6`
2. Set the password using `sudo passwd group6`
3. Add the user to the wheel group, `sudo usermod -aG wheel group6`