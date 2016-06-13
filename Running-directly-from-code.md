This page describes how to run citac directly from code on your machine. Please note that citac runs primarily from within a pre-built Docker container, however for development purposes, you will probably want to run citac directly from code such that code changes are instantly applied.

# Overview

Your machine requires several packages in order to run citac:

* Ruby
* Docker
* Graphviz (for some graph related features like png conversion)

Additionally, some Ruby gems are required:

* thor
* rest-client
* hashdiff

You can also review the following Dockerfiles, from which the citac main Docker image is built. Note that the main image and the Ubuntu 14.04 image share the same base image, such that some dependencies are only used for test execution within containers and are therefore not required on your machine.

* https://github.com/citac/citac/blob/master/ext/docker/images/environments_base/ubuntu-14.04/Dockerfile
* https://github.com/citac/citac/blob/master/ext/docker/images/main/Dockerfile

# Installation

Please run the following instructions to prepare your machine and install citac. Please note that we only tested the instructions on Ubuntu 14.04, however similar instructions will probably work for other distributions as well.

Install prerequisites:

```
$ sudo apt-get update
$ sudo apt-get install -y apt-transport-https ca-certificates g++ gcc git-core graphviz make ruby ruby-dev 
$ sudo gem install --no-ri --no-rdoc thor rest-client hashdiff
```

Install Docker ([please revisit the official installation instructions](https://docs.docker.com/engine/installation/linux/ubuntulinux/)):

```
$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
$ echo "deb https://apt.dockerproject.org/repo ubuntu-trusty main" | sudo tee /etc/apt/sources.list.d/docker.list
$ sudo apt-get update
$ sudo apt-get install -y linux-image-extra-$(uname -r)
$ sudo apt-get install -y docker-engine
$ sudo service docker start
$ sudo usermod -aG docker $(whoami)
```

Please sign out and log in again such that the membership of the `docker` group becomes active.

Install citac:

```
$ cd ~
$ git clone https://github.com/citac/citac.git
$ sudo ln -s ~/citac/bin/citac /usr/bin/citac
$ sudo cp ~/citac/install/docker-ptrace /etc/apparmor.d/
$ sudo apparmor_parser -r /etc/apparmor.d/docker-ptrace
```

Download the test images using the following command. If you like to build them instead, please skip this command.

```
$ docker pull -a citac/environments
```

In order to build the test images, run the following commands. Please note that building the images usually takes **approx. 30 minutes**. If you have already downloaded them (see command above), you do not need to build them.

```
$ cd ~/citac/ext/docker/images
$ ./build-images.sh
```

Finally, verify that the installation was successful:

```
$ mkdir ~/citac/var/specs/verify-install.spec
$ cd ~/citac/var/specs/verify-install.spec
$ citac simple init
$ citac simple os ubuntu-14.04
$ echo "exec { '/bin/echo Hello World': }" > scripts/default
$ sudo citac simple test
$ citac simple results
```

The output of the last command should show a success message that no problems were detected. Please note that the first run of `citac simple test` needs to be executed with root privileges such that the kernel can be configured to allow tracing of processes other than child processes (setting [yama.ptrace_scope](https://www.kernel.org/doc/Documentation/security/Yama.txt) to 0). Subsequent runs in the current session do not require root privileges.

**You are now ready to run citac!**

# Notes on Usage

The commands exposed to regular users are actually located under the subcommand `citac simple` in our main executable. As you have probably already noticed, the verification example already used the subcommand. You need to run `citac simple init` instead of `citac init` for this reason.

Please note that configuration scripts **must** be located under `~/citac/var/specs/` (or whichever directory you installed citac in).