# Account Creation (P6)
## Context
Account creation always happens from the SSO App. An account is created either from the `init` page or from the `register` page.
## Modules involved
- `init`/`register` page of SSO
- Core API
## States
### Not connected
1. The user creates the account. The server verifies whether they are authorized by checking LDAP credentials or the validation chain.
2. The OPAQUE protocol is used to register the user's OPAQUE record without sending the passphrase to the server.
3. A recovery key `R` is generated from random bytes.
4. 15 words are randomly generated from the BIP39 wordlist. These words are used to generate an encryption key `W`.
5. An encryption key `P` is generated using an Argon2id hash of password and a random salt.
6. `P` encrypts `R`, and the result is sent to the server.
7. `W` encrypts `R`, and the result is sent to the server.