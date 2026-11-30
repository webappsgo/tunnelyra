# TunneLyra

TunneLyra is a self-hosted WireGuard management platform for administrators, VPN users, and organizations. It is being built to manage remote Linux gateways, dual-stack networks, user-owned devices, and standard WireGuard client profiles.

[![License](https://img.shields.io/github/license/webappsgo/tunnelyra)](LICENSE.md)

## Install

There are no release binaries yet. The project is in its foundation stage. Planned release targets are Linux, macOS, Windows, and FreeBSD on amd64 and arm64; install instructions will be added when release artifacts exist.

## Client CLI

A companion CLI is required by the project specification and will be documented when its implementation is complete.

## Agent

The remote gateway Agent will be documented when its implementation is complete.

## Project scope

- Manage multiple WireGuard networks and remote Linux gateways.
- Support IPv4, IPv6, and dual-stack addressing.
- Provide user-owned devices and organization-shared resources.
- Export standard WireGuard configuration and QR representations.

See [IDEA.md](IDEA.md) for product behavior and [SPEC.md](SPEC.md) for the gateway contract.

## Development

Go builds and validation run inside the `casjaysdev/go:latest` toolchain container. The Makefile and full development workflow are scheduled in a later implementation phase.

## Disclaimer

This software is provided "as is" without warranty of any kind. Use at your own risk.

- **No Warranty**: The authors are not responsible for damages, data loss, or issues arising from use of this software.
- **Not Professional Advice**: This software does not constitute legal, financial, medical, or other professional advice.
- **Third-Party Services**: Connected external services are governed by their own terms.
- **Security**: No software is guaranteed to be free of vulnerabilities.
- **Production Use**: Evaluate thoroughly before deploying in production.

By using this software, you acknowledge that you have read and understood this disclaimer.

## License

MIT — see [LICENSE.md](LICENSE.md).
