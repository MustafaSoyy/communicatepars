# Security and deployment

CommunicatePars is a local-network prototype, not an internet-facing service.

- Device-control and system-management HTTP routes are restricted to direct loopback connections. Do not place a reverse proxy in front of the server: a local proxy can make remote clients appear local.
- The file-sharing routes are still intentionally available to LAN clients without authentication. Use only a trusted private network, avoid sensitive files, and disable the service when not needed.
- Never forward TCP port 5050 to the internet. Restrict inbound traffic using the host firewall.
- Replace the default hotspot password with a strong, unique value using the supported environment configuration.
- Authenticated device pairing, CSRF protection, and encrypted transport remain future work. Loopback restriction alone does not establish full security.

## Reporting

Report security concerns privately through GitHub's private vulnerability reporting feature if available. Do not include live credentials, private files, or device identifiers in public issues.
