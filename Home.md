Welcome to the automated-openstack-deployment wiki!
---

1. Install a Puppet Master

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

3. Install the Puppet Agent

   - Install the repo for puppet software for Ubuntu 14.04
      * `wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb`
      * `sudo dpkg -i puppetlabs-release-trusty.deb`
      * `sudo apt-get update`

   - Install the Puppet Agent
      * `sudo apt-get install puppet `

4. Test Puppet Master[PM] and Agent[PA] communication

   - PM: Install the ntp module
      * `sudo puppet module install puppetlabs-ntp`
      * `sudo puppet module install saz-timezone`

   - PM: deploy a default ntp configuration
      * `sudo cd /etc/puppet/environments/production`
      * `sudo wget -O hieradata/common.yaml http://goo.gl/MBVxRw`
      * `sudo wget -) manifests/site.pp http://goo.gl/IAi1QD` 

   - PA: execute the puppet agent
      * `sudo puppet agent --server puppetmaster.openstacklocal --onetime --no-daemonize --verbose --environment production`