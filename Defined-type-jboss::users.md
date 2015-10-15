## The `jboss::user` defined type

Use this defined type to add and remove JBoss management and application users, manage their passwords and roles.

```puppet
jboss::user { 'admin':
  ensure   => 'present',
  realm    => 'ManagementRealm',
  password => 'seCret1!',
}
```

**Parameters of `jboss::user`:**

#### `password` parameter

**Required parameter.** This is password that will be used for user.

#### `ensure` parameter

Standard ensure parameter. Can be either `present` or `absent`.

#### `user` parameter

This is the namevar. Name of user to manage.

#### `realm` parameter

This is by default equal to `ManagementRealm`. It can be equal also to `ApplicationRealm`.

#### `roles` parameter

This is by default equal to `undef`. You can pass a list of roles in form of string delimited by `,` sign.