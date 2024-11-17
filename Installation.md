Installing GLUE
---------------

There are two alternative modes for installing command-line GLUE, Docker-based installation and Native installation.

### Docker-based installation

[Docker](https://www.docker.com/) is a platform which allows you to run software in the form of lightweight "containers". GLUE can be installed in the form of Docker containers. We would recommend this route in most circumstances as it offers a quick and less error-prone set-up. Also, GLUE will be isolated from other software on the computer and the operation of GLUE should generally be more predictable.

1.  Install Docker
2.  Familiarise yourself with some Docker concepts
3.  How Docker-based GLUE works
4.  Set up a `gluetools-mysql` container
5.  Set up a `gluetools` container
6.  Hints and tips for Docker-based GLUE
7.  Next steps

#### Install Docker

[Docker Engine Community Edition](https://store.docker.com/search?type=edition&offering=community) is the software that manages Docker containers. It is available for Mac OSX, Windows and various Linux distributions. GLUE has been tested on Docker Engine version 18.06.

#### Familiarise yourself with some Docker concepts

If you are unfamiliar with Docker, you need to learn a few basic concepts. We would recommend at least reading through chapters 1 and 2 of the [Get Started with Docker](https://docs.docker.com/get-started/) guide.

#### How Docker-based GLUE works

GLUE is packaged into two Docker images. The `cvrbioinformatics/gluetools-mysql` image provides the MySQL database which GLUE will use and some scripts for updating it. A container based on this image provides GLUE with its persistent database storage, and runs in the background as a daemon.

The `cvrbioinformatics/gluetools` image provides the GLUE engine software itself plus its 3rd-party dependencies such as RAxML and MAFFT. Containers based on this image will be run in a transient way, each time a GLUE interactive session is run.

#### Set up a `gluetools-mysql` container

Pull the `cvrbioinformatics/gluetools-mysql` image from Docker Hub:

