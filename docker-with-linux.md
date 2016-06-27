## Step 1: Install Docker Toolbox

### Developing in Windows or Mac OS X

If you are developing in Mac OS X or Windows, then you need to install Docker Toolbox which will install client libraries and other convenient stuff.

First download Docker Toolbox from https://www.docker.com/toolbox. It is available for Mac OS X 10.8+ and Windows 7+.

> The Docker Toolbox is an installer to quickly and easily install and setup a Docker environment on your computer. Available for both Windows and Mac, the Toolbox installs Docker Client, Machine, Compose (Mac only), Kitematic and VirtualBox.

What's in the toolbox:

- Docker Client - this is a command line client to connect to a remote Docker engine.
- Docker Machine - this is a command line tool to connect to a remote Docker engine. Uses Docker Client to perform such operations. It allows to SSH to a running container if necessary.
- Docker Compose (Mac only) - a tool that can start up multiple docker containers and link them between each other.
- Docker Kinematic - a UI tool to manage Docker.
- VirtualBox - a VM machine.

### Developing in Linux

#### Install Docker Machine

You can install Docker Machine anywhere, including the NAVER Gateway servers. This Docker Machine server will manage all Docker Engine instances in one place.

    wget https://github.com/docker/machine/releases/download/v0.7.0/docker-machine-Linux-x86_64
    chmod +x docker-machine-Linux-x86_64
    sudo mv docker-machine-Linux-x86_64 /usr/bin/docker-machine

#### Configure remote host

For Docker Machine to be able to connect to your remote/local machine, create an SSH key pair in your Docker Machine server.

    cd .ssh
    ssh-keygen
    cat id_rsa.pub > authorized_keys
    chmod 600 authorized_keys

Copy the contents of the `authorized_keys` into the remote server and paste at a `~/.ssh/authorized_keys` location. Make sure the file permissions are set properly.

    chmod 600 ~/.ssh/authorized_keys

At this moment make sure no Docker Engine is installed on this remote host. If Docker is installed, uninstall it.

    sudo yum -y remove docker-engine.x86_64

Then tell Docker Machine to install and configure Docker on your remote/local machine.

- Name: `default`
- IP: `127.0.0.1`

        docker-machine create --driver generic --generic-ip-address 127.0.0.1 --generic-ssh-user irteamsu --engine-insecure-registry 10.99.211.65:5000 --engine-opt dns=10.22.64.6 --engine-opt dns-search=NAVERCORP --engine-opt graph=/home1/irteamsu/apps/docker default

Replace `127.0.0.1` with your remote IP address if different.

- Name: `test-nelo-qa.ncl`
- IP: `10.101.18.79`

        docker-machine create --driver generic --generic-ip-address 10.101.18.79 --generic-ssh-user irteamsu --engine-insecure-registry 10.99.211.65:5000 --engine-opt dns=10.22.64.6 --engine-opt dns-search=NAVERCORP --engine-opt graph=/home1/irteamsu/apps/docker test-nelo-qa.ncl

- Name: `dev-docker-machine-1.ncl`
- IP: `10.113.183.194`

        docker-machine create --driver generic --generic-ip-address 10.113.183.194 --generic-ssh-user irteamsu --engine-insecure-registry 10.99.211.65:5000 --engine-opt dns=10.22.64.6 --engine-opt dns-search=NAVERCORP --engine-opt graph=/home1/irteamsu/apps/docker dev-docker-machine-1.ncl

The output will be:

    Running pre-create checks...
    Creating machine...
    (default) Importing SSH key...
    Waiting for machine to be running, this may take a few minutes...
    Detecting operating system of created instance...
    Waiting for SSH to be available...
    Detecting the provisioner...
    Provisioning with centos...
    Copying certs to the local machine directory...
    Copying certs to the remote machine...
    Setting Docker configuration on the remote daemon...
    Checking connection to Docker...
    Docker is up and running!
    To see how to connect your Docker Client to the Docker Engine running on this virtual machine, run: docker-machine env default

After this, the Docker Engine will be started with approxitely the following options:

    /usr/bin/docker daemon -H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock --storage-driver devicemapper --tlsverify --tlscacert /etc/docker/ca.pem --tlscert /etc/docker/server.pem --tlskey /etc/docker/server-key.pem --label provider=generic --insecure-registry 10.99.211.65:5000 --dns=10.22.64.6 --dns-search=NAVERCORP --graph=/home1/irteamsu/apps/docker

#### Install Docker Compose

