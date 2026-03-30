# Ubuntu 22.04 Puppet Master Configuration

## Step 0: Requirements

Make sure that on your /etc/hosts file, the "localhost" name is on the line that has 127.0.0.1 on the left and not on the line that has ::1.

## Step 1: Install puppet

Firstly run `sudo su -` to be root and then customize the following script and execute it

```bash
#!/bin/bash

set -e # abort on first error
set -x # print commands

MYDOMAIN=example.com # FIXME: please edit
MYHOSTNAME=puppet-test # FIXME: please edit
MYFQDN=$MYHOSTNAME.$MYDOMAIN

hostnamectl set-hostname $MYFQDN
sed -i "s|^127.0.0.1.*|127.0.0.1 $MYFQDN $MYHOSTNAME |" /etc/hosts

curl -sO 'https://apt.puppetlabs.com/puppet5-release-bionic.deb' && dpkg -i puppet5-release-bionic.deb
apt-get -qq update && apt-get -qq install puppetserver && rm -f puppet5-release-bionic.deb

# fix sudoers path
perl -pi -e 's/^(Defaults\s*secure_path\s?=\s?\"?[^\"\n]*)(\"?)$/$1:\/opt\/puppetlabs\/bin$2/' /etc/sudoers

# fix puppet.conf for postfix_smtp_node, appends main config
grep '\[main\]' /etc/puppetlabs/puppet/puppet.conf || echo -e "[main]\ndns_alt_names = $MYHOSTNAME,$MYFQDN\ncertname = $MYHOSTNAME\nserver = $MYFQDN" | sudo tee -a /etc/puppetlabs/puppet/puppet.conf

# install iptables-persistent
apt-get -qq install iptables-persistent    # If a GUI prompt shows up asking to set up some configurations, simply choose <NO>.

# The versions provided here are specific for compatibility with our code
/opt/puppetlabs/bin/puppet module install puppetlabs-stdlib --version 4.25.1
/opt/puppetlabs/bin/puppet module install puppetlabs-concat --version 4.2.1
/opt/puppetlabs/bin/puppet module install puppetlabs-apt --version 7.7.1
/opt/puppetlabs/bin/puppet module install saz-ssh --version 4.0.0
/opt/puppetlabs/bin/puppet module install saz-sudo --version=8.0
/opt/puppetlabs/bin/puppet module install puppetlabs-firewall --version 1.9.0
/opt/puppetlabs/bin/puppet module install puppet-nginx --version 0.15.0
/opt/puppetlabs/bin/puppet module install puppet-openvpn --version 8.3.0
/opt/puppetlabs/bin/puppet module install puppet-network --version 0.10.1
/opt/puppetlabs/bin/puppet module install puppetlabs-mysql --version 10.5.0
/opt/puppetlabs/bin/puppet module install puppet-letsencrypt --version 9.2.0
/opt/puppetlabs/bin/puppet module install puppetlabs-vcsrepo --version 3.2.1

# install modules, check current master for modules and versions. The versions provided here are the latest supported by Puppet 5
/opt/puppetlabs/bin/puppet module install puppetlabs-ntp --version 8.5.0
/opt/puppetlabs/bin/puppet module install puppet-rabbitmq --version 11.1.0
/opt/puppetlabs/bin/puppet module install thias-sysctl --version 1.0.7
/opt/puppetlabs/bin/puppet module install puppet-chrony --version 1.0.0
/opt/puppetlabs/bin/puppet module install puppetlabs-docker --version 3.14.0
/opt/puppetlabs/bin/puppet module install puppetlabs-postgresql --version 6.10.2

# this module uses the latest version available at 05/2025
/opt/puppetlabs/bin/puppet module install npwalker-recursive_file_permissions --version 0.6.2
```

If you are running on an instance with less than 3GB of RAM review the memory configuration parameters at /etc/default/puppetserver
```bash
JAVA_ARGS="-Xms512m -Xmx512m -Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger"
```

