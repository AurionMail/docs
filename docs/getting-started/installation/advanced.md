---
title: "Installation with Binary Orchestra"
description: "How to install AurionMail with the binary."
weight: 60
draft: false
tags:
  - deployment
  - binary
  - advanced
---

# Aurion Installation Tutorial
This tutorial covers the parts in which AurionMail is involved. This tutorial covers installation with Stalwart, Bulwark, Ory Hydra, LLDAP, CryptPad and all you need.
## Users
We need to create 3 users : `aurion`, `bulwark` and `pad`. `aurion` will handle the auth of the users, keys and core API. 

- useradd -s /bin/false -m aurion
- useradd -s /bin/false -m bulwark
- useradd -s /bin/false -m pad

!!! warning "Aurion user"
    The aurion user must have write access on cryptpad `data` directory (to write session JWT).

## Secrets
You will need to generate some secrets during the installation process. You can use `openssl rand -base64 100 | tr -dc 'a-zA-Z0-9' | head -c 64; echo` to do it and replace
### LDAP
- LDAP_JWT
### Hydra
- HYDRA_PASSWORD
- HYDRA_PAIRWISE_SALT
- HYDRA_SYSTEM_SECRET
### Stalwart
- STALWART_ADMIN_PASSWORD
### Bulwark
- SECRET_BULWARK_SSO
### Cryptpad
- SECRET_CRYPTPAD_SSO
### Aurion API
- AURION_API_INTERNAL_SECRET
- AURION_JWT_SECRET
- AURION_DB_PASSWORD
## Install Aurion
- sudo -u aurion bash
- get latest release zip : wget https://github.com/AurionMail/docs/releases/download/0.0.2/aurionmail.zip
- unzip aurionmail.zip

You have now installed the API, Hydra, the SSO app, the admin panel and the bridges. Now, let's configure these !
## Ory Hydra
- sudo -i -u postgres
- createdb hydra
- psql
- ALTER SYSTEM SET password_encryption = 'scram-sha-256';
- SELECT pg_reload_conf();
- CREATE USER hydra PASSWORD 'HYDRA_PASSWORD';
- exit;
- nano /etc/postgresql/17/main/pg_hba.conf
- add `host    all             all             127.0.0.1/32            scram-sha-256`
- `psql -U hydra -W -h 127.0.0.1`
- type password to check

- psql -d hydra
- GRANT ALL ON SCHEMA public TO hydra;
- GRANT USAGE ON SCHEMA public TO hydra;
- ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO hydra;
- ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO hydra;
- CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
- GRANT EXECUTE ON FUNCTION uuid_generate_v4() TO hydra;
- \q

- nano /home/aurion/aurionmail/hydra/config/hydra.yml
- paste the content of [Hydra Conf file](../../examples/env/hydra.yml)
- apply migrations with /home/aurion/aurionmail/hydra/bin/hydra -c /home/aurion/aurionmail/hydra/config/hydra.yml migrate sql up

- nano /etc/systemd/system/hydra.service and paste the content of [hydra.service](../../examples/systemd/hydra.service)
- systemctl enable hydra.service
- systemctl start hydra.service
- systemctl status hydra.service to check if all is OK
- add the webserver conf file, add https and enable it
    - [apache](../../examples/apache/oauth.conf)
    - [nginx](../../examples/nginx/oauth.domain)

At this point, Hydra and LDAP are installed but they don't speak to them. It is normal, and they never do this. We need to install the SSO App
## SSO App
Ory Hydra only manage the OAuth and OIDC process. It doesn't have a frontend to let users use their credentials. It is for the reason we choose it by the way :)

We use this app to check credential against LDAP and let the user consent to give acces to the clients app its info
### Installation
- cd /home/aurion/aurionmail/sso
- cp .example.env .env
- nano .env and add the .env with [your values](../../examples/env/sso.env). You can also add them to your .service file (next line) but a .env must be present (even empty) :
- sudo nano /etc/systemd/system/aurion-sso.service and add the content of the [service file](../../examples/systemd/aurion-sso.service)
- sudo systemctl daemon-reload
- sudo systemctl start aurion-sso.service
- sudo systemctl enable aurion-sso.service
- add the webserver conf file, add https and enable it
    - [apache](../../examples/apache/sso.conf)
    - [nginx](../../examples/nginx/sso.domain)

!!! warning "Mandatory Secret"
    After the first start, run `npm run opaque:setup` to get a opaque secret string to put on the .env. Then, restart the binary.

