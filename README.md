<div align="center">

# Containerized Zero-Trust VPN Gateway & Traffic Inspection Lab

**A Docker Compose-based site-to-site WireGuard VPN lab with firewall enforcement, network isolation, and encrypted traffic inspection.**

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![WireGuard](https://img.shields.io/badge/WireGuard-VPN-88171A?style=for-the-badge&logo=wireguard&logoColor=white)](https://www.wireguard.com/)
[![Linux](https://img.shields.io/badge/Linux-Networking-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.kernel.org/)
[![Alpine Linux](https://img.shields.io/badge/Alpine-Linux-0D597F?style=for-the-badge&logo=alpinelinux&logoColor=white)](https://www.alpinelinux.org/)
[![iptables](https://img.shields.io/badge/Firewall-iptables-333333?style=for-the-badge)](https://www.netfilter.org/)
[![tcpdump](https://img.shields.io/badge/Traffic_Analysis-tcpdump-4B5563?style=for-the-badge)](https://www.tcpdump.org/)

[![Stars](https://img.shields.io/github/stars/Jigar13Launch/containerized-zero-trust-vpn-lab?style=flat&logo=github)](https://github.com/Jigar13Launch/containerized-zero-trust-vpn-lab/stargazers)
[![Forks](https://img.shields.io/github/forks/Jigar13Launch/containerized-zero-trust-vpn-lab?style=flat&logo=github)](https://github.com/Jigar13Launch/containerized-zero-trust-vpn-lab/network/members)
[![Issues](https://img.shields.io/github/issues/Jigar13Launch/containerized-zero-trust-vpn-lab?style=flat&logo=github)](https://github.com/Jigar13Launch/containerized-zero-trust-vpn-lab/issues)
[![Last Commit](https://img.shields.io/github/last-commit/Jigar13Launch/containerized-zero-trust-vpn-lab?style=flat&logo=git)](https://github.com/Jigar13Launch/containerized-zero-trust-vpn-lab/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/Jigar13Launch/containerized-zero-trust-vpn-lab?style=flat&logo=github)](https://github.com/Jigar13Launch/containerized-zero-trust-vpn-lab)

</div>

---

## Overview

This project builds a two-site, Docker Compose-based site-to-site VPN lab using **WireGuard**, **Alpine Linux test clients**, and **iptables** firewall policies.

Two isolated Docker bridge networks represent separate sites. A WireGuard gateway in each site establishes an authenticated, encrypted tunnel over a dedicated Docker transport network. Gateway firewall rules restrict inter-site forwarding, block Telnet, permit selected traffic, and drop other forwarded traffic by default.

The lab also demonstrates packet inspection at two different points:
- The transport bridge, where encrypted WireGuard UDP packets are visible.
- The `wg0` interface, where the original IP packets are visible after tunnel decryption.

> **Scope note:** This is a Zero-Trust-inspired networking lab. A WireGuard tunnel and firewall ACLs demonstrate authenticated encrypted connectivity and network-level access control, but do not by themselves constitute a complete Zero Trust architecture. A production design would also need identity-aware authorization, device posture checks, centralized policy, logging, monitoring, and key lifecycle management.

## Lab objectives

- Create two isolated Docker bridge networks representing Site A and Site B.
- Deploy one WireGuard gateway in each site.
- Connect both gateways through a dedicated Docker transport network.
- Configure WireGuard public-key peer authentication and site-to-site routing.
- Deploy Alpine test clients in both sites.
- Apply gateway `iptables` rules to:
  - Deny Telnet (TCP/23) between sites.
  - Allow `ESTABLISHED,RELATED` traffic.
  - Allow ICMP for connectivity testing.
  - Allow TCP ports 80 and 443.
  - Drop all other forwarded traffic by default.
- Verify client-to-client connectivity.
- Capture encrypted WireGuard UDP traffic on the transport bridge.
- Capture original ICMP packets on the decrypted `wg0` interface.

## Architecture

```mermaid
flowchart LR
    subgraph SiteA["Site A · 172.28.1.0/24"]
        ClientA["Alpine Client A<br/>172.28.1.10"]
        GWA["Gateway A<br/>LAN: 172.28.1.254<br/>wg0: 10.200.0.1"]
        ClientA --> GWA
    end

    subgraph Transport["Docker VPN transport · 172.28.3.0/24"]
        GWA <-->|"WireGuard · UDP/51820<br/>Encrypted tunnel"| GWB
    end

    subgraph SiteB["Site B · 172.28.2.0/24"]
        GWB["Gateway B<br/>LAN: 172.28.2.254<br/>wg0: 10.200.0.2"]
        ClientB["Alpine Client B<br/>172.28.2.10"]
        GWB --> ClientB
    end
```

### Logical traffic flow

1. Client A sends an IP packet toward Client B.
2. Gateway A routes the packet through `wg0`.
3. WireGuard encapsulates and encrypts the packet.
4. The encrypted packet crosses the Docker transport network using UDP port `51820`.
5. Gateway B authenticates the peer and decrypts the packet.
6. Gateway B forwards the original packet to Client B, subject to firewall policy.

The transport capture shows the outer UDP packets and gateway endpoint addresses. The `wg0` capture shows the inner IP packet after decryption. The outer UDP headers remain visible; the encapsulated traffic is protected by WireGuard.

## Network addressing plan

| Component | Interface | IP address | Purpose |
|---|---|---|---|
| Docker Site A | Host bridge | `172.28.1.1/24` | Site A bridge gateway |
| Alpine Client A | `eth0` | `172.28.1.10/24` | Site A test client |
| WireGuard Gateway A | `eth0` | `172.28.1.254/24` | Site A LAN interface |
| Docker Site B | Host bridge | `172.28.2.1/24` | Site B bridge gateway |
| Alpine Client B | `eth0` | `172.28.2.10/24` | Site B test client |
| WireGuard Gateway B | `eth0` | `172.28.2.254/24` | Site B LAN interface |
| Docker transport | Host bridge | `172.28.3.1/24` | VPN transport network |
| Gateway A | `eth1` | `172.28.3.10/24` | Transport endpoint |
| Gateway B | `eth1` | `172.28.3.2/24` | Transport endpoint |
| Gateway A | `wg0` | `10.200.0.1/30` | VPN tunnel |
| Gateway B | `wg0` | `10.200.0.2/30` | VPN tunnel |

**Docker bridge note:** Docker normally reserves `.1` in each bridge subnet for the host-side bridge interface. Gateway A therefore uses `172.28.3.10`, not `172.28.3.1`, on the transport network.

## Technology stack and prerequisites

- Kali Linux or another Linux host with Docker Engine.
- Docker Compose standalone command (`docker-compose`).
- WireGuard kernel support and `/dev/net/tun`.
- `tcpdump` on the host for transport capture.
- Internet access to pull container images.

Check the tools:

```bash
docker --version
docker-compose --version
wg --version
ip -br -4 addr
which tcpdump
```

In the original lab environment, the available Compose command was `docker-compose version 2.40.3-3`; `docker compose` was not available. Commands below therefore use `sudo docker` and `sudo docker-compose`.

Create the project directory:

```bash
mkdir -p ~/zero-trust-vpn-lab
cd ~/zero-trust-vpn-lab
```

## Deployment guide

### 1. Create the Docker Compose deployment

Create `docker-compose.yml`:

```yaml
services:
  vpn_gateway_a:
    image: lscr.io/linuxserver/wireguard:latest
    container_name: vpn-gateway-a
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    devices:
      - /dev/net/tun:/dev/net/tun
    sysctls:
      net.ipv4.conf.all.src_valid_mark: "1"
      net.ipv4.ip_forward: "1"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Kolkata
    volumes:
      - ./wg_config_a:/config
      - /lib/modules:/lib/modules:ro
    networks:
      site_a_net:
        ipv4_address: 172.28.1.254
      vpn_transport:
        ipv4_address: 172.28.3.10
    restart: unless-stopped

  vpn_gateway_b:
    image: lscr.io/linuxserver/wireguard:latest
    container_name: vpn-gateway-b
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    devices:
      - /dev/net/tun:/dev/net/tun
    sysctls:
      net.ipv4.conf.all.src_valid_mark: "1"
      net.ipv4.ip_forward: "1"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Kolkata
    volumes:
      - ./wg_config_b:/config
      - /lib/modules:/lib/modules:ro
    networks:
      site_b_net:
        ipv4_address: 172.28.2.254
      vpn_transport:
        ipv4_address: 172.28.3.2
    restart: unless-stopped

networks:
  site_a_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.1.0/24

  site_b_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.2.0/24

  vpn_transport:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.3.0/24
```

Validate the Compose file:

```bash
sudo docker-compose config
```

Expected: Compose prints the normalized configuration without a YAML or configuration error.

Create the configuration directories and protect the key directory:

```bash
mkdir -p wg_config_a/wg_confs wg_config_b/wg_confs keys
chmod 700 keys
umask 077
```

### 2. Generate WireGuard keys

Generate a separate key pair for each gateway:

```bash
wg genkey | tee keys/gateway_a_private.key | wg pubkey > keys/gateway_a_public.key
wg genkey | tee keys/gateway_b_private.key | wg pubkey > keys/gateway_b_public.key

chmod 600 keys/gateway_a_private.key keys/gateway_b_private.key
chmod 644 keys/gateway_a_public.key keys/gateway_b_public.key
```

Display only public keys:

```bash
cat keys/gateway_a_public.key
cat keys/gateway_b_public.key
```

**Security:** Never commit private keys to GitHub. Public keys can be shared in peer configuration; private keys must remain secret.

Add these entries to `.gitignore`:

```gitignore
keys/
wg_config_a/
wg_config_b/
.env
```

Generated configuration files contain private keys and are excluded from the repository by default. For a reproducible public example, publish sanitized templates with placeholders, not live secrets.

### 3. Configure WireGuard

Create Gateway A configuration:

```bash
cat > wg_config_a/wg_confs/wg0.conf <<EOF
[Interface]
Address = 10.200.0.1/30
ListenPort = 51820
PrivateKey = $(cat keys/gateway_a_private.key)

[Peer]
PublicKey = $(cat keys/gateway_b_public.key)
Endpoint = 172.28.3.2:51820
AllowedIPs = 10.200.0.2/32, 172.28.2.0/24
PersistentKeepalive = 25
EOF
```

Create Gateway B configuration:

```bash
cat > wg_config_b/wg_confs/wg0.conf <<EOF
[Interface]
Address = 10.200.0.2/30
ListenPort = 51820
PrivateKey = $(cat keys/gateway_b_private.key)

[Peer]
PublicKey = $(cat keys/gateway_a_public.key)
Endpoint = 172.28.3.10:51820
AllowedIPs = 10.200.0.1/32, 172.28.1.0/24
PersistentKeepalive = 25
EOF
```

Protect the configuration files:

```bash
chmod 600 wg_config_a/wg_confs/wg0.conf
chmod 600 wg_config_b/wg_confs/wg0.conf
```

Review the configuration without printing private keys:

```bash
grep -v 'PrivateKey' wg_config_a/wg_confs/wg0.conf
grep -v 'PrivateKey' wg_config_b/wg_confs/wg0.conf
```

**Peer configuration notes:**

- Gateway A's peer endpoint is Gateway B at `172.28.3.2:51820`.
- Gateway B's peer endpoint is Gateway A at `172.28.3.10:51820`.
- `AllowedIPs` identifies the remote tunnel address and remote site subnet.
- `PersistentKeepalive = 25` sends periodic keepalive packets to maintain peer reachability through network devices.

### 4. Start the VPN gateways

Start both gateways:

```bash
sudo docker-compose up -d
```

Check container status and startup logs:

```bash
sudo docker ps
sudo docker logs vpn-gateway-a
sudo docker logs vpn-gateway-b
```

Successful startup messages observed in the lab included:

```text
**** Client mode selected. ****
**** Found WG conf /config/wg_confs/wg0.conf, adding to list ****
**** Activating tunnel /config/wg_confs/wg0.conf ****
[#] ip link add dev wg0 type wireguard
[#] wg addconf wg0 /dev/fd/63
[#] ip link set mtu 1420 up dev wg0
**** All tunnels are now active ****
```

Check interfaces:

```bash
sudo docker exec vpn-gateway-a ip -br addr
sudo docker exec vpn-gateway-b ip -br addr
```

Expected key addresses:

**Gateway A**

```text
eth0  172.28.1.254/24
eth1  172.28.3.10/24
wg0   10.200.0.1/30
```

**Gateway B**

```text
eth0  172.28.2.254/24
eth1  172.28.3.2/24
wg0   10.200.0.2/30
```

Check IPv4 forwarding:

```bash
sudo docker exec vpn-gateway-a sysctl net.ipv4.ip_forward
sudo docker exec vpn-gateway-b sysctl net.ipv4.ip_forward
```

Expected:

```text
net.ipv4.ip_forward = 1
```

### 5. Verify the WireGuard handshake

Run:

```bash
sudo docker exec vpn-gateway-a wg show
sudo docker exec vpn-gateway-b wg show
```

A successful peer status should show a recent handshake, the expected endpoint, allowed IPs, and transfer counters. Handshake time and transfer counters change as the lab runs.

Test the tunnel addresses:

```bash
sudo docker exec vpn-gateway-a ping -c 4 10.200.0.2
sudo docker exec vpn-gateway-b ping -c 4 10.200.0.1
```

Observed result for both tunnel-address tests:

```text
4 packets transmitted, 4 packets received, 0% packet loss
```

### 6. Deploy Alpine test clients

Pull Alpine:

```bash
sudo docker pull alpine:latest
```

Create the two clients with `NET_ADMIN`, which is required to add the static routes:

```bash
sudo docker run -dit --name alpine-client-a --cap-add NET_ADMIN \
  --network zero-trust-vpn-lab_site_a_net --ip 172.28.1.10 \
  alpine:latest sleep infinity

sudo docker run -dit --name alpine-client-b --cap-add NET_ADMIN \
  --network zero-trust-vpn-lab_site_b_net --ip 172.28.2.10 \
  alpine:latest sleep infinity
```

If the clients already exist and are running, do not recreate them unnecessarily.

Verify client addresses:

```bash
sudo docker exec alpine-client-a ip -br addr
sudo docker exec alpine-client-b ip -br addr
```

Expected:

```text
alpine-client-a: 172.28.1.10/24
alpine-client-b: 172.28.2.10/24
```

### 7. Add routes on the Alpine clients

The clients need routes for the remote site subnet through their local WireGuard gateway:

```bash
sudo docker exec alpine-client-a ip route add 172.28.2.0/24 via 172.28.1.254
sudo docker exec alpine-client-b ip route add 172.28.1.0/24 via 172.28.2.254
```

Inspect routes:

```bash
sudo docker exec alpine-client-a ip route
sudo docker exec alpine-client-b ip route
```

**Persistence note:** These routes were added manually inside the running client containers. They are lost if the containers are recreated. Re-run the route commands after recreating the clients, or add a startup script/entrypoint for a persistent deployment.

### 8. Configure the firewall on Gateway A

The rules are deliberately ordered so Telnet is dropped before established/related traffic is accepted.

```bash
sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p tcp --dport 23 -j DROP

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p tcp --sport 23 -j DROP

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p tcp --dport 23 -j DROP

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p tcp --sport 23 -j DROP

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p icmp -j ACCEPT

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p icmp -j ACCEPT

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p tcp -m multiport --dports 80,443 -j ACCEPT

sudo docker exec vpn-gateway-a iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p tcp -m multiport --dports 80,443 -j ACCEPT

sudo docker exec vpn-gateway-a iptables -P FORWARD DROP
```

### 9. Configure the firewall on Gateway B

```bash
sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p tcp --dport 23 -j DROP

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p tcp --sport 23 -j DROP

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p tcp --dport 23 -j DROP

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p tcp --sport 23 -j DROP

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p icmp -j ACCEPT

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p icmp -j ACCEPT

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i eth0 -o wg0 -s 172.28.2.0/24 -d 172.28.1.0/24 \
  -p tcp -m multiport --dports 80,443 -j ACCEPT

sudo docker exec vpn-gateway-b iptables -A FORWARD \
  -i wg0 -o eth0 -s 172.28.1.0/24 -d 172.28.2.0/24 \
  -p tcp -m multiport --dports 80,443 -j ACCEPT

sudo docker exec vpn-gateway-b iptables -P FORWARD DROP
```

Inspect firewall rules and counters:

```bash
sudo docker exec vpn-gateway-a iptables -L FORWARD -n -v --line-numbers
sudo docker exec vpn-gateway-b iptables -L FORWARD -n -v --line-numbers
```

Gateway B uses the source and destination subnets reversed for its local/remote site directions.

### 10. Test site-to-site connectivity

Ping from Client A to Client B:

```bash
sudo docker exec alpine-client-a ping -c 4 172.28.2.10
```

Ping from Client B to Client A:

```bash
sudo docker exec alpine-client-b ping -c 4 172.28.1.10
```

Both directions completed successfully in the lab with **zero packet loss**.

### 11. Test Telnet blocking

Check that Netcat exists:

```bash
sudo docker exec alpine-client-a which nc
sudo docker exec alpine-client-b which nc
```

Start a temporary listener on TCP port 23 in Client B:

```bash
sudo docker exec -d alpine-client-b sh -c 'nc -l -p 23'
```

Attempt a connection from Client A:

```bash
sudo docker exec alpine-client-a nc -z -w 3 172.28.2.10 23
```

The command returned no success message. The firewall counter confirmed that the packets were dropped.

Inspect counters:

```bash
sudo docker exec vpn-gateway-a iptables -L FORWARD -n -v --line-numbers
sudo docker exec vpn-gateway-b iptables -L FORWARD -n -v --line-numbers
```

Observed relevant Gateway A counter after the Telnet test:

```text
3 packets, 180 bytes matched the TCP destination-port 23 DROP rule.
```

Gateway B's Telnet counters remained zero because Gateway A dropped the connection before it reached Site B.

### 12. Capture encrypted WireGuard transport traffic

Identify the host-side Docker bridge for the transport network:

```bash
ip -br -4 addr | grep '172.28.3.1'
```

The original lab observed:

```text
br-ae57ae1b692c  UP  172.28.3.1/24
```

The bridge name is environment-specific. Use the interface name returned by your own command.

Capture UDP port `51820`:

```bash
sudo tcpdump -ni br-ae57ae1b692c 'udp port 51820'
```

While `tcpdump` is running, generate traffic:

```bash
sudo docker exec alpine-client-a ping -c 5 172.28.2.10
```

The capture showed UDP packets between:

```text
Gateway A: 172.28.3.10:51820
Gateway B: 172.28.3.2:51820
```

This is the outer WireGuard UDP transport. The capture does not display the original ICMP payload as readable ICMP packets on this transport interface.

Stop the capture with `Ctrl+C`.

### 13. Capture decrypted traffic on wg0

The LinuxServer WireGuard image used in the lab did not include `tcpdump`. Use a temporary diagnostic container sharing Gateway A's network namespace:

```bash
sudo docker run --rm -it \
  --network container:vpn-gateway-a \
  --cap-add NET_RAW \
  --cap-add NET_ADMIN \
  nicolaka/netshoot \
  tcpdump -ni wg0 icmp
```

In a second terminal, generate traffic:

```bash
sudo docker exec alpine-client-a ping -c 5 172.28.2.10
```

The tunnel-interface capture showed the original inner traffic:

```text
IP 172.28.1.10 > 172.28.2.10: ICMP echo request
IP 172.28.2.10 > 172.28.1.10: ICMP echo reply
```

This demonstrates that the original inner IP traffic is visible on the WireGuard interface after decryption. The transport capture and tunnel-interface capture together demonstrate encapsulation and encryption.

Stop the diagnostic capture with `Ctrl+C`. Because the container was started with `--rm`, it is removed automatically when stopped.

## Verification results

| Requirement | Verification | Result |
|---|---|---|
| Docker Compose gateways | Both gateway containers running | PASS |
| Separate site networks | Site A and Site B bridge networks | PASS |
| WireGuard tunnel | Peer handshake and transfer counters | PASS |
| Tunnel reachability | Gateway tunnel IP pings | PASS |
| Alpine clients | Client A and Client B deployed | PASS |
| Static routing | Client routes point to local gateways | PASS |
| Site-to-site connectivity | Bidirectional client ping | PASS |
| Telnet policy | TCP/23 attempt dropped | PASS |
| Stateful firewall | `ESTABLISHED,RELATED` accept rule present | PASS |
| Least-privilege forwarding | ICMP and TCP 80/443 explicitly permitted | PASS |
| Default-deny forwarding | `FORWARD` policy is DROP | PASS |
| Encrypted transport inspection | UDP/51820 captured on transport bridge | PASS |
| Decrypted tunnel inspection | ICMP captured on `wg0` | PASS |

## Troubleshooting commands

**Container status**

```bash
sudo docker ps -a
sudo docker-compose ps
```

**Gateway logs**

```bash
sudo docker logs --tail 100 vpn-gateway-a
sudo docker logs --tail 100 vpn-gateway-b
```

**WireGuard status**

```bash
sudo docker exec vpn-gateway-a wg show
sudo docker exec vpn-gateway-b wg show
```

**Routes**

```bash
sudo docker exec vpn-gateway-a ip route
sudo docker exec vpn-gateway-b ip route
sudo docker exec alpine-client-a ip route
sudo docker exec alpine-client-b ip route
```

**Firewall rules and counters**

```bash
sudo docker exec vpn-gateway-a iptables -L FORWARD -n -v --line-numbers
sudo docker exec vpn-gateway-b iptables -L FORWARD -n -v --line-numbers
```

## Cleanup

Run these commands only when you are finished with the lab. They remove the lab containers and Compose-created networks.

Stop and remove the Compose gateways and networks:

```bash
sudo docker-compose down
```

Remove the Alpine test clients:

```bash
sudo docker rm -f alpine-client-a alpine-client-b
```

Optionally remove downloaded diagnostic and Alpine images:

```bash
sudo docker image rm nicolaka/netshoot:latest alpine:latest
```

Remove local key/config files only if you no longer need them:

```bash
rm -rf keys wg_config_a wg_config_b
```

Do not remove unrelated Docker networks or containers from other projects.

## GitHub repository structure

Suggested repository layout:

```text
containerized-zero-trust-vpn-lab/
├── README.md
├── docker-compose.yml
├── .gitignore
└── docs/
    └── screenshots/
        ├── wireguard-handshake.png
        ├── firewall-rules.png
        ├── telnet-blocked.png
        ├── encrypted-udp-capture.png
        └── decrypted-wg0-capture.png
```

Before pushing, make sure private keys and live WireGuard configurations are excluded:

```bash
git status --short
git check-ignore keys/gateway_a_private.key
git check-ignore wg_config_a/wg_confs/wg0.conf
```

Initialize and push (replace the remote URL with your own GitHub repository URL):

```bash
git init
git add README.md docker-compose.yml .gitignore docs/
git commit -m "Add containerized WireGuard zero-trust VPN lab"
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```

Never commit private keys, passwords, or unredacted secret configuration files.

## What I learned

- Building isolated Docker bridge networks for separate sites.
- Deploying and configuring WireGuard gateways.
- Generating and managing WireGuard public/private key pairs.
- Configuring site-to-site routing with `AllowedIPs`.
- Enabling IPv4 forwarding in Linux gateway containers.
- Applying stateful firewall policies with `iptables`.
- Implementing explicit allow rules and default-deny forwarding.
- Verifying VPN handshakes and tunnel connectivity.
- Testing inter-site connectivity and Telnet blocking.
- Inspecting encrypted UDP transport traffic with `tcpdump`.
- Inspecting decrypted packets on the WireGuard `wg0` interface.
- Managing containerized networking labs and troubleshooting routes and firewall counters.

## Future improvements

- Persist firewall rules across gateway container restarts.
- Automate client route configuration using startup scripts or entrypoints.
- Add centralized logging and monitoring for gateway and firewall events.
- Add identity-aware authorization and device posture checks to move closer to a complete Zero Trust architecture.
- Add key rotation and lifecycle management.
- Add automated lab deployment and verification scripts.
- Add additional sites and test more granular network policies.

## Author

**Jigar Kalariya**

- GitHub: [@Jigar13Launch](https://github.com/Jigar13Launch)
- LinkedIn: [Jigar Kalariya](https://www.linkedin.com/in/jigar-kalaria-b364ab76/)

---

<div align="center">

**If you found this project useful, consider giving it a ⭐ on GitHub.**

</div>
