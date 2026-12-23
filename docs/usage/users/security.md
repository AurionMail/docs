---
title: "Security & Account Recovery"
description: "Understand how AurionMail protects your data and how to place your account on hold."
weight: 90
draft: false
tags:
- usage
- security
---

# First-time setup
When logging in for the first time, depending on your administrator's settings, your encryption keys will either be generated automatically, or you will be prompted to go to **Settings -> Plugins -> Aurion PGP** to complete a quick onboarding process to generate or import your keys.

# Data Security & Storage

## What is stored on our servers
We store your password-encrypted keys, along with your encrypted documents, emails, and calendar events. Without your password, we cannot access this data, even if you lose it. If you forget your password, the only option for administrators is to reset your account, which will result in the permanent loss of your data.

## What is stored on your device
We store your encrypted keys locally, and CryptPad may cache some of your documents. All of this local data is deleted as soon as you log out.

!!! warning "Storing your decryption passphrase"
    In **Settings -> Plugins**, if you enable persistent passphrase storage, the key used to decrypt your private keys is also saved on your device. While this is convenient because it unlocks your data without asking for your password every time, anyone with physical access to your device could extract your unencrypted keys.

# Account on Hold
This feature allows you to authorize trusted colleagues to temporarily lock your account in case of an emergency (for example, if you believe your password is compromised or your device is stolen).

## How to configure it
Go to **Settings -> Plugins -> Aurion PGP** to designate trusted users within your organization. These users can place your account on hold if needed, **but they cannot unlock it or access any of your data**.

<img src="../../assets/images/plugin/hold.png" alt="Login" />

## What happens when your account is on hold
When your account is on hold, the server completely stops serving your data, even if someone logs in with the correct password:

- New login attempts are blocked, even with a valid password.
- Active mail client sessions (JMAP) are immediately disconnected.
- Encrypted CryptPad files are no longer served. Any documents you previously shared with others become temporarily unavailable to everyone.

## Threat model: What an attacker can access during a hold
- **If an attacker only has your password:** They cannot access anything.
- **If an attacker has your password AND physical access to an active session on your device:**
    -  They can extract your unencrypted keys, but they still cannot fetch your emails or calendar events from the server.
    -  They can access documents cached locally by CryptPad (specifically, files you uploaded from or downloaded to that specific device). All other documents remain inaccessible.

## How to unlock your account
The trusted users who can lock your account can also generate an **Unlock Code** for you. To restore your account:

1. Log in using your current password and the **Unlock Code**. *(Note: At this stage, your shared CryptPad documents become accessible again, and your encrypted emails/events become accessible to any active session).*
2. Immediately change your account password to complete the recovery process.
3. Once your password is updated, you can log in normally without the Unlock Code. Your account is now fully restored.