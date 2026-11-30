## Project description

A self-hosted WireGuard management and remote-access platform for service administrators and VPN users. It brings server and network administration, remote Linux gateways, user-owned devices, and a self-service portal into one product, with complete IPv4 and IPv6 support and compatibility with standard WireGuard clients. Its goal is to cover the needs served by standalone WireGuard dashboards as well as multi-network management platforms.

## Project variables

project_name: tunnelyra
project_org: webappsgo
internal_name: tunnelyra
internal_org: webappsgo

## Business logic

### Product scope & non-goals

**Target users:**
- Service administrators who deploy and operate WireGuard networks.
- Individual users who connect their own devices to networks they are allowed to use.
- Organizations and teams that share VPN networks and coordinate access among their members.

**Features:**
- **Server and network management:** Administrators can create and manage multiple VPN networks and their gateways, configure network address ranges and routes, and see network and gateway health.
- **Remote gateway management (PART 33 Agent):** Administrators can monitor and manage WireGuard gateways running on separate Linux hosts.
- **Dual-stack networking:** Each network can support IPv4, IPv6, or both. Addresses and routes must work across the full IPv4 and IPv6 ranges supported by WireGuard and the host network.
- **User and device management:** Administrators can invite or manage accounts, assign users to networks, and manage their devices. Users can manage only their own devices and see only networks assigned to them.
- **Organizations and teams:** Users can create organizations and add or invite other registered users as members. Organizations own shared VPN networks and related access rules. Owners and organization admins manage members and shared resources; members use resources shared with their organization and manage their own devices.
- **Self-service connection setup:** Users can enroll a device and obtain a standard WireGuard configuration or QR code for it. Users can view useful connection state for their own devices.
- **Peer operations:** Administrators and authorized users can create, update, disable, re-enable, and remove devices. Administrators can see network-wide peer status; users can see status only for their own devices.
- **Network access control:** Service administrators can grant or revoke individual access. Organization owners and admins manage organization-owned networks and access. Organization membership grants access only to that organization's shared resources; a user or device receives no access to unrelated resources merely by having an account.
- **Universal client compatibility:** Every official or third-party client that implements the standard WireGuard protocol can connect using the device's exported configuration. The product adds no proprietary protocol extensions and does not require its own client.
- **Product coverage:** The product aims to combine approachable setup and peer administration found in wg-easy and WGDashboard with multi-network management found in Netmaker, organization membership and shared resources, and identity-based access control found in Firezone.

**Non-goals:**
- Implementing a VPN protocol other than WireGuard.
- Requiring a proprietary client application to establish a WireGuard connection.
- Requiring use of a vendor-hosted control plane; the service is self-hosted.

**Data sources:**
- Administrators provide network, gateway, route, and access-policy information.
- Administrators and users provide account and device enrollment information.
- WireGuard gateways provide peer and connection state.

### Roles & permissions

- **Service administrator:** Manages the installation, all accounts, networks, gateways, routes, assignments, and devices; can retrieve connection material for support and administration.
- **VPN user:** Manages their account and own devices, obtains connection material for those devices, and views only their assigned networks and device status.
- **Organization owner:** Owns an organization, manages its settings and members, controls its shared VPN resources, and may transfer ownership or delete the organization.
- **Organization admin:** Manages organization settings, members, networks, and access, but cannot transfer ownership or delete the organization.
- **Organization member:** Uses organization-shared VPN resources and manages their own account and devices; cannot administer the organization or other members' devices.
- **Unauthenticated visitor:** Can reach only public product information and account-entry flows; cannot view network, account, device, or configuration data.

### Data model & sensitivity

- **Account:** A person's identity, contact details, account status, and authentication state. Authentication and recovery information is sensitive.
- **Organization:** A team identity with a name, unique URL-safe identifier, profile details, and shared VPN resources. Membership and private organization information are sensitive.
- **Membership:** A user's relationship to an organization and their organization role. Membership determines access to organization-shared networks and resources.
- **Network:** A named VPN network, its IPv4 and IPv6 ranges, routes, and access rules. Network topology and access rules are sensitive operational data.
- **Gateway:** A WireGuard server associated with one or more networks, including its reachable endpoint and health state. Endpoint and topology details are sensitive.
- **Device:** A user's enrolled client peer, its public identity, assigned addresses, status, and connection information. Device identity and connection history are sensitive.
- **Connection material:** The configuration or QR representation needed for one device to connect. Treat it as a credential; it is available only to the device owner and authorized administrators.
- **Access assignment:** The relationship granting an account, organization, or device access to a network or resource. It is security-sensitive and must be visible only to the affected user, authorized organization members, and administrators.

**Business rules:**
- A device belongs to one account and may connect only to networks assigned to that account.
- A VPN network is owned by the service or by one organization. Organization-owned networks and their access rules are shared resources of that organization.
- An active organization member may use organization-shared networks and resources. Removing or suspending a membership revokes that user's organization-derived access without changing the user's personal account or devices.
- Each organization has one owner. Owners may transfer ownership; only owners may delete the organization. Organization admins may manage members and shared resources but may not transfer ownership or delete the organization. Members cannot administer the organization or other members' devices.
- Organization members may invite or add other registered users according to the organization membership rules in AI.md PART 35; only active membership grants access to shared resources.
- No two active devices in the same network may have conflicting addresses or peer identities.
- Disabling an account, device, or access assignment prevents that account or device from using the affected VPN access.
- Removing a device revokes its VPN access and its connection material.
- IPv4 and IPv6 assignments are independently valid; a device may use either family or both according to its network assignment.
- A user's account does not grant access to another user's devices, configuration, or connection state.