Enable and run the agent with:
```bash
/opt/puppetlabs/bin/puppet resource service puppetserver ensure=running provider=systemd
/opt/puppetlabs/bin/puppet resource service puppetserver enable=true provider=systemd
/opt/puppetlabs/bin/puppet agent -t
```

## Step 2: Add user deployment

```bash
adduser --disabled-password deployment
```
## Step 3: Initial deployment setup

The first time a deployment is done we need to move into the modules directory, clone this repository:

```bash

cd /etc/puppetlabs/code/environments/production/modules/
git clone https://github.com/ghomem/puppet_infrastructure.git
chown -R deployment:deployment puppet_infrastructure
```

and create a link pointing to it in the deployment home directory:

```bash
sudo ln -s /etc/puppetlabs/code/environments/production/modules/puppet_infrastructure /home/deployment/puppet_infrastructure
git config --global --add safe.directory /etc/puppetlabs/code/environments/production/modules/puppet_infrastructure
# Restart the puppetserver service because a new module was just added
systemctl restart puppetserver.service
```


## Step 4: Configure

Usually changes to node declarations are done by the deployment user. So at this point it would be useful to do the following:

```bash
# Change the ownership of the manifests file to deployment
chown -R deployment:deployment /etc/puppetlabs/code/environments/production/manifests
# su to the deployment to make the changes in the node declaration
su - deployment
```

If you don't need to have a git repository for your nodes, create a local nodes directory :
```bash
# Execute this as user 'deployment'
cd /etc/puppetlabs/code/environments/production/manifests
mkdir nodes
cd nodes
mkdir passwd
```
Alternatively, clone your nodes repository, which should already contain a passwd directory 
```bash
# Execute this as user 'deployment'
cd /etc/puppetlabs/code/environments/production/manifests
git clone <<YOUR_REMOTE_REPO_URL>> nodes
cd nodes
```

For convenience create a symlink to the nodes directory in deployment's home directory
```bash
ln -s /etc/puppetlabs/code/environments/production/manifests/nodes /home/deployment/nodes
```

### Node Declaration
/etc/puppetlabs/code/environments/production/manifests/nodes/puppet.pp
```puppet
node 'puppet' {

  include puppet_infrastructure::node_base
  include puppet_infrastructure::puppet_reports_cleanup
  include puppet_infrastructure::hashman_base

  # uncomment only after SSL cert and key are deployed
  #include puppet_infrastructure::hashman_web

  # uncomment only when credentials are set on common.yaml
  # email sending via external relay
  # include puppet_infrastructure::postfix_smtp_node

  # puppet specific firewall rules
  firewall { '200 accept puppet':      proto  => 'tcp', dport  => 8140,  action => 'accept', }
  firewall { '201 accept mcollective': proto  => 'tcp', dport  => 61614, action => 'accept', }
  firewall { '300 hashman HTTPS     ': proto  => 'tcp', dport  => 443,   action => 'accept', }
  firewall { '301 hashman HTTP redir': proto  => 'tcp', dport  => 80,    action => 'accept', }

  # make sure the class is present at nodes/passwd/generic.pp even if empty
  include passwd_common

  # ensure our hiera sensitive files are not world-readable
  File {'/etc/puppetlabs/code/environments/production/data/common.yaml':
    ensure => present,
    owner  => 'puppet',
    group  => 'puppet',
    mode   => 'u=rw,g=r,o=',
  }

}

```
/etc/puppetlabs/code/environments/production/manifests/nodes/passwd/generic.pp
```puppet
class passwd_common {}
```
### Main Hiera file

Logout from the deployment user shell, switching back to root, and edit this file:

