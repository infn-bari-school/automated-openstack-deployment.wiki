Welcome to the automated-openstack-deployment wiki!
---

1. Install a puppet master

   - Install the repo for puppet software

     _rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-6.noarch.rpm_

   - Install the Puppet Master server

     _yum install puppet-server_
   
   - Hiera will be automatically installed as puppet dependence

2. Configure the Puppet Master

   - Download all the configuration files in the config dir on this repo into /etc/puppet dir
   on your puppet master host. You don't need to modify them.

     wget -O /etc/puppet/autosign.conf https://raw.githubusercontent.com/pon-prisma/OpenStack-Installation-Guide/master/puppet/config/autosign.conf

     wget -O /etc/puppet/hiera.yaml https://github.com/pon-prisma/OpenStack-Installation-Guide/raw/master/puppet/config/hiera.yaml
     
     wget -O /etc/puppet/puppet.conf https://raw.githubusercontent.com/pon-prisma/OpenStack-Installation-Guide/master/puppet/config/puppet.conf 