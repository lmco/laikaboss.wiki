# Introduction
These install instructions are based on the installation of Laika BOSS on the minimum install of Fedora, CentOS, and RHEL (Red Hat). 

# Prerequisites
There are several packages which are only available in [Extra Packages for Enterprise Linux](https://fedoraproject.org/wiki/EPEL) (EPEL). Note that EPEL is not required if your OS is Fedora. 

    yum install -y epel-release  # Not needed if Fedora
    yum install -y wget vim unzip # just in case it is not on the system