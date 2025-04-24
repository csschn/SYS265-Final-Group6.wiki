# Docker Configuration

To start I had to configure some of the prerequisites for docker using `sudo apt install apt-transport-https ca-certificates curl software-properties-common'

Next I added the GPG key for the  Docker repository 
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

Then added the Docker repository to APT sources
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable`

I then installed docker with `sudo apt update`
![image](https://github.com/user-attachments/assets/3e5d0258-d75e-4351-96f6-a6d11ea9561c)

For the application we decided to use nextcloud. 

Before I could SSH into Docker, I needed to enable SSH. I followed the steps in a previous lab. ([Link](https://github.com/lizzy9596/sys-265/wiki/Docker-Lab).

To start, I configured the hosts with `nano etc/hosts`

![image](https://github.com/user-attachments/assets/4137c242-4dfa-4d12-b695-eef093712168)

After SSH was successful

![image](https://github.com/user-attachments/assets/8368cc22-e4cd-4f3f-b7b9-06791ff2747e)

# Nextcloud 

To install Nextcloud, I followed the official documentation ([link](https://nextcloud.com/blog/how-to-install-the-nextcloud-all-in-one-on-linux/))

To start I needed to install AIO with the below commands 
```
sudo docker run \
--sig-proxy=false \
--name nextcloud-aio-mastercontainer \
--restart always \
--publish 80:80 \
--publish 8080:8080 \
--publish 8443:8443 \
--volume nextcloud_aio_mastercontainer:/mnt/docker-aio-config \
--volume /var/run/docker.sock:/var/run/docker.sock:ro \
ghcr.io/nextcloud-releases/all-in-one:latest

```



