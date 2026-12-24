---
title: "Upgrade Aurion"
description: "How to upgrade aurion"
weight: 15
draft: false
tags:
  - deployment
---

# Aurion Upgrade guide
## 2.2.0 to 2.3.0
### Orchestra 
- Get the latest version of the binary
- Remove `.core_api_migrated`
- Relauch binary
- Build the latest version of Bulwark Aurion Plugin and upload it in webmail admin console.
### Docker
- Get the latest version of the binary
- Go to your container and remove `.core_api_migrated` at root
- Relauch binary
- Build the latest version of Bulwark Aurion Plugin and upload it in webmail admin console.
## 2.1.0 to 2.2.0
### Orchestra 
- You need to upgrade stalwart to use Aurionmail 2.2.0. After upgrading stalwart, you must go to directory settings and edit the following setting : ` Introspection Authentication Method : No authentication`. Indeed, with this new version, another method is seleced by default.
- Add `Held` Role in Stalwart as described in [./stalwart](./stalwart)
- Add `admin.DOMAIN_REPLACE_ME` to your DNS zone and to `server_name` of your nginx file. You will need to generate a new certificate with this new domain.
- Get the latest version of the binary
- Remove `.core_api_migrated`
- Relauch binary
- Build the latest version of Bulwark Aurion Plugin and upload it in webmail admin console.
### Docker
- You need to upgrade stalwart to use Aurionmail 2.2.0. After upgrading stalwart, you must go to directory settings and edit the following setting : ` Introspection Authentication Method : No authentication`. Indeed, with this new version, another method is seleced by default.
- Add `Held` Role in Stalwart as described in [./stalwart](./stalwart)
- Add `admin.DOMAIN_REPLACE_ME` to your DNS zone and to `server_name` of your nginx file. You will need to generate a new certificate with this new domain.
- Get the latest version of the binary
- Go to your container and remove `.core_api_migrated` at root
- Relauch binary
- Build the latest version of Bulwark Aurion Plugin and upload it in webmail admin console.