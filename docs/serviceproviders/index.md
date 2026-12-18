# Jupyter4NFDI for Service Providers

Welcome! This section is for **operators of scientific services** — workflow
managers, data portals, analysis platforms, repositories, teaching tools —
who want to offer Jupyter environments inside their own product.

Jupyter4NFDI can be the compute and notebook layer of your service: your users
stay in *your* interface, and Jupyter4NFDI provides authenticated, ready-to-use
JupyterLab instances with access to your users' data and to connected
computing resources. No hub to operate, no infrastructure to maintain on your
side.

## What you get

- **Managed Jupyter infrastructure**: central JupyterHub with federated login
  (NFDI AAI / institutional identities), quota and credits handling, optional
  GPUs, storage mounts and remote resources via JupyterHub Outposts.
- **Programmability**: a well-documented [REST API](../users/rest-api.md) and a
  dedicated [Serviceuser API](../integrations/serviceusers/index.md) so your
  backend can start, observe and stop servers.
- **Your environment**: user-selectable custom Docker images and repo2docker
  builds let you ship your domain-specific software stack as the notebook
  environment.
- **Identity alignment**: Jupyter4NFDI logins are federated through the same
  NFDI identity infrastructure many services already use, so accounts can be
  matched reliably.

## Integration at a glance

| Pattern | Who owns the Jupyter account | Typical use |
|---------|------------------------------|-------------|
| [Launch links](patterns.md#1-launch-into-the-users-own-account) | the user (their own hub login) | "Open in Jupyter" button next to your data |
| [Named service + OAuth client](patterns.md#2-register-as-a-named-service) | the user | your app runs inside/next to the hub and acts for logged-in users |
| [Serviceuser API](patterns.md#3-service-accounts-the-serviceuser-api) | your service | headless servers created for your users from your backend |
| [Custom environment images](patterns.md#4-ship-your-domain-environment) | — (add-on to all patterns) | your pre-installed toolchain as the notebook image |

All patterns are described in [Integration Patterns](patterns.md); identity,
login and the role of OIDC are explained in
[Identity, Login and OIDC](oidc.md).

## How to start

1. Pick a pattern from [Integration Patterns](patterns.md).
2. Register your service: we create a JupyterHub *service* for you — this
   yields the service API token (and, where relevant, OAuth client
   credentials) and, for the Serviceuser pattern, a dedicated user group.
3. Test against the staging instance (`hub-staging.nfdi-jupyter.de`), then
   move to production.
4. Tell us about your environment image or storage requirements — both are a
   small configuration step on our side.

[Contact us](../support.md) early: the registration step needs a few minutes
of administrative work on the hub, and we are happy to review your integration
design.
