Authentication is done via [OpenID Connect](https://openid.net/developers/how-connect-works/). In principle, this means it can be coupled to any identity provider that supports this. Currently, Keycloak and Entra ID are both supported. Aurora does not create or save users, and does all the authentication and permissions via OIDC. This means that the OIDC provider must provide the ability to add roles to the id token, which is not in the OIDC standard, but still supported by various providers.

## Claims
### User claims
Aurora uses 2 claims to display and use user information for a given name and a unique ID. These are `preferred_username` for the UID, and `given_name` for the name displayed in the app. These usually come from the `profile` scope. 

### Role claims
These provide the roles that the user gets, these can be coupled to roles in Aurora via the environment variables. Because these do not have a fixed location in the id token, a new implementation is needed for each extra identity provider.

## Setting up a new identity provider
### Step 1. Creating a new app
More info about for [Keycloak](https://www.keycloak.org/docs/latest/server_admin/#assembly-managing-clients_server_administration_guide) or [Entra id](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app?tabs=certificate)

### Step 2. Setting the .env variables
From creating these you get a client secret and a client id, which can be filled into `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET`. 

The `OIDC_REDIRECT_URI` can be set to the host name of the Aurora server + `/auth/callback`. For example `https://aurora.gewis.nl/auth/callback`, or `http://localhost:8080/auth/callback` when testing locally. 

The `OIDC_CONFIG` can be set to the `.well-known/openid-configuration` URL. More information for [Keycloak](https://www.keycloak.org/docs/latest/server_admin/index.html#_identity_broker_oidc) or [Entra id](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc#find-your-apps-openid-configuration-document-uri).

### Step 3. Setting up the roles
Next the roles need to be put into the id token, for Entra id this can be done via [app roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps), for Keycloak this can be done with [roles, and role scope mappings](https://www.keycloak.org/docs/latest/server_admin/#assigning-permissions-using-roles-and-groups). Make sure the token claim name of the role mapper is `resource_access.${client_id}.roles`, which should be the default.

### Step 4. Link the roles to Aurora roles
In in the environment variables, the role names from Entra id or Keycloak can be coupled to the corresponding Aurora roles. A user needs at least 1 role, otherwise they are not allowed to log in.

### Final examples:
##### Keycloak
```env
OIDC_PROVIDER=KEYCLOAK
OIDC_CONFIG=https://auth.gewis.nl/realms/GEWISWG/.well-known/openid-configuration/
OIDC_CLIENT_ID=narrowcasting-test
OIDC_CLIENT_SECRET=hsaXXXXXXXXXXXXXXXXXXXXXXXXXXXg
OIDC_REDIRECT_URI=http://localhost:8080/auth/callback

ROLE_ADMIN="PRIV - Narrowcasting Test Admin"
ROLE_BOARD="PRIV - Narrowcasting Prod Board"
ROLE_KEY_HOLDER="PRIV - Narrowcasting Prod KeyHolder"
ROLE_BAC="PRIV - Narrowcasting Prod BAC"
ROLE_AVICO="PRIV - Narrowcasting Prod AViCo"
```

##### Entra ID
```env
OIDC_PROVIDER=ENTRA_ID
OIDC_CONFIG=https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration
OIDC_CLIENT_ID=11111111-1111-1111-1111-1111111111111
OIDC_CLIENT_SECRET=hsaXXXXXXXXXXXXXXXXXXXXXXXXXXXg
OIDC_REDIRECT_URI=http://localhost:8080/auth/callback

ROLE_ADMIN="Aurora.Admin.All"
ROLE_BOARD="Aurora.Board.All"
ROLE_KEY_HOLDER="Aurora.Keyholder.All"
ROLE_BAC="PRIV - Aurora.Bac.All"
ROLE_AVICO="PRIV - Aurora.Avico.All"
```

## Aurora roles
#! TODO