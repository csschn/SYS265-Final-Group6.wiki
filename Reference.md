# Docker Configuration

To start I had to configure some of the prerequisites for docker using `sudo apt install apt-transport-https ca-certificates curl software-properties-common'

Next I added the GPG key for the  Docker repository 
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

Then added the Docker repository to APT sources
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable`

I then installed docker with `sudo apt update`
![image](https://github.com/user-attachments/assets/3e5d0258-d75e-4351-96f6-a6d11ea9561c)

For the application we decided to use nextcloud. 
