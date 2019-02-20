# Dev SaltStack cluster using Ubuntu and Docker / Docker-compose

### Description
So you want to learn SaltStack?  Download this repo and get started!  Although this provides no tutorials, it will standup a SaltStack master server and three minion servers that will auto-connect.  From there you just have to log into the master server and start learning how to control minions in SaltStack.  This is of course a development setup that ignores the fact that you should NEVER setup SaltStack to just accept minion connections, but, since this is on a private development network only the containers can talk on, it eliminates the hassle of setting up up ssh keys and such.

The purpose of this project is to have a quick development cluster to test new things on.  

### Prerequisites

* A starting base OS of Ubuntu 18.04
* Docker and Docker-compose
* Git
* Public internet connection

### Installation

From a Host server running Ubuntu 18.04 LTS with Docker, Docker-compose, and Git already installed, follow the step-by-step instructions below:

Clone the build repository

```sh
$ git clone https://github.com/jrentz/devSaltCluster.git
$ cd ./devSaltCluster
```

Build the SaltStack master, and 3 minions.

When the containers are built the salt-master and all minions will all be sending their debug info as output, so leave this window open while running the cluster.  ( CTRL-C will exit everything )

```sh
~/devSaltCluster$ sudo ./start.sh
```

Open a NEW terminal window to the host server and from the devSaltCluster repo, log into the salt-master

```sh
~/devSaltCluster$ sudo ./login_master.sh
:/#  echo $ROLE
salt-master
:/#
```

From the SaltStack master, download the Example.sh script and have fun

```sh
:/# cd
:/# wget wget https://raw.githubusercontent.com/jrentz/devSaltCluster/master/salt-stack/Examples.sh
:/# chmod +x Examples.sh
:/# ./Examples.sh
```

Read the script to get some ideas and start looking at the official documentation.  Now you have a setup to
test what you learn.  Have fun!
