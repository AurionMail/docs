---
title: "Data Recovery"
description: "Learn how to recover your data if you lose your password."
weight: 100
draft: false
tags:
  - usage
  - security
---

# Aurion Recovery

Because your data is end-to-end encrypted, no one can recover it if you lose your password,not even your administrators. However, there are two ways to regain access to your account:

## Recovery Phrase (15-Word Kit)

When you created your account, you were prompted to download or copy a 15-word recovery phrase. You can use these words to reset your password and decrypt your data:

1. Go to the **login screen**.
2. Click **Can't access your account? -> Words Kit**.
3. Enter your 15 words in the exact order.
4. Choose a new password.

!!! warning "Security note"
    Store your 15 words in a safe place (e.g., a password manager or printed offline). Anyone with this phrase can access your encrypted data, even if your account is on hold.

An example of PDF is available [here](../../assets/pdf/recovery_sample.pdf).

## Trusted User

<img src="../../assets/images/plugin/recovery.png" alt="Login" />

In your account settings, you can designate a **trusted user** to recover your account on your behalf. This person must belong to your organization and have an active account on your Aurionmail instance.

1. The trusted user goes to the **login screen**, clicks **Can't access your account?** -> **User**, enters their own credentials and the new password.
2. Their recovery request is registered, starting a **7-day waiting period**.
   * *If you regain access during this period:* You can cancel the request in **Settings -> Logs**.
   * *In case of emergency:* The trusted user can ask an administrator to shorten the delay.
3. Once the delay expires (and if the request wasn't canceled), the trusted user repeats **step 1** to gain access to your account and help you recover your data.

## Logging
Accessing an account throught a recovery method always add an entry to the logroll.

<img src="../../assets/images/plugin/logs.png" alt="Login" />