/etc/puppetlabs/code/environments/production/data/common.yaml
```yaml
puppet::basedir:              '/etc/puppetlabs/'
puppet::manifdir:             "%{hiera('puppet::basedir')}/code/environments/production/manifests"
puppet::address:              'puppet.DOMAIN.COM' #FIXME: please edit
puppet::backdir:              "%{hiera('filesystem::backdir')}/puppet"
puppet::backdays:             '10'
puppet::reportdir:            '/opt/puppetlabs/server/data/puppetserver/reports'
puppet::reportdays:           7

mcollective_node::mcolibdir:  '/opt/puppetlabs/mcollective/plugins/mcollective/'
mcollective_node::mcomaster:  "%{hiera('puppet::address')}"
mcollective_node::mcoport:    '61614'
mcollective_node::mcouser:    'mcollective'
mcollective_node::mcopass:    'ONESECRETPASSWORD' #FIXME: please edit

hashman::bindir:              "%{hiera('filesystem::localdir')}/hashman"
hashman::logdir:              '/var/log/hashman'
hashman::sslprefix:           'XXX.DOMAIN.TLD' #FIXME: please edit
hashman::dbdir:               "%{hiera('puppet::manifdir')}/01_hashman/"
hashman::company:             'My Company'
hashman::address:             "%{hiera('puppet::address')}"
hashman::mailfrom:            'Hashman My Company <hashman@mycompany.com>'
hashman::team:                "[ 'name01@mycompany.com' , 'name01@mycompany.com' ]"
hashman::customname:          'Hashman'
hashman::testenv:             'False'
hashman::companywebsite:      'https://mycompany.com'
# These variables are optional. If not provided the default hashman logos will be used
hashman::companylogo:         '/path/to/logo.png'
hashman::companylogomail:     '/path/to/logo-email.png'

db::organization:             "%{hiera('hashman::company')}"
db::cname:                    'example.com'
db::email:                    'user@example.com'

ntp::servers:
  - 'pt.pool.ntp.org' #FIXME: please edit

# edit these lines if needed
firewall::whitelist:
  - '127.0.0.1' # we need to put at least one IP here
# - 'x.x.x.x'
# - 'y.y.y.y'
# - 'z.z.z.z'

postfix_smtp_node::relayhost: 'mailserver.mycompany.com' #FIXME: please edit
postfix_smtp_node::relayport: '587'
postfix_smtp_node::myorigin:  'mycompany.com' #FIXME: please edit

filesystem::localdir:         '/opt/puppet-infrastructure'
filesystem::bindir:           "%{hiera('filesystem::localdir')}/bin"
filesystem::etcdir:           "%{hiera('filesystem::localdir')}/etc"
filesystem::backdir:          "%{hiera('filesystem::localdir')}/backup"
filesystem::pkgsdir:          "%{hiera('filesystem::localdir')}/pkgsdir"
filesystem::restricted_group_ubuntu: 'sudo'
filesystem::restricted_group_rhel: 'wheel'
filesystem::restricted_mode:  '0750'
filesystem::restricted_cmds:
  - /bin/nc
  - /bin/netstat
  - /usr/bin/wget
  - /usr/bin/curl
  - /usr/bin/lynx
  - /usr/bin/traceroute
  - /usr/bin/telnet
  - /usr/bin/ftp
  - /usr/bin/sftp
  - /usr/bin/scp
  - /usr/bin/make
  - /usr/bin/pip
  - /usr/bin/ssh
  - /usr/bin/gcc-4.8 #FIXME: please edit this to cover the actual versions of gcc

### Required hiera configuration for timezone_syslog ###
rsyslog::purge_config_files: false
rsyslog::override_default_config: false
rsyslog::target_file: '00_rsyslog.conf'
rsyslog::server::global_config:
  ActionFileDefaultTemplate:
    value: 'RSYSLOG_FileFormat'
    type: legacy

# override stuff per node, credentials are centralized here as these file perms are controlled
sysmon::filesystem::restricted_group: 'root'
sysmon::filesystem::restricted_mode:  '0755'
# Note: Please replace <master-hostname> with the hostname of your puppet master
master-hostname::postfix_smtp_node::relayuser: 'puppet-staging' # This is necessary for hashman to send mails
master-hostname::postfix_smtp_node::relaypass: 'SOSECRET' # This is necessary for hashman to send mails

# added to fix is_puppet_base issue #75 (i.e. prevent replacement of sudoers and purge of sudoers.d)
sudo::config_file_replace: false
sudo::purge: false

# OpenVPN compatibility with Ubuntu 22.04
openvpn::server_directory: '/etc/openvpn/server'

```

