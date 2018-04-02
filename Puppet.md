- Basically for System Administrators

Challenges of System Admins:
 - Deploying Servers with consistent base configurations
 - Remediating inconsistent configurations
 - (Continous) application deployment
 - Automation (doing everything fast)

Why not Scripts:
 - Take time (write , debug & test)
 - Scripts are procedural (focused on "how") - Complex
 - Multiple ways of doing same thing (based on individual)
 - Must be written for each Operating System

Puppet programs are Declarative vs. Procedural (scripts) - Focuses on "What" instead of "How".
Puppet abstracts Resources
 - Services, Packages, Files and Directories, Users
 - Puppet works on different Operating Systems: Linux, Windows, MacOS, Oracle Solaris, HP UX, FreeBSD
 - Alternatives: [Puppet], SaltStack Enterprise, Enterprise Chef, AnsibleWorks Ansible, CFEngine, Chef

Install Puppet master, Install & Configure puppet Agent, Puppet programs - manifests, Building & using Modules, Windows Configure Management

Puppet doesn't run in Top-Down order. It runs in its own order.

Resource Types:
 - Package Resource Type
 - File Resource Type
 - Service Resource Type

Configuration
 - Add Puppet-master IP-Address (172.31.0.201 | 172.31.0.203?) to "c:\windows\system32\drivers\etc\hosts" file
 - Agent
   - Modify puppet.conf [agent] server = puppetmsater
   - puppet agent --verbose --no-daemonize --onetime
 - Signing Agent Certificates

Puppet Manifest contains
 - Node definitions
 - Resource declarations
 - Variables
 - Classes

## Code
- Creating Nodes:
```
 node 'name' {
 }
```
- Managing Files
```
file { '/info.txt':
  ensure => 'present',
  content => inline_template("Created by Puppet at <%= Time.now %>\n"),
}
```
- Change Restoration
```
tail /var/log/messages
Output: content changed '{md5}c63164616sda846f164f96d4896' to '{md5}c541f6s564654f6464ds6f'
View: puppet filebucket -l --bucket /var/lib/puppet/clientbucket get /info.txt <c63164616sda846f164f96d4896>
Change: puppet filebucket -l --bucket /var/lib/puppet/clientbucket restore /info.txt <c63164616sda846f164f96d4896>
```
- Installing a package
```
package { 'ntp':
  ensure => 'installed',
}
```
- Constructing Service Resource Declarations
```
service { 'ntpd':
  ensure => 'running',
  enable => true,
}

-- For ubuntu- It is ntp
service { 'ntp':
  ensure => 'running',
  enable => true,
}

-- Selectors
$ntpservice = $osfamily ? {
  'redhat' => 'ntpd',
  'debian' => 'ntp',
  default => 'ntp',
}
service { $ntpservice:
  ensure => 'running',
  enable => true,
}
```

- Class - A named collection of resource declarations, variables, selectors, or any other puppet code. (not same as OOP class)
```
class temp {
  package { 'ntp':
    ensure => 'installed',
  }
}
node 'wiki' {
  class { 'temp': }
}
```
- Variables
```
class temp {
  $admintools = ['git', 'nano', 'screen']

  package { $admintools:
    ensure => 'installed',
  }
}
```
-- Uninstall - to uninstall a package
```
  ensure => 'absent'
```