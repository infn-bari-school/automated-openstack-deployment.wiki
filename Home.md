Welcome to the automated-openstack-deployment wiki!
---

1. Install a Puppet Master

   - Install the repo for puppet software for Ubuntu 14.04
      * `wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb`
      * `sudo dpkg -i puppetlabs-release-trusty.deb`
      * `sudo apt-get update`

   - Install the Puppet Master server
      * `sudo apt-get install puppet master`
      * `sudo service puppetmaster status`

   - Hiera will be automatically installed as puppet dependence

2. Configure the Puppet Master

   Download all the configuration files in the config dir on this repo into /etc/puppet dir
   on your puppet master host. You don't need to modify them.

      * `wget -O /etc/puppet/autosign.conf https://raw.githubusercontent.com/pon-prisma/OpenStack-Installation-Guide/master/puppet/config/autosign.conf`

      * `wget -O /etc/puppet/hiera.yaml https://github.com/pon-prisma/OpenStack-Installation-Guide/raw/master/puppet/config/hiera.yaml`
     
      * `wget -O /etc/puppet/puppet.conf https://raw.githubusercontent.com/pon-prisma/OpenStack-Installation-Guide/master/puppet/config/puppet.conf` 

    Create some directories for future use
      *  `sudo mkdir -p /etc/puppet/hieradata/nodes`
      *  `sudo mkdir /etc/puppet/manifests/nodes`