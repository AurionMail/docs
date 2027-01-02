<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AurionMail/.github/main/assets/logo_dark.png" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AurionMail/.github/main/assets/logo_light.png" />
  <img src="https://raw.githubusercontent.com/AurionMail/.github/main/assets/logo_dark.png" alt="Aurion" width="300" />
</picture>

<br/>
<br/>
</div>
The AurionMail Suite is a free and open-source end-to-end encrypted productivity suite.

**TL;DR:** AurionMail Suite try to deliver a Proton-like user experience by combining proven technologies such as CryptPad, Bulwark Webmail, Stalwart Mail Server, Ory Hydra, and OpenPGP.

## The Problem
CryptPad is a powerful collaborative suite, but email falls outside its core scope. Consequently, using encrypted documents alongside encrypted emails traditionally requires managing two separate accounts and passwords.

AurionMail acts as the orchestrator linking CryptPad and a JMAP-based email service into a single, unified workflow.

## What does this mean for the user?
Users only need to remember **one single password** to encrypt and decrypt both their emails and CryptPad documents. You enter it once per session to access CryptPad, the webmail, or both.

Additionally, we refreshed CryptPad's UI to provide a modern, cohesive look and feel across the suite.

## Video Demo
Demonstrate the Single login to access Mail encryption and Cryptpad documents + the new Cryptpad UI
![Demo Video](./docs/assets/images/demo.gif)

Demonstrate the new "Share from Cryptpad" Feature
![Demo Video](./docs/assets/images/demo2.gif)
## Why AurionMail Suite?

Existing privacy solutions usually force a compromise between **user experience**, **self-hosting control**, and **open standards**. 

Commercial suites offer a seamless single-password workflow, but their backends remain closed-source. On the other hand, self-hosted alternatives often fragment the user experience, requiring users to manage separate accounts and passwords for email and document collaboration.

AurionMail Suite bridges this gap by delivering the smooth Zero-Knowledge experience of commercial platforms on top of a 100% open-source, standards-compliant, self-hosted stack.

| Feature | Proton Suite | Nextcloud + Mail | Standard CryptPad | **AurionMail Suite** |
| --- | --- | --- | --- | --- |
| **100% Open Source & Self-Hosted** | ❌ *(Proprietary backend)* | 🟢 Yes | 🟢 Yes | 🟢 **Yes** |
| **E2EE Email, Documents, Calendars** | 🟢 Yes | 🟡 *(Complex / Plugin-based)* | ❌ *(Docs-only account scope)* | 🟢 **Yes** |
| **Unified Identity & Encryption (1 Password)** | 🟢 Yes | ❌ *(Manual PGP)* | ❌ *(Docs-only account scope)* | 🟢 **Yes** |
| **Open Standards (OpenPGP, JMAP)** | 🟡 *(OpenPGP supported, limited key discovery)* | 🟢 Yes | ❌ *(Docs-only account scope)* | 🟢 **Yes** |

#### vs. Standard CryptPad
CryptPad excels at secure document collaboration but lacks email. AurionMail extends CryptPad with a fully integrated, E2EE JMAP email client, sharing the same single Zero-Knowledge password so users don't have to manage two isolated systems.

#### vs. Nextcloud + Mail
Nextcloud Mail is a standard IMAP client that relies on browser extensions (like Mailvelope) and manual PGP key management for end-to-end encryption. AurionMail delivers seamless, out-of-the-box Zero-Knowledge encryption without complex user workflows.

#### vs. Proton Suite
Proton offers a smooth single-password experience, but its backend is closed-source and locks you into their cloud. AurionMail gives you that exact same seamless user experience on a 100% open-source, self-hosted stack built on open standards.