### Trust boundaries & external services

- The service administrator and their authenticated administrative actions are trusted to define networks and grant access.
- Account holders are authenticated but are not trusted with other users' data or administrative controls.
- Organization members are trusted only within the resources and role permissions of their organization; one organization's members are untrusted by other organizations.
- Internet requests, submitted account details, and device enrollment data are untrusted until validated.
- Gateways and their reported status are separate network components; a gateway's status does not grant a user additional permissions.
- Standard WireGuard clients are external clients. They receive only the connection material for their own enrolled device.
- No external identity provider, hosted control plane, or third-party data service is required by this product definition.

### Threat model & abuse cases

- **Assets:** Account credentials and recovery data, device connection material, network topology, access assignments, gateway controls, and audit-relevant account and device actions.
- **Attacker goals:** Take over an account, obtain another user's configuration, enroll an unauthorized device, gain access to an unassigned network, or disrupt a gateway or its peers.
- **Cross-account access:** A user attempts to read or change another user's account, devices, connection material, or status. The product must enforce per-user ownership boundaries.
- **Cross-organization access:** A member attempts to read another organization's private network details, membership, or access rules, or use resources after membership is revoked. The product must enforce organization boundaries and promptly revoke membership-derived access.
- **Organization role escalation:** An organization admin or member attempts to transfer ownership, delete an organization, grant themselves a higher role, or administer another member's private devices. The product must enforce the owner/admin/member boundaries.
- **Invitation abuse:** A user attempts to invite an unauthorized identity, reuse an invitation, or retain access after removal. The product must validate invitations and membership state before granting organization access.
- **Privilege escalation:** A user attempts to grant themselves network access, change routes or policies, or invoke administrative operations. Only administrators may change service-wide network and access settings.
- **Credential theft or replay:** A stolen configuration or session could be used to impersonate a user or device. The product must allow affected accounts and devices to be disabled and their access revoked.
- **Abuse of public account flows:** Automated registration, login, or invitation attempts may be used for account enumeration, credential guessing, or resource exhaustion. The product must protect these flows and avoid exposing whether an account exists.
- **Malformed network input:** Invalid or conflicting addresses, routes, or device identities could disrupt connectivity or expose unintended destinations. The product must reject invalid or conflicting network assignments before they take effect.

### Security decisions & exceptions

- Device connection material is a credential and must never be disclosed to another user.
- No product-specific security exception or trust of an external identity provider is defined.

### API routes

The following are product-defined routes in addition to the routes provided by AI.md:

Organization creation, profiles, membership, and invitations use the routes and permission rules defined by AI.md PART 35. Organizations are presented as teams in user-facing copy where appropriate. This product adds no alternate organization route scheme.

- `GET /api/{api_version}/vpn/networks`: Authenticated administrator; list all networks with address families, gateway summaries, routes, and health. VPN users receive only individually assigned networks and networks shared with their active organizations.
- `POST /api/{api_version}/vpn/networks`: Service administrator or owner/admin of the owning organization; create a network from its name, address ranges, and routes, with optional organization ownership; return the created network.
- `GET /api/{api_version}/vpn/networks/{network_id}`: Service administrator, authorized organization member, or individually assigned user; return the network details visible to that caller.
- `PATCH /api/{api_version}/vpn/networks/{network_id}`: Service administrator or owner/admin of the owning organization; update the network name, address ranges, and routes; return the updated network.
- `DELETE /api/{api_version}/vpn/networks/{network_id}`: Service administrator or owner of the owning organization; remove a network and revoke its associated access; return the removal result.
- `GET /api/{api_version}/vpn/networks/{network_id}/gateways`: Administrator; list gateways assigned to the network with health state.
- `POST /api/{api_version}/vpn/networks/{network_id}/gateways`: Administrator; register a gateway for the network; return its identity and status.
- `GET /api/{api_version}/vpn/networks/{network_id}/access`: Service administrator or owner/admin of the owning organization; list individual, organization, and device access assignments for the network.
- `PUT /api/{api_version}/vpn/networks/{network_id}/access/{user_id}`: Service administrator or owner/admin of the owning organization; grant or update the user's individual access to the network and selected resources; return the assignment.
- `DELETE /api/{api_version}/vpn/networks/{network_id}/access/{user_id}`: Service administrator or owner/admin of the owning organization; revoke that user's individual network access; return the revocation result.
- `GET /api/{api_version}/vpn/devices`: Authenticated user; list the caller's devices and visible connection state.
- `POST /api/{api_version}/vpn/devices`: Authenticated user; enroll a device on a network assigned individually or through the caller's active organization membership; return the device and its connection material.
- `GET /api/{api_version}/vpn/devices/{device_id}`: Device owner or administrator; return device details and connection state.
- `PATCH /api/{api_version}/vpn/devices/{device_id}`: Device owner or administrator; update the device's user-editable details; return the updated device.
- `POST /api/{api_version}/vpn/devices/{device_id}/disable`: Device owner or administrator; disable the device's VPN access; return its new status.
- `POST /api/{api_version}/vpn/devices/{device_id}/enable`: Device owner or administrator; re-enable the device if its owner remains authorized; return its new status.
- `DELETE /api/{api_version}/vpn/devices/{device_id}`: Device owner or administrator; remove the device and revoke its access; return the removal result.
- `GET /api/{api_version}/vpn/devices/{device_id}/config`: Device owner or administrator; retrieve that device's WireGuard configuration.
- `GET /api/{api_version}/vpn/devices/{device_id}/qr`: Device owner or administrator; retrieve a QR representation of that device's connection configuration.
