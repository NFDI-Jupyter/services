# Identity, Login and OIDC

Service providers regularly ask: *How do users log in? Can my service verify
who they are? Is this OIDC?* This page describes what Jupyter4NFDI actually
offers today.

## The short version

| Question | Answer |
|----------|--------|
| How do Jupyter4NFDI users log in? | Federated via the **NFDI AAI Infra Proxy** (institutional/community AAIs; see [Authentication](../authentication.md)) |
| Which protocol is the hub login? | The hub is an **OAuth2/OIDC relying party** in front of the Infra Proxy — users never handle tokens, and you don't need to implement this part |
| Can my service authenticate users through the hub? | Yes — the hub exposes **OAuth2/OIDC** endpoints (`/hub/api/oauth2/…`) and services can be registered as OAuth clients |
| Is the hub a full OpenID Connect **Provider** (discovery document, `id_token`)? | **Yes, since JupyterHub 6.3** (live since Dec 2026): discovery at [`/.well-known/openid-configuration`](https://hub.nfdi-jupyter.de/hub/.well-known/openid-configuration), signed `id_token` via `scope=openid`. The access-token + "whoami" pattern below still works and is what our examples use |
| What identifies a user across systems? | The hub **username**, derived deterministically from the federated login |

## User login: federated, no local accounts

Jupyter4NFDI has no local passwords: the hub delegates authentication to the
[NFDI Infrastructure Proxy](https://doc.nfdi-aai.de/infraproxy/). Users pick
their AAI (for example Helmholtz ID) and authenticate there; the hub creates
or recognizes the account under a stable username. From your service's point
of view: **the hub already solved federation — reuse it instead of building a
parallel account system.**

## The hub as your OAuth2 identity provider

JupyterHub ships an OAuth2 provider that registered services can use. The
flow (endpoints verified against the live hubs):

1. **Registration.** We register your application as a hub *service* with an
   OAuth client; you receive `client_id` / `client_secret`. The client is
   restricted to an allow-list of scopes — typically `servers` and
   `access:servers`, i.e. exactly "start and reach this user's Jupyter
   servers", nothing else.

2. **Authorize.** Redirect the user to

    ```
    https://hub.nfdi-jupyter.de/hub/api/oauth2/authorize?response_type=code&client_id=<ID>&redirect_uri=<your-callback>&scope=servers
    ```

    If they are not logged in, the familiar federated login runs first. Your
    callback then receives an authorization code. (With the standard
    `oauth_no_confirm` setting for registered scientific services there is no
    extra consent screen — one "Sign in with Jupyter4NFDI" click in total.)

3. **Token exchange.** POST the code to
   `https://hub.nfdi-jupyter.de/hub/api/oauth2/token` with your client
   credentials to receive an **access token** — a JupyterHub API token bound
   to that user, limited to the granted scopes.

4. **Whoami.** Identify the user:

    ```bash
    curl -H "Authorization: token <ACCESS_TOKEN>" \
         https://hub.nfdi-jupyter.de/hub/api/user
    ```

    The response carries the hub `name` (the stable username), their groups,
    and server state — your join key into your own account store.

5. **Act on their behalf.** With the same token you can call user-scoped
   endpoints: start their server, watch progress, open `access:servers`
   URLs. The user does not need to manage hub tokens themselves.

- **Ready-made client libraries.** You do not have to hand-roll the flow:
  JupyterHub ships official service-auth clients
  (`jupyterhub.services.auth.HubOAuth` for Python/FastAPI/Flask-style apps,
  and equivalents for other stacks) that implement the redirect, token
  exchange, caching and "who is this user" call for you. Mounting an existing
  web app (including dashboard/UI frameworks) behind that wrapper is a
  well-trodden path.

### OpenID Connect since JupyterHub 6.3

Since JupyterHub 6.3 — the version both hub.nfdi-jupyter.de and the staging
hub run since December 2026 — the hub is a **full OpenID Connect provider**
(verified against the live discovery document):

| Endpoint | URL |
|----------|-----|
| Discovery | `https://hub.nfdi-jupyter.de/hub/.well-known/openid-configuration` (issuer: `https://hub.nfdi-jupyter.de/hub`) |
| JWKS | `https://hub.nfdi-jupyter.de/hub/.well-known/jwks.json` |
| UserInfo | `https://hub.nfdi-jupyter.de/hub/api/userinfo` |

Requesting `scope=openid` in step 2 makes the token response carry an
**`id_token`** (RS256) next to the access token — verifiable against the
JWKS, with the hub username as the subject claim. Consequences for you:

- Generic "Login with OIDC" integrations (Authlib, NextAuth, Spring
  Security, …) can be pointed at the hub's discovery document.
- If you only need the login, verify the `id_token`; the `/hub/api/user`
  whoami call stays useful as soon as you also want server state and
  groups, and it is what our [integration examples](https://nfdi-jupyter.github.io/service-integration-examples/pattern-2-named-service/)
  demonstrate.
- The historical advice from our pre-6.3 days — "identity from the
  authenticated whoami call, not from token claims" — still gives you a
  correct implementation; `id_token` is the new optional shortcut.

Where OpenID Connect *also* appears in this ecosystem is upstream: many of
the AAIs reachable through the Infra Proxy (and the hub's login chain
behind them) are OIDC-based. If your service already federates against the
same AAI (e.g. via Helmholtz AAI OIDC), you can match the person across
your service and Jupyter4NFDI through the shared AAI identity.

## Service authentication without user context

- **Service API token** — issued with the service registration; identifies
  *your service*. Required for the
  [Serviceuser API](../integrations/serviceusers/index.md) (scope
  `custom:serviceusers`).
- **User tokens** — created by users at
  `https://hub.nfdi-jupyter.de/hub/token`; used in the
  [launch-links pattern](patterns.md#1-launch-into-the-users-own-account).

Tokens carry fine-grained scopes; we issue them minimal by default. Treat
them like passwords: TLS only, secret manager, rotation on suspicion.

## Matching accounts: usernames and groups

- The hub **username** is the cross-system join key: deterministic from the
  federated identity, identical across hub, services and outposts.
- Serviceuser accounts (`service:<service>:<user>`) are namespaced per
  service and never collide with human usernames.
- Access gates: serviceuser capacity and service access can be restricted to
  a **user group** tied to your service; we create it during registration and
  manage membership according to your registration model (self-signup vs.
  curated).

## Logout semantics

Verified against a local JupyterHub 6.3 setup:

- Hub logout ends the *web session* and **revokes OAuth access tokens that
  were issued through that login session** — a service whose users log in via
  "Sign in with Jupyter4NFDI" must send them through the flow again, exactly
  like any other OIDC provider without refresh handling.
- API tokens created outside the login flow (user tokens from
  `https://hub.nfdi-jupyter.de/hub/token`, service tokens, and
  Serviceuser-API-issued tokens embedded in `next_url`) **stay valid** after
  logout until expiry or revocation.
- Running servers are unaffected by logout.

If your product needs revocation-on-logout for embedded links, use the
short-lived `next_url` tokens of the [Serviceuser API](../integrations/serviceusers/index.md);
user and service tokens can always be revoked explicitly via the API.