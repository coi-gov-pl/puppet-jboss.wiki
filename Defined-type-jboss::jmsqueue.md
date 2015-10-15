## The `jboss::jmsqueue` defined type

Use this defined type to add and remove JBoss JMS Queues.

```puppet
jboss::jmsqueue { 'app-mails':
  ensure  => 'present',
  durable => true,
  entries => [
    'queue/app-mails',
    'java:jboss/exported/jms/queue/app-mails',
  ],
}
```

**Parameters for `jboss::jmsqueue`:**

This type uses [JBoss module standard metaparameters](https://github.com/coi-gov-pl/puppet-jboss/wiki/JBoss-module-standard-metaparameters)

#### `entries` parameter

A list of JNDI entries for JBoss JMS Queue. You can specify any number of entries from which your queue will be visible inside your application.

#### `ensure` parameter

Standard ensure parameter. Can be either `present` or `absent`.

#### `durable` parameter

This parameter indicate that given JMS queue should be durable or not. By default this is equal to `false`.