# Node64

Node64 provides reverse proxy, DNS and dynamic DNS services through PROXY64, DNS64 and DynDNS64. Configure services in the Node64 web interface.

## Networking

The add-on uses host networking so services can bind directly to the Home Assistant host. Ensure the following ports are available for the modules you enable.

| Port | Protocol | Purpose |
| --- | --- | --- |
| 80 | TCP | HTTP proxy and certificate validation |
| 443 | TCP | HTTPS proxy |
| 443 | UDP | Optional direct HTTP/3 (QUIC) for PROXY64 |
| 53 | TCP and UDP | DNS64 |
| 8080 | TCP | Node64 administration |

Keep the administration port and DNS service restricted to trusted networks. For direct public access, forward only the ports and protocols you intend to use. With CDN64 tunnel modes 1 or 2, no inbound router port forwards are required. Allow outbound UDP or TCP connectivity to the CDN64 servers on port 7844 or 443. Configure clients or your router to use the Home Assistant host as DNS if you want to use DNS64.

## VPN64 permissions

The add-on requests the Linux `NET_ADMIN` capability so VPN64 can create kernel WireGuard interfaces. Home Assistant declares this capability under `privileged` in the add-on manifest. Full privileged mode and Docker socket access are not required.

With host networking, this capability allows Node64 to modify network interfaces, routes and firewall rules on the Home Assistant host. Enable and configure VPN64 deliberately, especially routes that could affect DNS or proxy connectivity. Installing the add-on does not itself configure a VPN server or host forwarding.

Install version `1.7.30-2` or later to receive this permission. Updating recreates the container and briefly interrupts services.

## Web interface and ingress

Use the add-on’s Open Web UI button to access Node64 on port 8080. Home Assistant ingress is not enabled because Node64 has not been verified to support the ingress URL prefix and proxy authentication model. Protect access to the administration interface at the network level.

## Data and backups

Node64 stores its persistent data in the add-on’s `/data` directory. Back up the add-on before updates or migration. Do not publish configuration exports, credentials or certificate private keys. Obtain certificates through Node64’s certificate management as needed.

## Updates

Home Assistant shows available Node64 updates on the add-on page. Back up the add-on before installing an update. Images are available for amd64 and aarch64.
