Instantiate the resource for this activity

a. Login to the OpenStack Horizon dashboard

* `http://212.189.205.200/horizon/`
* `username: admin_group_< your group >`
* `password: < your password >`

b. Instantiate one VM using the flavour _m1.medium_ and the image _ubuntu_
* VM name MUST BE stack-controller
* VM must have two nics, the private network must be the first nic
* Follow the teacher's suggestions

d. In the Post-creation-> Script Data add the following script
* Follow the teacher's suggestions

* `#!/bin/bash`
* `wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb`
* `sudo dpkg -i puppetlabs-release-trusty.deb`
* `sudo apt-get update`
* `sudo apt-get -y install puppet`
* `echo "< PUT HERE PUPPET MASTER IP > puppetmaster.school.cloud.ba.infn.it	puppetmaster" >> /etc/hosts`
* `sudo puppet agent --server puppetmaster.school.cloud.ba.infn.it --onetime --no-daemonize --verbose --environment production`

e. Once the VM is up, login into it via ssh

d. enable the second nic
* `sudo su -`
* `cp /etc/network/interfaces.d/eth0.cfg  /etc/network/interfaces.d/eth1.cfg`
* `vim /etc/network/interfaces.d/eth1.cfg`
* `/etc/init.d/networking restart`
* `ifup eth1`

f. forward the packet to the right way
* `echo "1 admin" >> /etc/iproute2/rt_tables`
* `ip route add 90.147.169.0/24 dev eth1 src PUBLIC-IP-ADDRESS table admin`
* `ip route add default via 90.147.169.1 dev eth1 table admin`
* `ip rule add from PUBLIC-IP-ADDRESS/32 table admin`
* `ip rule add to PUBLIC-IP-ADDRESS/32 table admin`

---