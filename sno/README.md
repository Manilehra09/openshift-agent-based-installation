# Single-Node OpenShift (SNO) — Agent-Based Install

Prerequisite: complete [bastion setup](../docs/bastion-setup.md) first.

Topology: 1 master node, 0 workers. Platform: `none`. Addressing: DHCP.

Recommended VM specs: 8 vCPUs, 16GB RAM, 120GB disk.

## 1. Create the working directory

```bash
mkdir -p ~/ocp-install/sno-cluster
cd ~/ocp-install/sno-cluster
```

## 2. Write `install-config.yaml`

Copy [`install-config.yaml.example`](./install-config.yaml.example) into this
directory as `install-config.yaml` and fill in:

- `baseDomain` / cluster `name`
- `machineNetwork.cidr` to match your subnet
- `pullSecret` (single-line JSON — see bastion setup doc)
- `sshKey` (your public key)

```bash
cp install-config.yaml.example ~/ocp-install/sno-cluster/install-config.yaml
vim ~/ocp-install/sno-cluster/install-config.yaml
```

> Note: Podman's default bridge network uses `10.88.0.0/16`. Don't let
> `machineNetwork.cidr` overlap with that range or the install will fail.

## 3. Write `agent-config.yaml`

Copy [`agent-config.yaml.example`](./agent-config.yaml.example) similarly and set
`rendezvousIP` to the IP you expect the node to receive.

**Important:** if you're relying on DHCP (no static networking config), the IP the
VM actually gets must match `rendezvousIP`, or the install will stall waiting to
reach the rendezvous host. Either:

- Create a DHCP reservation for the VM's MAC address pinning it to this IP
  (recommended), or
- Boot the VM first, see what IP it gets, then set `rendezvousIP` to match and
  regenerate the ISO.

## 4. Generate the agent ISO

Run this **from inside** the directory containing your yaml files (or point
`--dir` at that directory explicitly — don't nest it twice):

```bash
cd ~/ocp-install/sno-cluster
openshift-install agent create image --dir . --log-level=info
```

This downloads/extracts the RHCOS base ISO and release payload, then produces
`agent.x86_64.iso` in the same directory. Takes a few minutes depending on
bandwidth.

## 5. Create the VM and boot from the ISO

In VMware (Workstation or ESXi/vCenter):

1. Create a VM matching the recommended specs above.
2. Put it on the same network/subnet as your `machineNetwork` (bridged, not NAT).
3. Attach `agent.x86_64.iso` as the CD/DVD drive, boot order CD/DVD first.
4. Power on and leave it — it boots into live RHCOS, starts the Assisted
   Service automatically, writes RHCOS to disk, and reboots on its own to
   continue.

## 6. Watch the install from the bastion

```bash
ping <rendezvousIP>          # confirm the node is reachable first

cd ~/ocp-install/sno-cluster
openshift-install agent wait-for bootstrap-complete --dir . --log-level=info
```

This polls and prints stage updates (registering host, validations, preparing,
installing, writing image to disk, rebooting, etc.). **Don't Ctrl+C this** —
if interrupted mid-reboot, just rerun the same command; it will pick back up
once the node is reachable again.

Once bootstrap/install on the node itself completes, wait for the full cluster
(API server, operators) to come up:

```bash
openshift-install agent wait-for install-complete --dir . --log-level=info
```

This can take 15–40+ minutes. On success you'll see the kubeadmin password and
console URL, and a `kubeconfig` will be written to `./auth/kubeconfig`.

## 7. Access the cluster

```bash
export KUBECONFIG=~/ocp-install/sno-cluster/auth/kubeconfig
oc get nodes
oc get co     # cluster operators — wait for all Available=True
```

Console URL: `https://console-openshift-console.apps.<cluster-name>.<base-domain>`

If something goes wrong at any step, check [../docs/troubleshooting.md](../docs/troubleshooting.md) —
it covers the exact issues hit during a real run of this process (wrong `--dir`
path, DHCP IP mismatch, NTP validation failures, interpreting console output
during install).