Apply changes:
```bash
sudo puppet agent -t
```

### Step 4.1: Add user with Hashman - CLI Only (no mail notifications needed)

```bash
# step 1 add your own user from a temporary sudoer/root account
sudo /opt/puppet-infrastructure/bin/pp_auth.sh useradd "testuser" "testemail@example.com" "Test User" "Test Company" SILENT

# step 2 add user pubkey
sudo /opt/puppet-infrastructure/bin/pp_auth.sh setpubkey "testuser" "MIDDLE_PART_OF_THE_PUBLIC_KEY"

# step 3 unlock user
sudo /opt/puppet-infrastructure/bin/pp_auth.sh unlock "testuser" "Create Test User"

# step 4 change password - please use letters, symbols and numbers
sudo /opt/puppet-infrastructure/bin/pp_auth.sh setpwint "testuser"
```
Please refer to:

* [User management with hashman](https://github.com/ghomem/puppet_infrastructure/wiki/User-management-with-hashman)
* [User management with hashman and encrypted homes](https://github.com/ghomem/puppet_infrastructure/wiki/User-management-with-hashman-and-encrypted-homes)

for a complete reference of hashman.

### Step 4.2: Add local classes
 /etc/puppetlabs/code/environments/production/manifests/nodes/passwd/generic.pp

```puppet
# base user definitions for all machines
class passwd_base {

  # all fields but username will be dummy if the info is not on the database

  if $facts['os']['family'] == 'Debian' {
    # be sure that default AWS user (not managed via hashman) is not usable - will get an ssh dummy key
    puppet_infrastructure::user_sudoer { 'ubuntu': myname => 'Ubuntu user locked' }
  }

}

# the devops team - all machines
class passwd_devops (
  Array $unmanaged_users = [],
  String $homemode = 'u=rwx,g=rx,o=',
) {

  # all fields but username will be dummy if the info is not on the database
  $users_sudoers_devops = {
    'testuser'   => { myname => $::testuser_cname,   myhash => $::testuser_pwd_hash,   mykey => $::testuser_ssh_key,   myhomemode => $homemode, },
    # add more devops users here 
  }

  puppet_infrastructure::users_sudoers {'devops':
    configs         => $users_sudoers_devops,
    unmanaged_users => $unmanaged_users,
  }

}

# other users we might need
class passwd_others {

}

# the users we need at every machine
class passwd_common (
  Array $unmanaged_users_devops = [],
  String $homemode_users_devops = 'u=rwx,g=rx,o=',
) {

  include passwd_base
  class {'passwd_devops': unmanaged_users => $unmanaged_users_devops, homemode => $homemode_users_devops }
  include passwd_others

}

```

### Step 4.3: Run puppet and connect by SSH into the master with your user

Apply puppet:
```bash
sudo puppet agent -t
```

Ssh into the master with your new user:
```bash
ssh user@MYHOSTNAME
```

## Step 5: Configure Puppet file server

Create /etc/puppetlabs/puppet/fileserver.conf with the following contents:

```
[extra_files]
    path /etc/puppetlabs/puppet/extra_files
    allow *
```

Then create the following directories:
```bash
sudo mkdir /etc/puppetlabs/puppet/extra_files
sudo mkdir /etc/puppetlabs/puppet/extra_files/ssl
sudo chown -R puppet:puppet /etc/puppetlabs/puppet/extra_files
```

## Step 6: Configure Strict Variables

This is an optional but recommended step. Strict variable checking forces an error in every place where an uninitialized variable is used. This prevent logical errors in general and in particular security errors.

Edit /etc/puppetlabs/puppet/puppet.conf and add this line under the `[main]` section:

```
strict_variables = true
```

Restart the puppet server:

```bash
sudo systemctl restart puppetserver.service
```

## Further Steps

### Node Configuration

After all the previous steps, you can now do the usual [node configurations](https://github.com/ghomem/puppet_infrastructure/wiki/Node-Configuration) for your node machines.