- Andrew Mallet
- ERB: Embedded Ruby Language (any version of puppet). Uses ruby code within tags and require basic ruby knowledge. Variables begin with @ symbol.
  - template = read a template
  - inline_template = read a string
```
$down_time = '23:00'
$motd = @(END)
Welcome to the server: <%= @facts['networking']['fqdn'] %>
The server will be shutdown today at: <%= @down_time %>
END

file { 'etc/motd'
  ensure => 'file',
  content => inline_template($motd),
}
```
- EPP: Embedded Puppet (Requires Version 4 +). Uses puppet expressions within tags and easier validation tools.
  - epp = read a template
  - inline_epp = read a string
```
$motd = @(END)
Welcome to the server: <%= $facts['networking']['fqdn'] %>
The server will be shutdown today at: <%= $down_time %>
END

file { 'etc/motd'
  ensure => 'file',
  content => inline_epp($motd, {'down_time' => '17:00' }, ),
}
```

## Working with ERB Templates
- located in the <module-name>/templates/ directory
- Create ntp.conf.erb file
```
# Managed by Puppet - do not edit
server <%= @ntp_local_server %> iburst prefer
server <%= @nto_regional_server %>
driftfile /var/lib/ntp/drift
```
- Setting variables
```
#ntp/manifests/admin_file.pp

$ntp_regional_server = $ntp_location ? {
  'london' => 'uk.pool.ntp.org',
  'paris' => 'uk.pool.ntp.org',
  'nyc' => 'uk.pool.ntp.org',
  default => 'pool.ntp.org',
}
$ntp_local_server = '192.168.0.0'

#usage
file { $title :
  content => template('ntp/ntp.conf.erb')       # assumes the template directory so no need to mention
  ...
}
```
- Admin.pp file
```
define ntp:admin_file ( $ntp_location = 'london' ) {
  $ntp_regional_server = $ntp_location ? {
  'london' => 'uk.pool.ntp.org',
  'paris' => 'uk.pool.ntp.org',
  'nyc' => 'uk.pool.ntp.org',
  default => 'pool.ntp.org',
  }
  $ntp_local_server = '192.168.0.0'

  file { $title :
    content => template('ntp/ntp.conf.erb'),      # assumes the template directory so no need to mention
    owner => 'root',
    group => 'admingroup',
    ensure => file,
  }
}

# usage
class ntp::config ( $location = 'london' ) {
  ntp::admin_file { '/etc/ntp.conf':
    ntp_location => $location,
  }
}
```