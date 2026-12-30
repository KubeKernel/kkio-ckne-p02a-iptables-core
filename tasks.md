# Foundational Concepts and Tools Prerequisite 02a – iptables fundamentals

Used by [P02b](../p02b-kubernetes-services/tasks.md), which applies these rules to Kubernetes Services, NodePort, MASQUERADE, and NetworkPolicy.
The fake demo endpoints are not a working application. See
[visual recording](../../tools/VISUAL-RECORDING.md) and its application in
[Lab 02 Service NAT](../../lab02-services-dns/tasks.md).

**Covers prereqs for:** iptables table, chain, packet-flow, and DNAT-rule inspection skills used in Kubernetes labs.

This episode teaches the table/chain model and packet flow, then has you create, read, and remove a DNAT rule.

---

## Setup

```bash
# Run as root or with CAP_NET_ADMIN — use docker-in-docker or a real VM
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name p02-netlab nicolaka/netshoot:latest bash
# netshoot already ships iptables, iproute2 and netcat; no apt-get install is needed.
# The video runs the same image detached with `sleep infinity` and prefixes each command
# with `docker exec p02-netlab`.
```

---

## Task 1 – The Five Tables

```bash
# iptables has 5 tables, each with different chains
# FILTER  – default; allows/drops packets
# NAT     – source/destination address translation
# MANGLE  – packet header modification
# RAW     – bypass connection tracking
# SECURITY– SELinux labels (rarely used)

# For Kubernetes, you mainly need: filter + nat

# -n: numeric output; show IPs and ports instead of DNS/service names (no DNS lookups)
# policy ACCEPT/DROP is a built-in chain's default verdict when no rule matches
iptables -t filter -L -n --line-numbers
iptables -t nat -L -n --line-numbers
# nat uses conntrack (connection tracking): it remembers each connection and NAT mapping,
# so nat chains see a new flow's first packet; later packets reuse the mapping.
# nat packet counters therefore count new flows, not every packet.
```

---

## Concept – Built-in Chains (Traffic Flow)

```
Rules live in one network namespace. A Pod has its own netns with no KUBE-* chains;
after its veth pair, the packet enters the node netns and meets the node's hooks there.
The lab container stands in for a node netns; a node process starts at OUTPUT.

Concrete Kubernetes examples:
  Pod -> ClusterIP 10.96.0.10:80
    PREROUTING/nat: KUBE-SERVICES DNAT -> 10.244.1.5:8080
    route -> FORWARD/filter: allow or DROP
    POSTROUTING/nat: unchanged -> Pod veth

  Pod -> internet 1.1.1.1
    PREROUTING/nat: no match -> route -> FORWARD/filter
    POSTROUTING/nat: MASQUERADE source -> node IP

  node -> Service 10.96.0.10:80
    OUTPUT/nat: KUBE-SERVICES DNAT -> 10.244.1.5:8080
    route -> POSTROUTING/nat: unchanged

General packet paths:
Incoming packet:
  → PREROUTING (nat) → routing decision
     ↓ (for this host)
     INPUT (filter)
     ↓
     Local process

  → PREROUTING (nat) → routing decision
     ↓ (for another host = forward)
     FORWARD (filter)
     ↓
     POSTROUTING (nat) → outgoing

Outgoing packet (from local process):
  → OUTPUT (nat, filter) → POSTROUTING (nat) → outgoing
```

Routing decision = destination lookup: if the destination IP is an address on
this node, deliver locally via `INPUT`; otherwise forward via `FORWARD`, then
`POSTROUTING`. DNAT in `PREROUTING` or `OUTPUT` rewrites the destination before
this lookup, so the packet is routed to the Pod IP instead of the virtual
Service IP. `POSTROUTING` runs after the outgoing interface is chosen, which is
why MASQUERADE can use that interface's IP.

**Kubernetes uses:**
- `PREROUTING` (nat table): DNAT inbound connections to a pod IP
- `OUTPUT` (nat table): DNAT pod-to-service connections
- `POSTROUTING` (nat table): MASQUERADE pod→internet traffic
- `FORWARD` (filter table): allow/deny routed pod traffic

---

## Task 2 – Reading Rules

```bash
# Add some example rules
iptables -t nat -N DEMO-SERVICES
iptables -t nat -A DEMO-SERVICES -d 10.96.0.100/32 -p tcp --dport 80 \
  -j DNAT --to-destination 10.244.1.5:8080
iptables -t nat -A PREROUTING -j DEMO-SERVICES
iptables -t nat -A OUTPUT -j DEMO-SERVICES

# Read the rules
iptables -t nat -L DEMO-SERVICES -n --line-numbers -v

# Understand the output columns:
# pkts   bytes  target  prot  opt  in  out  source  destination
#   0        0  DNAT    tcp   --   *   *    0/0     10.96.0.100/32  tcp dpt:80 to:10.244.1.5:8080

# Cleanup
iptables -t nat -D PREROUTING -j DEMO-SERVICES
iptables -t nat -D OUTPUT -j DEMO-SERVICES
iptables -t nat -F DEMO-SERVICES
iptables -t nat -X DEMO-SERVICES
```

---

## Next

Continue with [Prerequisite 02b – Kubernetes Services, NAT, and policy](../p02b-kubernetes-services/tasks.md).

**Next:** [Prerequisite 03 – DNS](../p03-dns/tasks.md)
