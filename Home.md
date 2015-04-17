Welcome to the automated-openstack-deployment wiki!
---
Exploit cloud computing features in order to auto-provisioning the resources for a puppet server

a. Login to the OpenStack Horizon dashboard

* `http://212.189.205.200/horizon/`
* `username: admin_group_< your group >`
* `password: < your password >`

b. Upload your ssh public key

c. Customise the security group in order to feet your requirements

d. Instantiate one VM using the flavour _m1.medium_ and the _image ubuntu_

----
1. Install a Puppet Master
  
   - define the puppet master in /etc/hosts
      * `echo "< your puppetmaster vm ip address> puppetmaster.school.cloud.ba.infn.it puppetmaster"`
      * `Eg: 172.20.0.46 puppetmaster.school.cloud.ba.infn.it puppetmaster`     

   - Install the repo for puppet software for Ubuntu 14.04
      * `wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb`
      * `sudo dpkg -i puppetlabs-release-trusty.deb`
      * `sudo apt-get update`

   - Install the Puppet Master server
      * `sudo apt-get -y install puppetmaster`
      * `sudo service puppetmaster status`

   - Hiera will be automatically installed as puppet dependence

2. Configure the Puppet Master

   Download all the configuration files in the config dir on this repo into /etc/puppet dir
   on your puppet master host. You don't need to modify them.

      * `sudo wget -O /etc/puppet/autosign.conf http://goo.gl/IyLnsw`

      * `sudo wget -O /etc/puppet/hiera.yaml http://goo.gl/mQtMzx`
     
      * `sudo wget -O /etc/puppet/puppet.conf http://goo.gl/c8WUiH` 

    Create some directories for future use
      *  `sudo mkdir -p /etc/puppet/environments/production/hieradata/nodes`
      *  `sudo mkdir -p /etc/puppet/environments/production/manifests/nodes`

   Start the Puppet Master
      *  `sudo service puppetmaster restart`

   Test the Puppet Master
      *  `sudo service puppetmaster status`
      *  `sudo telnet localhost 8140`

4. Issue the following command, is it correct ?
      * `date`

3. Test Puppet Master[PM] and Agent[PA] communication

   - PM: Install the ntp module
      * `sudo puppet module install puppetlabs-ntp`
      * `sudo puppet module install saz-timezone`

   - PM: deploy a default ntp configuration
      * `sudo /etc/puppet/environments/production`
      * `sudo wget -O hieradata/common.yaml http://goo.gl/MBVxRw`
      * `sudo wget -O manifests/site.pp http://goo.gl/IAi1QD` 

   - PA: execute the puppet agent
      * `sudo puppet agent --server puppetmaster.school.cloud.ba.infn.it --onetime --no-daemonize --verbose --environment production`

   - issue the date command again, does it work ?
      * `date`
