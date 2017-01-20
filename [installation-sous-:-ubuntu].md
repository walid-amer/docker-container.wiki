-Prerequisites

 -OS requirements: 

To install Docker, you need the 64-bit version of one of these Ubuntu versions:

    Yakkety 16.10
    Xenial 16.04 (LTS)
    Trusty 14.04 (LTS)

Recommended extra packages

You need curl if you don’t have it. Unless you have a strong reason not to, install the linux-image-extra-* packages, which allow Docker to use the aufs storage drivers. This applies to all versions of Ubuntu.

$ sudo apt-get update

$ sudo apt-get install curl \linux-image-extra-$(uname -r) \linux-image-extra-virtual

Install Docker: 
 
- Update the apt package index.

$ sudo apt-get update

- Install the latest version of Docker, or go to the next step to install a specific version. Any existing installation of Docker is replaced.

$ sudo apt-get -y install docker-engine

