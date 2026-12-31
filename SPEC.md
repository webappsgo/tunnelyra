## Optional parts

- PART 34: REQUIRED
- PART 35: REQUIRED

## WireGuard gateway contract

This contract adds product-specific behavior where AI.md defines no WireGuard
gateway protocol. It does not weaken or replace any AI.md requirement. PART 34
and PART 35 remain activated only by the declarations above; their full
requirements are defined by AI.md.

### Deployment and supported gateways

- The web application is the control plane. WireGuard gateways may run on
  separate hosts and are managed by the PART 33 Agent, which connects to the
  control plane using the authentication, registration, lifecycle, and
  reporting rules in AI.md PART 33.
- Managed gateway hosts are Linux systems with the WireGuard kernel interface
  and nftables available. The gateway Agent is the only project component
  that changes gateway networking. The web control plane does not need network
  administration privileges.
- The gateway uses the host's existing WireGuard kernel implementation. The
  application does not install, load, replace, or update kernel modules, and
  does not bundle a userspace WireGuard engine. If kernel WireGuard is
  unavailable, that gateway is reported unavailable; it is not silently
  switched to `wireguard-go`.
- The Agent runs as a host service with only the network-administration
  capability required to manage its assigned WireGuard interfaces, routes,
  and firewall rules. It is not a general-purpose remote shell or command
  runner. The server and web handlers never receive this capability.
- A gateway's management boundary is its Agent identity. An Agent may change
  only interfaces and network rules created and owned by this application.
  Existing administrator-managed WireGuard interfaces and unrelated routes
  or firewall rules are read-only and must remain untouched. Importing or
  adopting pre-existing interfaces is outside the current contract.

### Networks, addressing, and routes

- A network has one or more IPv4 or IPv6 CIDR ranges, or one range of each
  family. IPv4-only, IPv6-only, and dual-stack networks are supported.
- Address ranges must be valid unicast CIDRs and must not overlap another
  network managed on the same gateway. Each active device receives unique
  addresses from its network's ranges; the gateway address and any
  administrator-reserved addresses are never allocated to devices.
- A device may have an IPv4 address, an IPv6 address, or both. Its allowed
  destination CIDRs come only from its individual and active organization
  access assignments. Organization membership does not grant access to
  unrelated networks.
- Administrators may configure routed resource CIDRs. IPv4 and IPv6 routes
  are represented independently. A default route is valid only when the
  administrator has configured the gateway as an egress gateway for that
  address family.
- WireGuard peer identity and allowed source prefixes are enforced per
  device. Conflicting active public keys, assigned addresses, or overlapping
  peer source prefixes on one network are rejected before desired state is
  changed.
- Network forwarding must be enabled by the gateway operator when a network
  routes traffic beyond the gateway itself. The Agent may report a missing
  forwarding prerequisite but does not persistently change host sysctl
  settings.

### WireGuard client interoperability

- The data plane uses the unmodified standard WireGuard protocol. It adds no
  vendor-specific handshake, authentication extension, or requirement for a
  project-specific client.
- Every exported device profile uses the standard WireGuard interface and
  peer configuration format. The same profile must be importable by official
  WireGuard clients and other clients that implement the standard protocol
  and accept that format. IPv4, IPv6, dual-stack addresses, allowed routes,
  endpoints, and optional preshared keys retain their standard WireGuard
  meaning.
- Portable exports contain no client-specific management metadata or
  operating-system command hooks such as `PostUp` or `PostDown`. Any
  platform-specific setup guidance is presented separately and is never
  required to establish the WireGuard tunnel.
- A QR code represents the same portable profile as the downloadable
  configuration; it does not use a separate client-specific format.
- Compatibility is a release requirement: verify profile import and tunnel
  operation with official clients on Windows, macOS, iOS, and Android, and
  with standard Linux WireGuard tools. Third-party clients remain compatible
  when they implement the standard protocol and accept the standard profile
  format; the product does not promise support for proprietary extensions or
  client-specific bugs.

### Gateway and device key custody

- The Agent creates each gateway interface's private key on its gateway host;
  that private key stays on that host in an application-owned file with
  owner-only permissions. The control plane stores and distributes only the
  corresponding gateway public key.
- The control plane creates client device key pairs so it can provide the
  complete configuration and QR code required by the user self-service
  feature. Client private keys and any preshared keys are encrypted at rest
  with the AI.md `server.security.encryption_key` mechanism and its `enc:v1:`
  AES-256-GCM representation. Plaintext keys are held only while creating or
  returning the authorized device configuration; they are never sent to a
  gateway Agent, logged, or included in an unencrypted database field.
- A device owner may retrieve connection material for their own device.
  Service administrators may retrieve it for administration and support;
  these administrator retrievals are sensitive actions and are audited under
  AI.md PART 11. Organization owners and admins do not thereby gain access to
  a member's personal device private key.
- Disabling or deleting a device removes its public peer from the gateway.
  Deleting a device also destroys its encrypted private-key and preshared-key
  material. Re-enabling is allowed only while the account and at least one
  applicable individual or organization network assignment remain active.
- The control plane's encrypted key material is part of the AI.md backup and
  restore contract. Restoring the database without the matching
  `server.security.encryption_key` is a failed restore for device connection
  material; it must not silently replace or discard that material.

### Gateway state and reconciliation

- The control plane's committed network, gateway, assignment, and device
  records are the desired state. Each gateway has monotonically increasing
  desired and applied generations.
- The Agent communicates bidirectionally as allowed by AI.md PART 33: it
  reports gateway identity, health, observed WireGuard peer state, latest
  handshake timestamps, and byte counters; it receives declarative desired
  network state. It does not accept arbitrary shell commands, executable
  payloads, or user-supplied command strings.
- Applying the same generation more than once is idempotent. The Agent never
  applies an older generation over a newer one. After reconnect or restart,
  it reports observed state and reconciles toward the latest committed
  desired generation.
- Before changing a gateway, the Agent validates the complete requested
  generation. It changes only application-owned WireGuard interfaces, routes,
  and firewall rules. Firewall policy is kept in application-owned nftables
  objects in the `inet` family; no global flush or modification of unrelated
  firewall objects is permitted.
- The Agent applies WireGuard peer state, interface addresses, routes, and
  firewall policy as one logical update. On failure it restores the previous
  application-owned state where possible and reports the failed generation.
  If restoration also fails, it reports degraded health and the actual
  observed state; it never claims that the new generation is active.
- A control-plane mutation is recorded as pending until the Agent confirms
  the corresponding generation. A disconnected Agent leaves the last applied
  state in effect and reports the desired change as pending; the UI and API
  must not claim that an access grant or revocation has reached the gateway.
  New configuration downloads reflect current authorization immediately, but
  a revocation cannot stop existing traffic through a disconnected gateway
  until that gateway applies the revocation.
- Once an Agent reconnects, it applies pending revocations and other desired
  changes before reporting the generation as current. Failure to reconcile
  remains visible as degraded state and is retried according to AI.md PART 33
  agent communication and retry requirements.

### External protocol references

- Linux WireGuard control uses the kernel's documented generic-netlink
  interface: <https://docs.kernel.org/netlink/specs/wireguard.html>.
- The upstream WireGuard project describes `wireguard-go` as its cross-platform
  userspace implementation and recommends the kernel module on Linux for
  performance and OS integration: <https://github.com/WireGuard/wireguard-go>.
- These references explain the selected gateway boundary; they do not override
  AI.md's Go, static-binary, security, service, or container requirements.

## App reset

app_reset: true
set_by: specification