## Admin panel (Aurion Capitol)
This is a very basic admin panel used to manage your users and validation chains (used for the registering feature)
### Installation
- cd /home/aurion/aurionmail/capitol
- cp .example.env .env
- nano .env and add the .env with [your values](../../examples/env/capitol.env). You can also add them to your .service file (next line) but a .env must be present (even empty) :
- sudo nano /etc/systemd/system/aurion-capitol.service and add the content of the [service file](../../examples/systemd/aurion-capitol.service)
- sudo systemctl daemon-reload
- sudo systemctl start aurion-capitol.service
- sudo systemctl enable aurion-capitol.service
- add the webserver conf file, add https and enable it
    - [apache](../../examples/apache/admin.conf)
    - [nginx](../../examples/nginx/admin.domain)

## Cryptpad
- sudo -u pad bash
- get the latest version from releases : https://github.com/AurionMail/docs/releases/
- unzip cryptpad.zip 
- cd cryptpad
- find customize lib www -type f -exec sed -i 's/AURION_DOMAIN_REPLACE_ME/DOMAIN_REPLACE_ME/g' {} +
- cd config
- cp config.example.js config.js
- cp sso.example.js sso.js
- follow instructions at https://docs.cryptpad.org/en/admin_guide/installation.html from "configuration" or "onlyoffice" if you want. In fact, you can just add the crontab, the rest is already done or will be done in this guide.
- nano config.js and edit this values :
    - httpUnsafeOrigin: 'https://pad.DOMAIN_REPLACE_ME',
    - httpSafeOrigin: "https://sand.DOMAIN_REPLACE_ME",
    - httpAddress: '127.0.0.1',
    - httpPort: 3010,
    - httpSafePort: 3011,
    - websocketPort: 3013,
    - installMethod: 'aurion',
- nano /etc/systemd/system/cryptpad.service and paste the content of [cryptpad.service](../../examples/systemd/cryptpad.service)
- add the webserver conf file, add https and enable it
    - [apache](../../examples/apache/pad.conf)
    - [nginx](../../examples/nginx/pad.domain)

- nano /home/pad/cryptpad/config/sso.js and add the content of [sso file](../../examples/env/pad/sso.js)
- now you can run `systemctl status cryptpad.service` to get the admin temp key used to create the first admin and initiliaze Cryptpad.

## Bulwark Webmail
Some servers do not have enough CPU to build the app, so we let github build it and we download.  

- sudo -u bulwark bash
- Get the lates standalone version from https://github.com/bulwarkmail/webmail/releases/
- tar -xvf bulwark-standalone-version-linux-amd64.tar.gz
- sudo nano /etc/systemd/system/bulwark-webmail.service and add the content of the [service file](../../examples/systemd/bulwark-webmail.service)
- nano .env.local and add the content of [.env.local file](../../examples/env/bulwark.env.local).
- sudo systemctl daemon-reload
- sudo systemctl enable --now bulwark-webmail
- add the webserver conf file, add https and enable it
    - [apache](../../examples/apache/web.conf)
    - [nginx](../../examples/nginx/web.domain)
- now you can run `systemctl status bulwark-webmail.service` to get the admin temp key used to create the first admin and initiliaze the webmail.
## Aurion API
- cd /home/aurion/aurionmail/api
- sudo nano .env and add the content of [.env file](../../examples/env/api.env)

- sudo -u postgres psql
- CREATE USER aurionuser WITH PASSWORD AURION_DB_PASSWORD;
- CREATE DATABASE auriondb OWNER aurionuser;
- \c auriondb
- GRANT ALL ON SCHEMA public TO aurionuser;
- ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO aurionuser;
- ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO aurionuser;
- exit
- cd /home/aurion/aurionmail/api/migrations
- psql -h localhost -U aurionuser -d auriondb -f init.sql
- sudo chmod -R 750 ./aurion-core
- sudo chmod +x /home/aurion/aurionmail/api/aurion-api
- sudo nano /etc/systemd/system/aurion.service and add the content of [service file](../../examples/systemd/aurion.service)
- sudo systemctl daemon-reload
- sudo systemctl enable aurion
- sudo systemctl start aurion
- add the webserver conf file, add https and enable it
    - [apache](../../examples/apache/api.conf)
    - [nginx](../../examples/nginx/api.domain)
