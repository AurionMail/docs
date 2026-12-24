---
title: "Stalwart Configuration"
description: "How to configure your mail server"
weight: 30
draft: false
tags:
 - deployment
 - stalwart
 - SSO
---
# Stalwart Install and Configuration
## Installation
- Run the [Installation Script](https://stalw.art/docs/install/platform/linux/) provided by Stalwart and follow the standard configuration.
- add the webserver conf file, add https and enable it : [apache](../../examples/apache/mail.conf) or [nginx](../../examples/nginx/mail.domain)

Warning : We will soon enable the OIDC provider in stalwart. As a result, we won't be able to connect to admin account in admin webUI. So, you need to add the env variable `STALWART_RECOVERY_ADMIN=admin:STALWART_ADMIN_PASSWORD`. Of course, use a real password to replace `STALWART_ADMIN_PASSWORD`.

- sudo nano /etc/stalwart/stalwart.env

- Now, go to admin/Settings/x:Http/HttpSecurity/singleton and check permissve CORS to allow bulkwark to connect.

## Creating the Stalwart token
This is only mandatory if you want to use the admin panel. The user must have the Admin or System Administrator role. Ususally, this should be created with the Stalwart admin webUI. However, if the external directory is already enabled for auth, this is impossible to create it in the webUI. Two solutions :
### Create the API token before connecting the OIDC directory
Just go to users-> your user-> Authentication-> API token. You will have to create a password for this user if it is not created.
### Manually creating the token
Connect to the webUI and with your navigator console, get the user ID and the current Token.
Then, send a POST with this body : 
```json
{
  "using": [
    "urn:ietf:params:jmap:core",
    "urn:stalwart:jmap"
  ],
  "methodCalls": [
    [
      "x:ApiKey/set",
      {
        "accountId": "YOUR ACCOUNT ID, ussualy b if you use the first admin user",
        "create": {
          "new-key": {
            "description": "User API key",
            "permissions": {
              "@type": "Inherit"
            }
          }
        }
      },
      "0"
    ]
  ]
}
```
## Held Role
You must create a new role named "Held". This is used to put on hold an account and preventing it to access data.

- Go to https://mail.DOMAIN/admin/Management/x:Role/new
- Put `Held` in role description
- Enabled permissions : nothing
- Extends Role : nothing
- Disabled permissions : `Sign in to server` + All JMAP permissions, i.e. 

- `Sign in to the server`
- `JMAP: Retrieve push subscription details`
- `JMAP: Create new push subscriptions`
- `JMAP: Modify existing push subscriptions`
- `JMAP: Retrieve mailbox details and properties`
- `JMAP: Remove push subscriptions`
- `JMAP: Track changes to mailboxes since a given state`
- `JMAP: Search for mailboxes matching criteria`
- `JMAP: Track changes to mailbox query results`
- `JMAP: Create new mailboxes`
- `JMAP: Modify existing mailboxes`
- `JMAP: Remove mailboxes`
- `JMAP: Retrieve email thread details`
- `JMAP: Track changes to threads since a given state`
- `JMAP: Track changes to emails since a given state`
- `JMAP: Retrieve email details and properties`
- `JMAP: Search for emails matching criteria`
- `JMAP: Track changes to email query results`
- `JMAP: Create new emails`
- `JMAP: Modify existing emails`
- `JMAP: Remove emails`
- `JMAP: Copy emails to another account`
- `JMAP: Import emails from blob data`
- `JMAP: Parse raw email data without storing`
- `JMAP: Retrieve search result snippets for emails`
- `JMAP: Track changes to identities since a given state`
- `JMAP: Retrieve sender identity details`
- `JMAP: Modify existing sender identities`
- `JMAP: Create new sender identities`
- `JMAP: Search for email submissions matching criteria`
- `JMAP: Track changes to email submissions since a given state`
- `JMAP: Retrieve email submission details`
- `JMAP: Remove sender identitiesSettings: Update jmap settingsSettings: Get jmap settings`
- `JMAP: Read and modify private object metadata`
- `JMAP: Modify shared object metadata`
- `JMAP: Read shared object metadata`
- `JMAP: Echo back input data for testing`
- `JMAP: Remove participant identities`
- `JMAP: Modify existing participant identities`
- `JMAP: Create new participant identities`
- `JMAP: Track changes to participant identities since a given state`
- `JMAP: Retrieve participant identity details`
- `JMAP: Remove calendar event notifications`
- `JMAP: Modify existing calendar event notifications`
- `JMAP: Create new calendar event notifications`
- `JMAP: Track changes to calendar event notification query results`
- `JMAP: Search for calendar event notifications matching criteria`
- `JMAP: Track changes to calendar event notifications since a given state`
- `JMAP: Retrieve calendar event notification details`
- `JMAP: Parse raw calendar event data without storing`
- `JMAP: Remove calendar events`
- `JMAP: Copy calendar events to another account`
- `JMAP: Modify existing calendar events`
- `JMAP: Create new calendar events`
- `JMAP: Track changes to calendar event query results`
- `JMAP: Search for calendar events matching criteria`
- `JMAP: Track changes to calendar events since a given state`
- `JMAP: Retrieve calendar event details`
- `JMAP: Remove calendars`
- `JMAP: Modify existing calendars`
- `JMAP: Create new calendars`
- `JMAP: Track changes to calendars since a given state`
- `JMAP: Retrieve calendar details and properties`
- `JMAP: Remove share notifications`
- `JMAP: Modify existing share notifications`
- `JMAP: Create new share notifications`
- `JMAP: Track changes to share notification query results`
- `JMAP: Search for share notifications matching criteria`
- `JMAP: Track changes to share notifications since a given state`
- `JMAP: Retrieve share notification details`
- `JMAP: Copy file nodes to another account`
- `JMAP: Remove file nodes`
- `JMAP: Modify existing file nodes`
- `JMAP: Create new file nodes`
- `JMAP: Track changes to file node query results`
- `JMAP: Search for file nodes matching criteria`
- `JMAP: Track changes to file nodes since a given state`
- `JMAP: Retrieve file node details and properties`
- `JMAP: Parse raw contact card data without storing`
- `JMAP: Copy contact cards to another account`
- `JMAP: Remove contact cards`
- `JMAP: Search for contact cards matching criteria`
- `JMAP: Track changes to contact card query results`
- `JMAP: Create new contact cards`
- `JMAP: Modify existing contact cards`
- `JMAP: Track changes to contact cards since a given state`
- `JMAP: Retrieve contact card details`
- `JMAP: Remove address books`
- `JMAP: Modify existing address books`
- `JMAP: Create new address books`
- `JMAP: Track changes to address books since a given state`
- `JMAP: Retrieve address book details and properties`
- `JMAP: Upload new blob data`
- `JMAP: Look up blob usage across data types`
- `JMAP: Copy blobs to another account`
- `JMAP: Download blob data`
- `JMAP: Track changes to quota query results`
- `JMAP: Search for quotas matching criteria`
- `JMAP: Track changes to quotas since a given state`
- `JMAP: Retrieve quota usage and limits`
- `JMAP: Query availability information for principals`
- `JMAP: Track changes to principal query results`
- `JMAP: Track changes to principals since a given state`
- `JMAP: Search for principals matching criteria`
- `JMAP: Retrieve principal details and properties`
- `JMAP: Remove Sieve filter scripts`
- `JMAP: Modify existing Sieve filter scripts`
- `JMAP: Create new Sieve filter scripts`
- `JMAP: Validate a Sieve script without storing`
- `JMAP: Search for Sieve scripts matching criteria`
- `JMAP: Retrieve Sieve filter script details`
- `JMAP: Remove vacation response settings`
- `JMAP: Modify vacation response settings`
- `JMAP: Create vacation response settings`
- `JMAP: Retrieve vacation response configuration`
- `JMAP: Remove email submissions`
- `JMAP: Modify existing email submissions`
- `JMAP: Create new email submissions for sending`
- `JMAP: Track changes to email submission query results`
## Configuration
Navigate to webUI with your admin account, then : Authentication->Directories 

- Issuer URL : https://oauth.DOMAIN_REPLACE_ME. This is the URL of AurionMail OAuth service and not your external IdP if you have one.

- You can disable Opaque JWT validation

- Required Audience : null

- Required Scopes : null

- Username Claim : email

- Name Claim : name 

- Groups Claim : groups

- Tokens without scope : all

- Allow ID Token claim : true

- Skip Audience validation : true

- Introspection Authentication Method : No authentication

- Don't forget to add your domain to username domain.

Navigate to Authentication-> General: Select your created directory as the primary authentication directory

At this point, you won't be able to login to webUI with basic credentials because the webUI doesn't support OIDC. But this not an issue because you have set at the begining the admin password in the env.