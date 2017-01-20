

    System Requirements: 

Docker for Mac will launch only if all of these requirements are met.

 - Mac must be a 2010 or newer model, with Intel’s hardware support for memory management unit (MMU) virtualization; i.e., Extended Page Tables (EPT) and Unrestricted Mode.

- OS X El Capitan 10.11 and newer macOS releases are supported. At a minimum, Docker for Mac requires macOS Yosemite 10.10.3 or newer, with the caveat that going forward 10.10.x is a use-at-your-own risk proposition.

 Starting with Docker for Mac stable release 1.13 (upcoming), and concurrent Beta releases, we will no longer address issues specific to OS X Yosemite 10.10. In future releases, Docker for Mac could stop working on OS X Yosemite 10.10 due to the deprecated status of this OS X version. We recommend upgrading to the latest version of macOS.

- At least 4GB of RAM

- VirtualBox prior to version 4.3.30 must NOT be installed (it is incompatible with Docker for Mac)

- Note: If your system does not satisfy these requirements, you can install Docker Toolbox, which uses Oracle Virtual Box instead of HyperKit.

Step 1. Install and Run Docker for Mac

- Double-click [https://docs.docker.com/docker-for-mac/#download-docker-for-mac](docker.dmg)to open the installer, then drag Moby the whale to the Applications folder.

![](https://github.com/walid-amer/docker-container/blob/master/docker-app-drag-mac.png)

You will be asked to authorize Docker.app with your system password during the install process. Privileged access is needed to install networking components and links to the Docker apps.

Double-click Docker.app to start Docker.

![](https://github.com/walid-amer/docker-container/blob/master/docker-app-in-apps-mac1.png)

The whale in the top status bar indicates that Docker is running, and accessible from a terminal.
