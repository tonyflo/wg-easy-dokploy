# WG-Easy for Dokploy

This is the WG-Easy Docker Compose file used in my Dokploy tutorial:

https://tonyteaches.tech/install-dokploy-on-vps/

WG-Easy is a self-hosted WireGuard VPN dashboard. It is different from a normal web app because it needs to run a web dashboard and route VPN traffic.

This Compose file is based on the official WG-Easy example, with a small networking adjustment so the dashboard can use a Dokploy domain while the VPN connection keeps working correctly.

Follow the full tutorial above for the complete setup steps.
