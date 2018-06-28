- Andrew Mallet (Puppet 4: Working with Modules and Classes)  

Environments -> Modules -> classes -> parameters -> Inheritance -> Custom Resources
  
## Environments & Modules
- Env: Support for Production and Development Code
- Env: puppet config print environment
- Env: Support for Isolation of Departmental Code
- Env: puppet config print environmentpath
- Env: Helps in using different versions of the module for each environment  
- Module: Can be located in either the environment directory or a common shared directory
- Create environment in /etc/puppetlabs/code/environments/dev/{modules,manifests}
- Install module as follows ```puppet module install ntp --environment dev```
- Module: To see the list ```puppet module list --environment dev```
- Puppet configuration /etc/puppetlabs/puppet/puppet.conf
- To work under a environment ```puppet config set environment dev```


## Modules
- Puppet module is simply a directory tree with specific and predictable content
- Module contains
  - Name (ntp/)
    - manifests/init.pp
    - files/
    - lib/        # can contain facts
    - facts.d/    # external facts
    - templates/  # erb (embeded ruby file) | Puppet4 -> epb  (embeded manifest file)
    - examples/
- manifest must contain a class with the same name as the module
- Modules Metadata
  - we can use ```puppet module generate skota/test``` # test = module name, skota = user name/ org name
    - this will start an interview process to collect other information i.e, version no, author etc..
  - To skip all we can use ```puppet module generate skota/test --skip-interview``` - This will use the defaults
  - stores data in metadata.json
  - This will help us in versioning our Modules
- ```tree module``` will list down the file structure

## Sub Classes
```
ntp/manifests/config.pp    # create a file name under module's manifest folder

class ntp::config {        # class name should be prefixed by base class as shown (ntp::)
}

include ntp::config                # usage 1
notify => Class['ntp::config']     # usage 2
```

## Parameterized Classes
- Examples below:
```
class test ($param = 'daily') {            # $param is a parameter and it's default value is 'daily'
  file {'temp':
    ensure => 'present',
    content => file("etc/${param}"),      # run-time error if "etc/daily" file doesn't exists
  }
}

class test (String $param = 'weekly') {     # Ensuring that only string type can be sent as $param 

# Including the class 
class { 'test': }

# Including the class - with parameter
class { 'test': 
  param => 'weekly',
} 

# using Include
include test
include ::test   # scope?

# same result
class {'test':}      # Declaring a class using Resource style
include test         # Declaring a class using Include style
include ::test
```

- Validation 
  - we can use validation functions that are provided by puppetlabs/stdlib
    - Ex: validate_re(<string_to_test>, <regular_expression>)
  - Implementation example
```
class test ($param = 'daily') {
  $allowed = [
               '^daily$',    # starts with daily ^
               '^weekly$'      # ends with weekly $
             ]

  validate_re($param, $allowed)    # will print out a message saying the allowed param (daily, weekly)

  file {'temp':
    ensure => 'present',
    content => file("etc/${param}"),      # run-time error if "etc/daily" file doesn't exists
  }
}
```
- Parser validation ```puppet parser validate file.pp```
- Inheritance
```
class ntp::config (
    $location = 'london',
    $admingroup =$ntp::params::admingroup,
    ) inherits ntp::params
{

}
class ntp::params {
  case $facts['os']['family'] {
    'RedHat': {
      $ntp_service = 'ntpd'
      $admingroup = 'wheel'
    }
    'RedHat': {
      $ntp_service = 'ntp'
      $admingroup = 'sudo'
    }
    default: {
      fail("Your ${facts['os']['family']} is not supported")
    }
  }
}
```

## Custom Resource Types
- Create a ruby file under "type" directory "myfile.rb"
```
Puppet::Type.newtype(:myfile) do
  desc "My File Type"
  ensurable
  newparam(:path, :namevar => true)  do
    desc "The file path"
  end
end
```
- Provider : Create a file under "provider/myfile" directory "posix.rb"
```
Puppet::Type.type(:myfile).provide(:posix) do
  desc "Simple File Support"
  
  def exists?
    File.exists?(@resource[:name])
  end
  
  def create
    File.open(@resource[:name], "w") { |f| f.puts "" }
  end

  def destroy
    File.unlink(@resource[:name])
  end

end

# usage
class test {
  myfile { '/etc/myfile':
    ensure => present
  }
}
```
  
- Create a file in '/manifestsadmin_file.pp'
```
define ntp::admin_file {
  include ntp::params
  $admingroup = $ntp::params::admingroup
  file { $title : 
    content => file('ntp/ntp.conf'),
    owner => root,
    group => $admingroup,
    mode => '0664',
    ensure => 'file',
    notify => Class['ntp::service'],
  }
}

#usage
class test {
  ntp::admin_file { '/etc/ntp.conf': }
}
```

- Custom Resource Types :  These are written in ruby and are used when a specific type is required but does not exist. Ths maybe because you want to control some system setting such as http proxy that is not manageable with standard types. # what has to be done. Location 'lib/puppet/type/'
- Custom Providers: These too, are written in ruby and are used to control how the resource state will be obtained. # how to achieve that. Location 'lib/puppet/provider/<typename>/'
- Defined Types: These are written in Puppet and extend existing resource types. Location 'manifests/'
