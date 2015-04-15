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
      * `sudo puppet module install stephenrjohnson-puppet`

   - PM: deploy a default ntp configuration
      * `sudo cd /etc/puppet/environments/production`
      * `sudo wget -O hieradata/common.yaml http://goo.gl/MBVxRw`
      * `sudo wget -) manifests/site.pp http://goo.gl/IAi1QD` 

   - PA: execute the puppet agent
      * `sudo puppet agent --server puppetmaster.school.cloud.ba.infn.it --onetime --no-daemonize --verbose --environment production`