[[Home]]

## System Information
| Users |
| ------------ |
| group6 |
| deployer |

| IP Address | Hostname |
| ------------ | ------------ |
| 172.16.1.16 | mgmt02-group6 |

To change Network configurations, you will need to access the /etc/netplan/00-installer-config.yaml file. This is needed to configure all things related to your Network config. To do this, run the following command:

````
sudo nano /etc/netplan/00-installer-config.yaml
````

![image](https://github.com/user-attachments/assets/ae1105f4-a92b-4fb8-90f5-c7c353f8e5c9)

![image](https://github.com/user-attachments/assets/5175959b-4326-46b9-b31f-da7c8a0b606c)

**Show that `sudo netplan apply` worked, run the `ip a` command shown above.**