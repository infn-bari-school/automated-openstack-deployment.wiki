Welcome to the automated-openstack-deployment wiki!
---

1. Install a puppet master

   - Install the repo for puppet software

     _rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-6.noarch.rpm_

   - Install the Puppet Master server

     _yum install puppet-server_
   
   - Hiera will be automatically installed as puppet dependence
2. 