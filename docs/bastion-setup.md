# Setting up the Bastion Node

The bastion (a.k.a. "workstation" or "jump box") is **not** part of the OpenShift
cluster. It's the machine you run the `openshift-install` binary from to generate
the agent ISO and to monitor/interact with the install. Any RHEL/CentOS/Fedora
(or Mac/Linux) box with network access to the target subnet works.

## 1. Base OS requirements

- A Linux machine (RHEL/CentOS/Fedora/Rocky all fine) with:
  - Network connectivity to the subnet your cluster VMs will live on
  - Internet access (to download the installer binary, pull images, reach NTP, etc.)
  - At least a few GB of free disk space (the agent ISO + release payload downloads are large)

Verify basic connectivity and DNS resolution work before continuing:

```bash
ping -c3 8.8.8.8
curl -Is https://console.redhat.com | head -1
```

## 2. Get a Red Hat pull secret

1. Log in (or create a free account) at https://console.redhat.com/openshift/install/pull-secret
2. Download the pull secret JSON.
3. Keep it somewhere safe on the bastion — you'll paste its contents into
   `install-config.yaml` later. **Do not commit this file to git or paste it into
   chat tools, tickets, or logs.** Treat it like a password; rotate it if it's ever exposed.

## 3. Generate an SSH key pair (if you don't have one)

This key lets you SSH into cluster nodes for debugging after install.

```bash
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Copy the public key output — you'll paste it into `install-config.yaml` as `sshKey`.

## 4. Download the openshift-install binary

Grab the version matching the OCP release you're installing (this repo targets 4.12)
from:

https://mirror.openshift.com/pub/openshift-v4/clients/ocp/

Example for 4.12 on Linux x86_64:

```bash
curl -O https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.12.<latest>/openshift-install-linux.tar.gz
tar xvf openshift-install-linux.tar.gz
sudo mv openshift-install /usr/local/bin/
openshift-install version
```

Also grab the matching `oc` CLI client the same way (`openshift-client-linux.tar.gz`)
if you don't already have it — you'll want it after the cluster is up.

## 5. DNS records

The cluster needs two DNS entries pointing at your cluster's API/ingress IP(s):

- `api.<cluster-name>.<base-domain>`
- `*.apps.<cluster-name>.<base-domain>`

For a lab/test environment without real DNS infrastructure, either:

- Add entries to `/etc/hosts` on every machine that needs to reach the cluster, **or**
- Run a lightweight `dnsmasq` on the bastion or your router serving that subnet.

For SNO, both records point at the single node's IP. For a compact/HA cluster on
`baremetal` platform, they point at the `apiVIPs` / `ingressVIPs` you define in
`install-config.yaml` (see [compact/README.md](../compact/README.md)).

## 6. Working directory layout

Keep each cluster's config in its own directory — the installer writes state files
(`.openshift_install_state.json`, `auth/`, the generated ISO) into whatever `--dir`
you point it at, and mixing clusters in one directory causes confusing errors.

```bash
mkdir -p ~/ocp-install/sno-cluster
cd ~/ocp-install/sno-cluster
# install-config.yaml and agent-config.yaml go here
```

Once this is done, continue to the [SNO walkthrough](../sno/README.md) or
[Compact walkthrough](../compact/README.md).