Install Docker Compose on the same server as Docker Machine.

    wget https://github.com/docker/compose/releases/download/1.7.1/docker-compose-Linux-x86_64
    chmod +x docker-compose-Linux-x86_64
    sudo mv docker-compose-Linux-x86_64 /usr/bin/docker-compose

### Manually creating a VirtualBox machine

    $ docker-machine create --virtualbox-disk-size=50000 --virtualbox-memory=2048 --virtualbox-cpu-count=4 --driver=virtualbox --engine-insecure-registry="10.99.211.65:5000" default

## Step 2: Set the default Docker Engine

> **Note** Only if you are working with a VM, not a remote server.

Point your local Docker Client and Docker Machine to connect to your Docker Engine.

1. If your host is Linux or Mac OS X:

        eval "$(docker-machine env default)"

    The above will simply set proper environmental variables like:

        $ docker-machine env default
        export DOCKER_TLS_VERIFY="1"
        export DOCKER_HOST="tcp://172.16.62.130:2376"
        export DOCKER_CERT_PATH="/Users/<your username>/.docker/machine/machines/dev"
        export DOCKER_MACHINE_NAME="default"

2. If your host is Windows:

    TODO: Need to find how this is done in Windows.

## Step 3: Configure remote private registry for NELO2

> **Note** Only if you are working with a VM, not a remote server.

We host our Docker images for NELO2 in our Private Docker Registry at http://10.99.211.65:5000. It's like an SFTP server for Docker. There is a Web interface at http://10.99.211.65:8080/#/repositories/ in case you want to browse repositories.

1. Check if there are any docker engines registered in your Docker Machine.

        $ docker-machine ls
        NAME                ACTIVE   DRIVER       STATE     URL                         SWARM
        default             *        virtualbox   Running   tcp://192.168.99.100:2376

2. Next you need to SSH into your **active** VM using Docker Machine (in the above case the active machine is called **default**).

        $ docker-machine ssh default

3. Tell Docker Engine so that it allows to connect to NELO's Private Registry.

    1. If your VM is a Boot2Docker.

            sudo vi /var/lib/boot2docker/profile

    2. If your VM is Ubuntu.

            sudo vi /etc/default/docker

    2. If your VM is CentOS.

            sudo vi /etc/sysconfig/docker

4. In the opened file add the following:

        EXTRA_ARGS="--insecure-registry 10.99.211.65:5000 --dns-search=NAVERCORP --dns=10.22.64.6"

    If `EXTRA_ARGS` does not work, try:

        DOCKER_OPTS="$DOCKER_OPTS --insecure-registry 10.99.211.65:5000 --dns-search=NAVERCORP --dns=10.22.64.6"

    If `EXTRA_ARGS` already holds any data, then append the above value at the end. The above `host:port` is the address of the private registry for NELO2. When done, save the file by typing `:x`. This is a command in `vim` to save and close a file.

5. Once saved, restart the Docker Engine.

    1. If you are developing in Windows or Mac OS X, then:

            docker-machine restart default

    2. If you are developing in Ubuntu and have Docker Engine installed locally, then:

            sudo restart docker

    3. If you are developing in CentOS and have Docker Engine installed locally, then:

            sudo service docker restart

## Step 4: Open Ports

> **Note** Only if you are working with a VM, not a remote server.

At this point you need to shutdown your VM.

    docker-machine stop $DOCKER_MACHINE_NAME

If you are using a VM, then you need to open ports so that you can connect
to running processes from your host.

### VirtualBox

    VBoxManage modifyvm $DOCKER_MACHINE_NAME --natpf1 "CUBRID,tcp,127.0.0.1,33000,,33000"
    VBoxManage modifyvm $DOCKER_MACHINE_NAME --natpf1 "HAProxy,tcp,127.0.0.1,8080,,80"
    VBoxManage modifyvm $DOCKER_MACHINE_NAME --natpf1 "Open API,tcp,127.0.0.1,10088,,10088"
    VBoxManage modifyvm $DOCKER_MACHINE_NAME --natpf1 "Redis,tcp,127.0.0.1,6379,,6379"
    VBoxManage modifyvm $DOCKER_MACHINE_NAME --natpf1 "Webapp,tcp,127.0.0.1,10080,,10080"
    VBoxManage modifyvm $DOCKER_MACHINE_NAME --natpf1 "ES,tcp,127.0.0.1,9200,,9200"

Then start your VM.

    docker-machine start $DOCKER_MACHINE_NAME