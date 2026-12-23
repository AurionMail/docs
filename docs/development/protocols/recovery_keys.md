# Add a trusted user (P7)
## Context
This happen if user want to give another the ability to access its data.
## Modules involved
- Aurion PGP Plugin
- Core API
## States
### Not connected
1. The enter trusted user email and passowrd
2. Password is used to generate the `P` key
3. The recovery key R is obtained
4. R is encrypted with the trusted user PGP key, got from WKD, the result is an armored PGP message, `U`.
5. `U` is sent to servers
