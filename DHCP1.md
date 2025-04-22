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

## DHCP Service
| Scope |
| ----------------- |
| 192.168.1.150 - 192.168.1.176 |

1. Install DHCP using: 
`yum -y install dhcp`

2. Enable DHCP to start on system startup using:
`systemctl enable dhcpd`

3. Open DHCP config at /etc/dhcp/dhcpd.conf