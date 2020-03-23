    This page will cover installation of docker & docker compose.

# Table of content :
* [Install docker](#install_docker)
* [Install docker-compose](#install_docker-compose)

## Install_docker
This instruction is reference to [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04). Please follow the link for further informations.

***
#### Step 1
First, in order to ensure the downloads are valid, add the GPG key for the official Docker repository to your system:

    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

***
#### Step 2
Add the Docker repository to APT sources:

    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

***

#### Step 3
Next, update the package database with the Docker packages from the newly added repo:

    sudo apt-get update

***

#### Step 4
Make sure you are about to install from the Docker repo instead of the default Ubuntu 16.04 repo:

    apt-cache policy docker-ce

You should see output similar to the follow:

    docker-ce:
      Installed: (none)
      Candidate: 5:19.03.8~3-0~ubuntu-xenial
      Version table:
         5:19.03.8~3-0~ubuntu-xenial 500
            500 https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages

Notice that docker-ce is not installed, but the candidate for installation is from the Docker repository for Ubuntu 16.04 (xenial).

***
#### Step 5
Finally, install Docker:

    sudo apt-get install -y docker-ce

***

#### Step 6
Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running:

    sudo systemctl status docker

The output should be similar to the following, showing that the service is active and running:

    ● docker.service - Docker Application Container Engine
       Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
       Active: active (running) since Mon 2020-03-23 04:14:27 WIB; 36s ago
         Docs: https://docs.docker.com
     Main PID: 4151 (dockerd)
       CGroup: /system.slice/docker.service
               └─4151 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

***
#### Step 7 (optional)
If you want to avoid typing sudo whenever you run the docker command, add your username to the docker group:

    sudo usermod -aG docker ${USER}

To apply the new group membership, you can log out of the server and back in, or you can type the following:

    su - ${USER}

***

## Install_docker-compose
This instruction is reference to [Docker docs](https://docs.docker.com/compose/install/). Please follow the link for further informations.

***
#### Step 1
Run this command to download the current stable release of Docker Compose:

    sudo curl -L "https://github.com/docker/compose/releases/download/1.25.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

  To install a different version of Compose, substitute 1.25.4 with the version of Compose you want to use.

***
#### Step 2
Apply executable permissions to the binary:

    sudo chmod +x /usr/local/bin/docker-compose

***
#### Step 3
Test the installation.

    docker-compose --version
    docker-compose version 1.25.4, build 1110ad01

