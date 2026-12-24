<p align="center">
  <a href="https://starwalk.tech"><img src="assets/banner.png" alt="StarWalk: tools for servers you run yourself" width="846"></a>
</p>

StarWalk is a security company. We make open source software for teams that run their own servers. Each tool should solve one real problem and add as little to attack as possible. You run it all yourself, and there is no telemetry.

<p align="center">
  <a href="https://github.com/Starwalk-Datacentre/starwalk-ca"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ca-dark.svg"><img src="assets/ca-light.svg" width="420" alt="StarWalk CA: certificates that renew themselves"></picture></a>
  <a href="https://github.com/Starwalk-Datacentre/starwalk-horizon"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/horizon-dark.svg"><img src="assets/horizon-light.svg" width="420" alt="StarWalk Horizon: see your servers without handing them over"></picture></a>
</p>

## [StarWalk CA](https://github.com/Starwalk-Datacentre/starwalk-ca)

Proper HTTPS between your own servers. This is a certificate authority that you run yourself. It gives each server a certificate over the SSH you already use, renews it before it expires, and puts the old one back if a renewal goes wrong.

Stable release · [Quick start](https://starwalk.tech/ca/docs/getting-started) · [Documentation](https://starwalk.tech/ca/docs) · [Code](https://github.com/Starwalk-Datacentre/starwalk-ca)

## [StarWalk Horizon](https://github.com/Starwalk-Datacentre/starwalk-horizon)

Deploy to your own servers from a panel that cannot log in to them. You propose a change in the browser, read it in your own terminal, and sign it with a key that Horizon never sees. Your server checks the signature against its own rules.

Early release, not for production yet · [Quick start](https://starwalk.tech/horizon/docs/quick-start) · [Documentation](https://starwalk.tech/horizon/docs) · [Code](https://github.com/Starwalk-Datacentre/starwalk-horizon)

## If someone breaks in

Any software can be broken into, ours included. So we keep the dangerous parts out of its reach, and write down what is left.

| If StarWalk CA is taken over | If StarWalk Horizon is taken over |
|:---|:---|
| **They still cannot** open a shell on your servers, run commands of their own, or read a server's private key. | **They still cannot** log in to your servers, run anything you have not allowed, or sign for you. |
| **They can** issue certificates for any name your CA is trusted for, and cause an outage by deleting certificate files. | **They can** see what your servers report, hold back changes, show you false pages, and cut servers off. |
| [All of it, in detail](https://github.com/Starwalk-Datacentre/starwalk-ca/blob/main/docs/security.md#if-the-control-plane-is-compromised) | [All of it, in detail](https://github.com/Starwalk-Datacentre/starwalk-horizon/blob/main/docs/guide/security.md#what-an-attacker-gets) |

This is with the default settings, and with Horizon on a machine of its own.

## Check our work

- **Read the code.** Both tools are open source under Apache-2.0.
- **Check what you download.** Our releases come with checksums and a Sigstore signature. How to verify: [StarWalk&nbsp;CA](https://github.com/Starwalk-Datacentre/starwalk-ca/blob/main/docs/verifying-releases.md), [StarWalk&nbsp;Horizon](https://github.com/Starwalk-Datacentre/starwalk-horizon/blob/main/docs/verifying-releases.md).
- **See what we got wrong.** Fixed vulnerabilities are published as [security advisories](https://github.com/Starwalk-Datacentre/starwalk-ca/security/advisories).
- **Know what is missing.** Both tools are young, and nobody outside StarWalk has audited them yet.

## Talk to us

Telling us where you got stuck helps as much as a patch.

- **StarWalk CA:** [issues](https://github.com/Starwalk-Datacentre/starwalk-ca/issues) for bugs, [discussions](https://github.com/Starwalk-Datacentre/starwalk-ca/discussions) for questions and ideas.
- **StarWalk Horizon:** [issues](https://github.com/Starwalk-Datacentre/starwalk-horizon/issues) for all of it.
- **A security problem:** tell us privately at [security@starwalk.tech](mailto:security@starwalk.tech), never in a public issue.
- **Anything else:** [hello@starwalk.tech](mailto:hello@starwalk.tech)
