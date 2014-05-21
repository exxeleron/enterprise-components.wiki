In order to generate a new encrypted password for a user, please run `admin.genPass` interactive
service:

```
$ yak console admin.genPass
Please enter new password: USERINPUT
Please re-enter new password: USERINPUT
Your new password is: 0x6160e6574666
```

New password (`0x6160e6574666`) should be later placed in `access.cfg` file.

Next: [Configuring users and/or groups](../wiki/Configuring-users-and-or-groups)