## Features
### Currently Supported
- **Single Password Encryption:** Authenticate and encrypt all user data with one master password.
- **Single Logout:** Logging out from either Webmail or CryptPad automatically logs you out across the entire session/device.
- **Global Logout** ("Logout from all devices").
- **Password change** Change your master password without loosing your data.
- **Key Synchronization:** Seamless key syncing across authorized user devices.
- **Core Integrations:** Full feature sets inherited from underlying services ([CryptPad](https://docs.cryptpad.org/),  [Bulwark Webmail](https://github.com/bulwarkmail/webmail/) and the [PGP E2E Plugin for Bulwark](https://github.com/paulhenry46/pgp-plugin)).
- **Account install** : You can create users in LDAP with your workflow and give them a temporary password. Users then visit sso.domain/init to create their master password and activate their account.
- **Web Key Server** : Imported/Generated key in the PGP Plugin are automatically discoverable with Web Key Directory.
- **Basic Integration with external SSO with OIDC** : Let users authenticate with an external IdP supporting OIDC. Users still need a second password to encrypt their data in AurionMail.
- **Calendar Encryption** : See [this page](github.com/paulhenry46/calendar-plugin/) for details
- **Admin panel** : Admin panel to see Aurion users and manage codes to let users create new accounts
- **Self-service registering** : With a code provided by admins, anyone can create an account.
- **Emergency Account Hold:** Users can choose other account to place  their account on hold if needed, preventing access even if password is discovered. 
- **Recover account:** : If you loose your password, you can recover your account and data with the 15 words kit delivered at account creation or  by giving another user to ability to recover your account.
### Added in 2.4.0
- Cryptpad integration with webmail : add to Cryptpad on each attachment, select from Cryptpad (links or copies), Cryptpad basic UI
- When allowing to register, admin can reserve usernames to prevent users to register with some username like admin@, support@
- automatically apply disk usage quota to stalwart accounts
- Orchestra : divide workflow : with `extract`, you can just extract data and with `launch` just start aurion without extracting
### Next feature
- **Contacts Encryption**
### Roadmap / Planned Features
- **Emergency Account Destruction:** A secure URL that permanently destroys the account and its associated keys if visited.
- **Advanced Integration with external SSO** : Promote users as admin depending of their group.
- **Android  App** All in One Mail/Calendar/Contact
### Roadmap / Planned Features
- **Emergency Account Destruction:** A secure URL that permanently destroys the account and its associated keys if visited.
- **Contacts Encryption**
- **Advanced Integration with external SSO** : Promote users as admin depending of their group.

## Screenshots

<table>
<tr>
<td width="50%"><img src="./docs/assets/images/login.png" alt="Login" /></td>
<td width="50%"><img src="./docs/assets/images/logout.png" alt="Logout" /></td>
</tr>
<tr>
<td><sub><b>Login</b> – Login page.</sub></td>
<td><sub><b>Logout</b> – Logout page.</sub></td>
</tr>
<tr>
<td><img src="./docs/assets/images/keys.png" alt="Keys" /></td>
<td><img src="./docs/assets/images/mails.png" alt="Mails" /></td>
</tr>
<tr>
<td><sub><b>Bulwark's Aurion Plugin</b> – Manage keys, change password, with the Aurion Plugin.</sub></td>
<td><sub><b>Email Encryption</b> – Send encryptped emails to your contacts.</sub></td>
</tr>
<tr>
<td><img src="./docs/assets/images/cryptpad.png" alt="Light mode" /></td>
<td><img src="./docs/assets/images/settings.png" alt="Settings" /></td>
</tr>
<tr>
<td><sub><b>Cryptpad Drive</b> – Cryptpad is integrated with a refreshed and modern UI</sub></td>
<td><sub><b>Cryptpad Settings</b> – You can still edit your cryptpad settings.</sub></td>
</tr>
<tr>
<td width="50%"><img src="./docs/assets/images/share.png" alt="Login" /></td>
<td width="50%"><img src="./docs/assets/images/cryptpad_plugin.png" alt="Login" /></td>
</tr>
<tr>
<td><sub><b>Share</b> – from  Cryptpad.</sub></td>
<td><sub><b>Access cryptpad</b> – from  webmail.</sub></td>
</tr>
</table>

## Architecture Overview
Here is how the components fit together. Items highlighted in **bold** are built by the Aurion team:

- LDAP: User management (Identity Source of Truth).
- Ory Hydra: SSO OAuth2/OIDC backend handling authorization flows.
- **SSO Web App:** Frontend for OPAQUE authentication and Zero-Knowledge key derivation.
- Stalwart Server: High-performance JMAP mail server backend.
- Bulwark Webmail: Webmail frontend interface.
- **Bulwark PGP Plugin:** Extension enabling end-to-end OpenPGP mail encryption.
- **Calendar End to End Plugin:** Extension enabling calendar end-to-end encryption.
- **Core-API:** Central server managing key sync, session state, and inter-app communication.
- **Bridges:** Lightweight bridge scripts handling secure secret sharing during login/logout routines.
- **CryptPad (Customized):** Integrated with the SSO plugin, custom styling for a unified UI and integration in webmail for the "share from Cryptpad" feature.

AurionMail is a distributed suite. However, you can use [Orchestra](https://github.com/AurionMail/orchestra) to get a single binary.

We also support Docker. See [Installation Guide](./docs/getting-started/index.md) for more details.
## Repositories & Components
Explore the individual sub-modules of the project:

- [SSO App](https://github.com/aurionMail/sso)
- [Bridges](https://github.com/AurionMail/bridges/)
- [PGP Plugin](https://github.com/AurionMail/bulwark-pgp-plugin)
- [Calendar Plugin](https://github.com/paulhenry46/pgp-plugin)
- [Core API](https://github.com/AurionMail/core-api/)
- [CryptPad Customized](https://github.com/AurionMail/cryptpad_customized/)
- [Orchestra](https://github.com/AurionMail/orchestra)

## Getting Started
Are you a system administrator looking to test AurionMail? Check out the [Installation Guide](./docs/getting-started/index.md).