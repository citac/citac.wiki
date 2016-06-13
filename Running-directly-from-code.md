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