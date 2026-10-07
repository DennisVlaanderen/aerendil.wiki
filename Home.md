Aerendil is a feature flag management platform that lets you turn
functionality on or off in your software instantly, without a deployment.
It gives teams a single control plane to manage which features are live,
for which users, at any given moment, backed by a highly-available,
fault-tolerant server cluster so that control plane is never a weak link.

> **Status:** Aerendil is under active development. This page describes
> where the product is headed; see the engineering documentation for what's
> implemented today.

## Why it matters for the business

- **Ship faster, with less risk.** Decouple deploying code from releasing
  features — merge and deploy continuously, then flip features on for
  real users only when you're ready.
- **React in real time.** If a new feature misbehaves in production, turn
  it off instantly for everyone, without waiting on a build or deploy
  pipeline.
- **Roll out gradually and safely.** Enable a feature for an internal team,
  a beta group, or a percentage of customers before a full launch.
- **Always available.** Flags are replicated across a cluster of servers,
  so flag checks keep working even if individual servers go down.

## How different teams use it

- **Product managers & product owners** control which features are visible
  to which users without needing a developer or a release, enabling fast
  experimentation, staged rollouts, and instant rollback if something
  isn't landing well.
- **Developers & engineering teams** get a simple way to gate code behind a
  flag, test in production safely, and remove dead code paths once a
  feature is fully rolled out, with flag checks served from a fast local
  cache, so they never slow down the application.
- **DevOps & platform teams** run Aerendil's own server cluster, which is
  built for high availability: no single point of failure, and flag state
  stays consistent and available across environments (dev, staging,
  production).
- **QA & release managers** use environments and targeted rollouts to
  validate a feature in a controlled setting before it reaches every user.
- **Security & compliance stakeholders** get role-based access control
  over who can view or change which flags, plus an audit log of every
  change, so flag changes stay traceable and governable.

## Learn more

- [Project premise](Project-Premise): the design intent behind Aerendil's
  distributed architecture
- [FQDP protocol](FQDP-Protocol): the wire protocol applications use to
  query and subscribe to flags
