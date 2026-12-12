---
title: "Admin panel"
description: "How to use the admin panel"
weight: 80
draft: false
tags:
  - usage
---

# Admin panel
!!! info 
    Using the admin panel is facultative if you don't want to use the features it handles. Aurionmail will continue to work. 

<img src="../assets/images/capitol.png" alt="Capitol admin panel" />

## Availability
!!! warning "LDAP needed"
    At the moment, the admin panel is not available if you use an external directory. Indeed, the features handled are in the scope of your external IdP

The admin panel can only be accessed by used which Stalwart roles are Admin or System Administrator. If they are not, they will be redirected to webmail.
## Managing users
You can, in the user panel

- Create a new user in the LDAP directory with a temporary password. The user can just go to the init page of sso to initialise the account.
- See the user state : Created in LDAP, created in Stalwart directory, created in Cryptpad directory. Indeed, the creation in Stalwart and Cryptpad are made when the user login for the first time to the webmail and to Cryptpad. When user is not present, dot is orange, on the contrary, it is green. For Cryptpad dot, there is another state : present with a custom storage plan which produces a violet dot and indicate when hovering the plan used by the user. 
- Copy the user Cryptpad public key. This is usefull to add more storage to user or make it admin in Cryptpad.
- Change the user role in Stalwart. It allow user to be admin of Stalwart and access admin features in webmail and this admin panel.
## Self service registering
### Activate this feature
This feature must be enabled in the `.env` file of Orchestra or SSO App with `ALLOW_REGISTERING_WITH_VALIDATION_CHAIN=true`.
### Validation chains
You can enable self service registering with a validation chain, i.e. a token. With this validation chain, users can to the register page of sso to create their account themselves. The admin panel allow to

- create a validation chain, with a usage limit fixed. For privacy concerns, admin can't know which validation chain has been used to create an account. They only how many times a validation chain has been used.
- enable, disable, remove a validation chain.