## Bridges
- cd /home/aurion/aurionmail/bridges
- find . -type f -name "*.html" -exec sed -i 's/DOMAIN_TO_REPLACE/DOMAIN_REPLACE_ME/g' {} +
- chmod 711 /home/aurion
- chmod 711 /home/aurion/aurionmail
- chmod -R 755 /home/aurion/aurionmail/bridges
# Configure Auth
All we need is now installed. We must now configure the SSO.
## Config Hydra
cd /home/aurion/aurionmail/hydra/bin
### Bulwark + Stalwart
```bash
  sudo ./hydra create oauth2-client \
  --endpoint http://127.0.0.1:4445 \
  --id stalwart \
  --name "AurionMail Webmail" \
  --secret "SECRET_BULWARK_SSO" \
  --access-token-strategy jwt \
  --audience "stalwart" \
  --grant-type authorization_code,refresh_token \
  --response-type code \
  --scope openid,profile,email,offline_access \
  --redirect-uri "https://web.DOMAIN_REPLACE_ME/auth/callback,https://web.DOMAIN_REPLACE_ME/en/auth/callback,https://web.DOMAIN_REPLACE_ME/fr/auth/callback" \
  --token-endpoint-auth-method client_secret_post \
  --skip-consent
```
### Cryptpad
```bash
sudo ./hydra create oauth2-client \
  --endpoint http://127.0.0.1:4445 \
  --id cryptpad \
  --name "CryptPad" \
  --secret "SECRET_CRYPTPAD_SSO" \
  --access-token-strategy jwt \
  --grant-type authorization_code,refresh_token \
  --response-type code \
  --scope openid,profile,email,offline_access \
  --redirect-uri "https://pad.DOMAIN_REPLACE_ME/ssoauth" \
  --token-endpoint-auth-method client_secret_basic \
  --skip-consent
```

### Admin panel
```bash
sudo ./hydra create oauth2-client \
  --endpoint http://127.0.0.1:4445 \
  --id aurion_capitol \
  --name "Aurion Capitol" \
  --secret "YOUR SECRET" \
  --access-token-strategy jwt \
  --grant-type authorization_code,refresh_token \
  --response-type code \
  --scope openid,profile,email,offline_access \
  --redirect-uri "https://pad.DOMAIN_REPLACE_ME/ssoauth" \
  --token-endpoint-auth-method client_secret_basic \
  --skip-consent
```
## Config clients
### Bulwark
#### Settings
Go to admin ui : https://web.DOMAIN_REPLACE_ME/admin then Authentication :

- Oauth : Activated
- OAuth Only : Activated
- OAuthClientID: stalwart 
- OAuth Client Secret : SECRET_BULWARK_SSO 
- OAuth Issuer URL : https://oauth.DOMAIN_REPLACE_ME
- Auto SSO : Activated
#### Aurion PGP Plugin
AurionMail uses a dedicated PGP plugin for Bulwark Webmail to manage end-to-end encryption for emails and Cryptpad documents.

1. Download from the [latest release](https://github.com/AurionMail/bulwark-pgp-plugin/releases) :
* index.js
* manifest.json

2. Edit `manifest.json` and replace placeholder domains with your production endpoints:
```json
"httpOrigins": [
  "https://keys.openpgp.org",
  "https://api.DOMAIN_REPLACE_ME"
  "https://sso.DOMAIN_REPLACE_ME"
],
"frameOrigins": [
  "https://pad.DOMAIN_REPLACE_ME"
  "https://sso.DOMAIN_REPLACE_ME"
]

```
3. Compress both `index.js` and `manifest.json` into a single `.zip` archive, with `zip -X aurion_pgpe2e.zip manifest.json index.js`
4. Go to `https://web.DOMAIN_REPLACE_ME/admin` and upload the archive via the Bulwark administration panel.
5. Enable, enforce the plugin and update its settings with your API, OAuth, and Pad URLs (without trailing / at the end).
6. Repeat for the [Cryptpad plugin](https://github.com/AurionMail/bulwark-cryptpad-plugin/releases). 
#### Calendar Plugin
Just go to the marketplace on admin UI and download the `Calendar True End to End` plugin. There is no need to edit manifest or upload manually this time.

#### Calendar Plugin
Just go to the marketplace on admin UI and download the Calendar True End to End plugin. There is no need to edit manifest or upload manually this time.
### Cryptpad
Nothing to do, it has been configured with "nano /home/pad/cryptpad/config/sso.js and add the content [sso file](../../examples/env/pad/sso.js)" Remember ?
## And now ?
You can go to [usage.md](../../usage/index.md).