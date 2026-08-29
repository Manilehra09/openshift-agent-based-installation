# OpenShift Agent-Based Installation

Reference notes and example configs for installing OpenShift Container Platform (OCP)
using the **Agent-based Installer**, on-premise, using DHCP-assigned addressing.

This repo documents two topologies:

- [`sno/`](./sno) — Single-Node OpenShift (SNO): 1 master, 0 workers
- [`compact/`](./compact) — Compact cluster: 3 masters, 0 or 1 workers

Both are built on bare-metal-style VMs (in this reference, hosted on VMware),
booted from a generated agent ISO, with node IPs assigned via DHCP.

## Repo layout

```
.
├── docs/
│   ├── bastion-setup.md      # Setting up the bastion/workstation the installer runs from
│   └── troubleshooting.md    # Issues hit during real installs and how they were resolved
├── sno/
│   ├── README.md
│   ├── install-config.yaml.example
│   └── agent-config.yaml.example
├── compact/
│   ├── README.md
│   ├── install-config.yaml.example
│   └── agent-config.yaml.example
└── .gitignore
```

## Start here

1. [Set up the bastion node](./docs/bastion-setup.md) — installer host, pull secret, SSH key, binaries.
2. Pick your topology and follow its guide:
   - [SNO install walkthrough](./sno/README.md)
   - [Compact cluster install walkthrough](./compact/README.md)
3. Hit an error? Check [troubleshooting.md](./docs/troubleshooting.md) first.

## Reference

- [Red Hat docs: Preparing to install with the Agent-based Installer (OCP 4.12)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.12/html/installing_an_on-premise_cluster_with_the_agent-based_installer/preparing-to-install-with-agent-based-installer)

## ⚠️ Security note

The `.example` files in this repo use placeholder values only. **Never commit a real
`install-config.yaml` or `agent-config.yaml`** — they contain your pull secret and SSH
public key. The `.gitignore` in this repo blocks the real filenames by default; keep
it that way. If a real pull secret is ever accidentally exposed (chat, commit, log,
etc.), rotate it immediately at https://console.redhat.com/openshift/install/pull-secret.
