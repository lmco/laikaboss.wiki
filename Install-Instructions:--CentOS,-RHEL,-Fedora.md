# Introduction
These install instructions are based on the installation of Laika BOSS on the minimum install of Fedora, CentOS, and RHEL (Red Hat). 

# Prerequisites
There are several packages which are only available in [Extra Packages for Enterprise Linux](https://fedoraproject.org/wiki/EPEL) (EPEL). Note that EPEL is not required if your OS is Fedora. 

    yum install -y epel-release  # Not needed if Fedora
    yum install -y wget vim unzip # just incase it is not on the system


# Usability (optional)
Although not required, having these packages installed will either help in parsing log data or troubleshooting signatures.
    yum install -y yara jq  # not needed to LB but probably a good idea to have it


# Laika BOSS Client Library 
The Laika BOSS client library includes the framework (laika.py) for the object module and dispatching logic. It also includes the code for running Laika as a deamonized, networked service using the ZeroMQ broker. Lastly, it provides cloudscan which is a command-line client for sending a local system file to a running service instance of Laika (laikad).

  
    # Create a directory to download and build all the required sources
    mkdir -p /usr/local/src/
    
    # Install needed packages
    yum install -y python27 python-pip gcc redhat-rpm-config python-devel python-zmq
    pip install --upgrade pip # Recommended by not required
    pip install yara-python
    pip install interruptingcow
    
    # Download the Laika BOSS code
    cd /usr/local/src/
    wget -nv https://github.com/lmco/laikaboss/archive/master.zip
    unzip -q master.zip
    rm -f master.zip
    cd laikaboss-master
    python setup.py install
    cd /usr/local/src/