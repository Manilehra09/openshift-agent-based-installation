# Compact Cluster (3-node) — Agent-Based Install

Prerequisite: complete [bastion setup](../docs/bastion-setup.md) first, and ideally
get a [SNO install](../sno/README.md) working end-to-end before attempting this —
it's the same workflow with a few extra pieces.

Topology: 3 master nodes (also schedulable as workers), 0 or 1 dedicated worker.
Platform: `baremetal`. Addressing: DHCP with per-host MAC mapping.

Recommended VM specs (each node): 8 vCPUs, 16GB RAM, 120GB disk.

## What's different from SNO

1. **`platform` is `baremetal`, not `none`**, and requires an `apiVIP` and
   `ingressVIP` — two free IPs on the same subnet, not assigned to any host.
   These act as floating IPs the cluster manages for API and application traffic.
2. **`agent-config.yaml` needs a `hosts:` list** — one entry per node, keyed by
   MAC address, so the installer/Assisted Service can identify and role-assign
   each machine correctly.
3. **DNS**: `api.<cluster-name>.<base-domain>` should point at the `apiVIP`, and
   `*.apps.<cluster-name>.<base-domain>` at the `ingressVIP`.
4. **One ISO, three (or four) VMs**: the same generated ISO is booted on every
   node; the installer uses each host's MAC address to know which role/config
   to apply.

## 1. Create the working directory

```bash
mkdir -p ~/ocp-install/compact-cluster
cd ~/ocp-install/compact-cluster
```

## 2. Find each VM's MAC address

Create the 3 (or 4) VMs in VMware first — matching recommended specs — but don't
boot them yet. Get each VM's NIC MAC address from its VMware network adapter
settings (VMware assigns one automatically when the NIC is created; you don't
need to set it manually, just record it).

## 3. Write `install-config.yaml`

Copy [`install-config.yaml.example`](./install-config.yaml.example), then fill in
`baseDomain`, `machineNetwork.cidr`, `apiVIPs`/`ingressVIPs` (two unused IPs in
that subnet), `pullSecret`, and `sshKey`.

## 4. Write `agent-config.yaml`

Copy [`agent-config.yaml.example`](./agent-config.yaml.example) and replace the
placeholder MAC addresses with the real ones you recorded in step 2. Set
`rendezvousIP` to the IP you expect (or will reserve via DHCP) for one of the
master nodes — this node briefly runs the Assisted Service during bootstrap.

As with SNO: if you're not doing DHCP reservations, be aware the actual DHCP-assigned
IP must match what you put here, or use static `networkConfig` per host instead
(see the Red Hat docs' static networking section for the full syntax).

## 5. Generate the agent ISO

```bash
cd ~/ocp-install/compact-cluster
openshift-install agent create image --dir . --log-level=info
```

## 6. Boot all master VMs from the same ISO

Attach `agent.x86_64.iso` to each of the 3 (or 4) VMs and power them all on
around the same time. Each will identify itself by MAC address and pick up its
assigned role/hostname automatically.

## 7. Watch the install

```bash
cd ~/ocp-install/compact-cluster
openshift-install agent wait-for bootstrap-complete --dir . --log-level=info
openshift-install agent wait-for install-complete --dir . --log-level=info
```

You'll see all 3 hosts register and go through validation/preparing/installing
stages roughly in parallel. Expect this to take longer than SNO since 3 nodes
are bootstrapping etcd and forming quorum together.

## 8. Access the cluster

```bash
export KUBECONFIG=~/ocp-install/compact-cluster/auth/kubeconfig
oc get nodes            # should show all 3 masters, Ready
oc get co
```

See [../docs/troubleshooting.md](../docs/troubleshooting.md) for common issues —
most of what applies to SNO (NTP, DHCP/IP mismatches, `--dir` path mistakes)
applies here too, just across multiple hosts.
