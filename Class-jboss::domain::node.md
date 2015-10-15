## The `jboss::domain::node` configure class

This class will setup JBoss server to run as node of the domain. It takes two parameters: `ctrluser` and `ctrlpassword`. User name and password must be setup to JBoss controller. Easiest way to add jboss management user with `jboss::user` type.

```puppet
# same on both
$user = 'jb-user'
$passwd = 'SeC3eT!1'

# on controller
jboss::user { $user:
  ensure   => 'present',
  password => $passwd,
}

# on node
class { 'jboss::domain::node':
  ctrluser     => $user,
  ctrlpassword => $passwd,
}
```