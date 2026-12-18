# Integration Patterns

This page describes the proven ways a scientific service can integrate
Jupyter4NFDI. All examples use the production hub
(`https://hub.nfdi-jupyter.de`); the same endpoints exist on the staging hub
(`https://hub-staging.nfdi-jupyter.de`), which is the right place to develop
against.

## 1. Launch into the user's own account

The lightest-weight pattern: your service shows a **"Open in Jupyter4NFDI"**
button/link next to a dataset, workflow or repository. Users click it, land on
their own Jupyter4NFDI server (creating it on first use), and continue to work
under their own identity, credits and storage.


- **Plain share link.** A bookmarkable URL such as
  `https://hub.nfdi-jupyter.de/hub/share/<id>`. Users follow this link, login and start the configuration you've configured before. 

The link launches the shared *configuration* — and that configuration can
carry data: set a storage mount in the launch form *before* pressing share,
or use a repo2docker launch URL (`/v2/gh/<org>/<repo>/<ref>`) so the Git
repository (notebooks *and* data files) is cloned into the new server.

**Choose this pattern when** your users already know Jupyter4NFDI and should
keep one personal account across services.

## 2. Register as a named service

JupyterHub lets you register your application as a **named service** of the
hub. Your app then lives under the hub's own URL space
(`https://hub.nfdi-jupyter.de/services/<yours>/`), either proxied through the
hub or as an external URL, and — crucially — becomes an **OAuth2/OIDC client
of the hub** (since JupyterHub 6.3 the hub is a full OIDC provider):

- The hub's proxy does **not** authenticate visitors for you: requests to
  `/services/<yours>/` reach your app directly. Your app either runs a login
  round-trip through `/hub/login` (proves *a* hub login, reveals no identity —
  the light *fairjupyter*-style option) or performs the OAuth2 login itself
  via the hub's endpoints (`/hub/api/oauth2/authorize`,
  `/hub/api/oauth2/token`) and then knows *who* is browsing.
- The scopes granted to your client (e.g. `servers`, `access:servers`)
  determine what your app may do **on behalf of the logged-in user** — in
  particular start and reach their Jupyter servers.
- Your deployment receives the hub API URL, your service name/prefix and a
  token via environment variables; nothing about user management is yours.

This is the pattern to choose when your application is a web app that should
feel *part of* Jupyter4NFDI and act for the logged-in user. Practical notes:

- The service registration (name, URL, OAuth client, allowed scopes) is done
  hub-side; you get client credentials and the service API token.
- With automatic consent (`oauth_no_confirm`) the OAuth dance is invisible to
  users; without it they see a standard authorization prompt.
- See [Identity, Login and OIDC](oidc.md#the-hub-as-your-oauth2-identity-provider)
  for the token mechanics.

## 3. Service accounts: the Serviceuser API

Sometimes your users should not see a hub account at all: your service should
transparently provision Jupyter servers for them. For this, Jupyter4NFDI
offers the [**Serviceuser API**](../integrations/serviceusers/index.md):

- Your service token (scope `custom:serviceusers`) creates users in your own
  namespace: accounts are stored as `service:<your-service>:<user-name>` and
  can only be managed by you.
- `POST /hub/api/serviceuser/<user>` creates the account (if needed) and
  starts a server in one step; the response embeds a short-lived token in
  `next_url` and a `logs_url` SSE stream for spawn progress.
- `DELETE` stops the server and can clean up the account.

Access can be gated by membership in a service-specific user group, so only
*your* users may use the slots. This pattern pairs naturally with passing
per-user credentials (e.g. a storage token for your data buckets) as
environment variables into the spawned server.

**Choose this pattern when** your service is the primary account holder and
Jupyter is an embedded feature ("analysis in the background") rather than a
destination users navigate to on their own.

## 4. Ship your domain environment

All patterns above work with **your software stack**, not a generic one:

- **Custom Docker images**: users (or your launch calls) select your OCI image
  (e.g. `registry.example.org/my-analysis:1.2`) from the Jupyter4NFDI start
  form or via user options in the API. Your image must provide a
  JupyterHub-compatible singleuser environment; derive it from a
  [Jupyter Docker stack](https://jupyter-docker-stacks.readthedocs.io) image
  and follow the [custom image guide](../users/jupyterlab/customdockerimage/index.md).
- **Repo2Docker / Binder**: for reproducible, repository-built environments,
  see the [repo2docker page](../users/jupyterlab/repo2docker/index.md).
- A pre-selected image per service or user group can also be fixed
  hub-side — ask us.

## 5. Bring your users' data

Servers can mount remote storage — S3-compatible buckets, Nextcloud/B2DROP or
other shared storage — so that notebooks see exactly the data your service
manages. The mount configuration is service-specific; some integrations pass
per-user, short-lived storage credentials into the server environment at spawn
time. The general user-facing documentation is
[Mount external storage locations](../users/storage.md); for service-specific
mount schemes, [contact us](../support.md).


## Choosing a pattern

```
Do your users have (or should they have) their own Jupyter4NFDI account?
├─ yes → Does your app act inside the hub for the logged-in user?
│        ├─ yes → Pattern 2 (named service + OAuth client)
│        └─ no  → Pattern 1 (launch links)
└─ no  → Pattern 3 (Serviceuser API)  [+ Pattern 4/5 for image and data]
```

Whichever you choose: develop against the staging hub, [contact us](../support.md)
for the service registration, and (if you bring an image or storage scheme) for
the short configuration step on our side.
