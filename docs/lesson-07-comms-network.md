# Lesson 7: The Comms Network (Networking & SSH Hardening)

**Goal:** Learn how the Batcomputer talks to the outside world, how to troubleshoot it layer by layer, and how to lock down the one door into it: SSH.

**Files added:** `scripts/net-report.sh`, `config/10-batcomputer-hardening.conf`

---

## 1. Mapping the Comms Network

First I looked at how the Batcomputer sits on the network.

```bash
ip -br addr
ip route
ip neigh
hostname -I
```

- The VM's interface is `ens33` at `172.16.169.129/24`.
- The default gateway is `172.16.169.2` (VMware's NAT gateway).
- `ip neigh` shows the other devices my VM has talked to on the local network.

![ip output](../scripts/images/lesson7-ip-route.png)

**Real world:** This is the first thing a sysadmin checks on any server: what's my IP, who is my gateway, and who is next to me on the network.

---

## 2. Troubleshooting layer by layer

When something is "down," I test one layer at a time instead of guessing.

```bash
ping -c 3 $GW          # can I reach my gateway?
ping -c 3 1.1.1.1      # can I reach the internet by IP?
ping -c 3 ubuntu.com   # can I resolve names?
resolvectl query ubuntu.com
```

All three pings had 0% loss, and DNS answered in about 2.7 ms. If a step had failed, it would tell me which layer is broken: gateway, routing, or DNS.

![ping ladder](../scripts/images/lesson7-layer-tests.png)

**Real world:** "The internet is down" can mean a dead link, a bad route, or broken DNS. This ladder finds the layer in a minute.

---

## 3. What's listening

```bash
sudo ss -tulpn
```

The only service listening on the network is **sshd on port 22**. DNS (`systemd-resolved`) and time sync (`chronyd`) are bound to loopback only. There was also one temporary UDP listener from `tracepath`, which disappeared and doesn't show up in later reports.

![listening ports](../scripts/images/lesson7-listening-ports.png)

**Real world:** Every open port is attack surface. Auditing listeners is a basic hardening step.

---

## 4. Firewall (UFW)

UFW started out inactive. I set a default-deny policy for incoming traffic and **allowed SSH before turning the firewall on** so I wouldn't lock myself out.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw logging low
sudo ufw enable
sudo ufw status verbose
```

![ufw setup](../scripts/images/lesson7-ufw-status.png)

---

## 5. Timeout vs. refused

I ran a tiny web server on port 8080 and tested it from my PC with `curl`, three ways:

| Situation | curl result | What it means |
|---|---|---|
| Server running, port 8080 blocked by UFW | `Connection timed out` (error 28) | Firewall silently dropped the packets |
| Port 8080 allowed, server running | `Batcomputer web demo` | Everything works |
| Port 8080 allowed, server stopped | `Failed to connect ... Could not connect to server` (error 7), instantly | The host is reachable, but nothing is listening |

![timeout vs refused](../scripts/images/lesson7-timeout-vs-refused.png)

**Real world:** A timeout points at a firewall or routing problem. "Refused" points at a service that's down. Knowing the difference saves a lot of troubleshooting time.

---

## 6. Reading the firewall log

With UFW logging on, the blocked attempts show up in the kernel log:

```bash
sudo journalctl -k --since "10 min ago" --no-pager | grep "UFW BLOCK" | tail -5
```

Each entry shows the source (`172.16.169.1`, my host PC), the destination port (`DPT=8080`), and the `SYN` flag. The entries are one second apart with the same source port, which is my client retrying the same connection while the firewall dropped it.

![ufw block log](../scripts/images/lesson7-ufw-block-log.png)

---

## 7. Hardening SSH

SSH is the one door into the Batcomputer, so I locked it down.

**Before:** The install's `50-cloud-init.conf` sets `PasswordAuthentication yes`.

**Fix:** I created a drop-in file. Config files in `sshd_config.d/` load in order and the **first value wins**, so `10-` beats `50-cloud-init.conf`.

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
```

I checked the syntax with `sudo sshd -t`, reloaded SSH, and confirmed the live values with `sudo sshd -T`.

![ssh hardening](../scripts/images/lesson7-ssh-hardening.png)

**Testing it** (with a second session left open as a safety net):

- Key login from my PC works: `Authenticated ... using "publickey"`.

  ![key login](../scripts/images/lesson7-key-login.png)

- Password login is refused: `Permission denied (publickey)`.

  ![password denied](../scripts/images/lesson7-password-denied.png)

- The server log confirms it: `Accepted publickey for penny1`.

  ![journal](../scripts/images/lesson7-journal-publickey.png)

**Real world:** Password SSH is the first thing brute-force bots attack. Key-only login, no direct root login, and a low `MaxAuthTries` is a standard baseline on any internet-facing server.

---

## 8. The Comms report script

I wrapped the checks into `net-report.sh`: interfaces, gateway, DNS, listening ports, SSH sessions, and failed logins in the last 24 hours. Run with `sudo`, it also reports the firewall status and the live SSH settings.

```bash
sudo /opt/batcave/computer/net-report.sh
```

![net report](../scripts/images/lesson7-net-report.png)

---

## What went wrong (and what I learned)

1. **The hardening file wasn't actually there.** The net-report showed `PasswordAuthentication yes` and `MaxAuthTries 6`, the stock values. I checked `ls /etc/ssh/sshd_config.d/`, found my file missing, recreated it, and verified with `sshd -T`. **Lesson: always verify the live config. A command that ran without errors doesn't prove it worked.**
2. **`sshd -T | grep` returned nothing.** This version prints keys like `PasswordAuthentication`, and plain `grep` is case-sensitive. Adding `-i` fixed it.
3. **`net-report.sh` gave "Permission denied."** I created it with `sudo tee`, so it was owned by root with mode 750. I fixed it with `chown` to my user and the `batfamily` group.
4. **The key login alone didn't prove anything.** SSH tries the key first even when passwords are allowed. The real proof was the refused password attempt.

---

## Skills demonstrated

- Network inspection (`ip`, `ss`, `resolvectl`) and layered troubleshooting
- Host firewall setup with UFW, including logging
- Telling firewall drops from closed ports
- SSH hardening with key-only auth and drop-in config
- Verifying changes instead of assuming
- Scripting a recurring status report
