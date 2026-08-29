# Troubleshooting

Real issues hit while running an agent-based SNO install, and how they were resolved.

---

### `ERROR failed to write asset (Agent Installer ISO) ... missing configuration or manifest file`

```
FATAL failed to fetch Agent Installer ISO: ... failed to generate asset "Agent PullSecret": missing configuration or manifest file
```

**Cause:** `--dir` pointed at the wrong path — usually because you `cd`'d into the
directory containing your yaml files, then still passed the directory name again,
effectively doubling the path (e.g. `~/ocp-install/sno-cluster/sno-cluster/`).

**Fix:** if you're already inside the directory with `install-config.yaml` and
`agent-config.yaml`, run:

```bash
openshift-install agent create image --dir . --log-level=info
```

Or run from the parent directory with `--dir sno-cluster`. Not both.

---

### `-bash: ./openshift-install: No such file or directory`

**Cause:** the binary isn't in the current directory. If you installed it to
`/usr/local/bin` (see [bastion-setup.md](./bastion-setup.md)), just drop the `./`
and call `openshift-install` directly — it'll resolve via `$PATH`.

---

### Ping to the rendezvous IP fails / `wait-for bootstrap-complete` hangs on "Waiting for cluster install to initialize"

**Cause:** the VM got a different DHCP-assigned IP than the `rendezvousIP` set in
`agent-config.yaml`. The Assisted Service never gets contacted at the address the
installer expects.

**Fix options:**

1. **Reserve the IP in DHCP** for that VM's MAC address so it always gets the IP
   you specified (recommended for repeatable installs).
2. **Or** check the console for the IP the VM actually received, update
   `rendezvousIP` in `agent-config.yaml` to match, delete the old ISO, regenerate,
   and reboot the VM from the new ISO:
   ```bash
   rm -f agent.x86_64.iso
   openshift-install agent create image --dir . --log-level=info
   ```

---

### `WARNING Host ... validation: Host couldn't synchronize with any NTP server`

**Cause:** the node can't reach a time server, and OpenShift requires accurate
clocks for certificate validity.

**Fix:** add an explicit NTP source to `agent-config.yaml`:

```yaml
additionalNTPSources:
  - pool.ntp.org       # or an internal NTP server reachable from the node
```

Regenerate the ISO and reboot. In some cases this resolves itself a few polling
cycles later without any change (the node just needed longer to reach a default
source) — watch for `validation 'ntp-synced' is now fixed` in the output before
concluding you need to intervene.

---

### `wait-for bootstrap-complete` interrupted (Ctrl+C) mid-install

If you interrupt the command while the node is writing the image to disk or
rebooting, you'll see it hang afterward on "Waiting for cluster install to
initialize" for several polling cycles. **This is expected** — the transient
Assisted Service becomes briefly unreachable during the node's reboot from the
live ISO into the installed OS.

**Fix:** don't interrupt it in the first place. If you already did, just re-run
the same `wait-for` command and give it several minutes — it will pick back up
once the node finishes rebooting.

**Don't confuse this with a real failure.** Check the VM console directly: if you
see `[ OK ]` boot messages, `kubepods` / `crio-common` container start-up lines,
and eventually "Finished Bootkube - bootstrap in place post reboot" / "Reached
target Multi-User System" — the node is fine and just needs the CLI to catch back up.

---

### General debugging tips

- **Always check the VM console first** before assuming the CLI output means
  something is broken — a lot of "stuck" `wait-for` output is just the CLI
  waiting through a normal reboot cycle.
- `ping <node-ip>` is the fastest way to tell "node is up on the network" from
  "node is actually stuck."
- If `auth/kubeconfig` doesn't exist yet in your working directory, the install
  hasn't reached that stage yet — this is normal early on, not an error.
- Once you have `KUBECONFIG` exported, `oc get co` (cluster operators) is the
  best signal for whether the cluster is actually healthy post-install, even if
  `wait-for install-complete` already returned.
