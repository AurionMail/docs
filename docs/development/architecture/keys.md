## Aurionmail Keys Derivation

```mermaid
flowchart LR
    subgraph Auth["1. Authentication & KDF"]
        Passphrase["Passphrase"] --> Argon["Argon2id (KDF)"]
        Random2["Random bytes (account creation)"] --> Salt
        Salt["Salt"] --> Argon
        Argon --> MasterSecret["Master Key"]
    end

    subgraph Recovery["2. Recovery (Escrow)"]
        Random["Random bytes (account creation)"] --> RecoveryKey["Recovery Key"]
        RecoveryKey -. "encrypted with" .-> Words["Word list"]
        RecoveryKey -. "encrypted with" .-> User1["Trusted User 1 (PGP)"]
        RecoveryKey -. "encrypted with" .-> User2["Trusted User 2 (PGP)"]
        RecoveryKey -. "encrypted with" .-> Passphrase
        RecoveryKey -. "encrypts a copy of" .-> MasterSecret
    end

    subgraph HKDF["3. Derivation (HKDF)"]
        MasterSecret --> KdfWrap["HKDF: pgp-wrapping-key"]
        MasterSecret --> KdfAes["HKDF: aes-key"]
        MasterSecret --> KdfHmac["HKDF: hmac-secret-generator"]
    end

    subgraph Usage["4. Consumers & Data"]
        KdfWrap -- "encrypts" --> PgpPriv["PGP Private Key"]
        KdfAes -- "encrypts" --> SearchIdx["Local Search Index & Preview"]
        PluginSalt["Plugin Salt"] --> KdfHmac
        KdfHmac -- "derives secret" --> Plugin["External Privileged Plugin"]

        CalSeed["Seed: calendar-plugin"] --> KdfHmac
        KdfHmac -- "derives AES key" --> CalAesKey["AES Key (calendar)"]
        CalRand["Random bytes"] --> CalendarKey["Calendar Key"]
        CalAesKey -- "encrypts" --> CalendarKey

        CryptpadSeed["Seed: cryptpad-secret-v1"] --> KdfHmac
        KdfHmac -- "derives secret" --> CryptpadSecret["CryptPad Secret"]
    end
```