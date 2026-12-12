<div align="center">

<br>

<img src="assets/wordmark.png" alt="StarWalk" width="360">

<br>
<br>

**Open source infrastructure tools for teams that run their own servers.**

[Website](https://starwalk.tech) · [Documentation](https://starwalk.tech/docs) · [Security](#security) · [Contact](#contact)

<br>

</div>

StarWalk Datacentre is an infrastructure company based in India. We build small, focused tools for
private networks: each one does a single job, keeps its moving parts few, and stays out of the way
once it is set up. Our tools are open source under the Apache 2.0 licence.

## Projects

### [starwalk-ca](https://github.com/Starwalk-Datacentre/starwalk-ca)

[![Release](https://img.shields.io/github/v/release/Starwalk-Datacentre/starwalk-ca?label=release&style=flat-square&labelColor=000000&color=ffffff)](https://github.com/Starwalk-Datacentre/starwalk-ca/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/Starwalk-Datacentre/starwalk-ca/ci.yml?branch=main&label=ci&style=flat-square&labelColor=000000&color=ffffff)](https://github.com/Starwalk-Datacentre/starwalk-ca/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/Starwalk-Datacentre/starwalk-ca?label=license&style=flat-square&labelColor=000000&color=ffffff)](https://github.com/Starwalk-Datacentre/starwalk-ca/blob/main/LICENSE)

A private certificate authority for your own Linux servers. It issues short lived TLS and mTLS
certificates, installs them over the SSH you already have, reloads the services that use them and
keeps renewing them. Nothing runs on your servers between renewals, no new port is opened, and each
private key stays on the machine that uses it.

```sh
curl -fsSLO https://raw.githubusercontent.com/Starwalk-Datacentre/starwalk-ca/main/packaging/get.sh
less get.sh
sudo bash get.sh
```

[Quick start](https://github.com/Starwalk-Datacentre/starwalk-ca#quick-start) ·
[Try it with Docker Compose](https://github.com/Starwalk-Datacentre/starwalk-ca#try-it-with-docker-compose) ·
[Releases](https://github.com/Starwalk-Datacentre/starwalk-ca/releases)

More tools are on the way. We will share them here when they are ready for people other than us.

## Security

Please report vulnerabilities privately, never in a public issue. Use **Report a vulnerability**
under the affected repository's Security tab, or write to
[security@starwalk.tech](mailto:security@starwalk.tech).

We reply to every report within 48 hours and aim to release a fix for critical issues within 7
days. Each fix comes with a published security advisory, and we credit reporters unless they would
rather stay anonymous. Releases ship with SHA256 checksums signed through Sigstore, so you can check
what you install. The full policy is in each repository's `SECURITY.md`.

## Contributing

Bug reports, questions and documentation fixes are as welcome as code.

- Read the repository's `CONTRIBUTING.md` before opening a pull request.
- Open an issue first for any change in behaviour, so we can agree on the approach.
- Ask questions in [Discussions](https://github.com/Starwalk-Datacentre/starwalk-ca/discussions).

Everyone taking part follows our
[code of conduct](https://github.com/Starwalk-Datacentre/starwalk-ca/blob/main/CODE_OF_CONDUCT.md).

## Contact

| | |
|---|---|
| General | [hello@starwalk.tech](mailto:hello@starwalk.tech) |
| Security | [security@starwalk.tech](mailto:security@starwalk.tech) |
| Help for your company | [starwalk.tech](https://starwalk.tech/#contact) |
