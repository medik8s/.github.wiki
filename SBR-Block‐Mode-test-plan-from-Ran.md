# Block Mode Test Plan

Test plan for `sharedStorageVolumeMode: Block`. Behaviour reference for the
feature itself is in
[sbr-block-mode-reference.md](sbr-block-mode-reference.md).

## Status of existing coverage

Already automated in the block-mode e2e suite (`Label("block")`):

- Basic remediation
- Agent crash
- Kubelet cut
- Portworx write-check withheld fencing
- Write check passing

Everything below is either new, or an existing test that needs its assertions
changed.


## Smoke tests

Three specs. Bringup is one spec because it is one setup — splitting it means
re-provisioning the cluster per assertion.

### Spec 1 — bringup

Create the config with block mode and an RWX block StorageClass (Ceph RBD),
then assert in order:

- PVC is created with `accessModes: [ReadWriteMany]`, `volumeMode: Block`,
  `requests.storage: 10Mi`, the configured `storageClassName`, and reaches
  `Bound`.
- Init job runs and completes. DaemonSet is created only after it succeeds.
- Agents Ready on every node and in block mode. Prefer asserting on the pod
  spec (`volumeDevices` present, no shared-storage `volumeMount`) and the
  preflight sentinel over grepping logs.
- Watchdog resolves under the side mount and the CSI block device node still
  exists. This is the `/dev` bind-mount workaround and is block-mode-unique.
- Config status shows the storage write check passed and `Ready=True`.

### Spec 2 — fencing

Fence a node. Assert physical death — `node.status.nodeInfo.bootID` changes,
or the victim's agent logs self-fence. Assert the fence message bytes land at
`(targetNodeID - 1) * 4096` in the fence region. Do **not** accept
`Succeeded=True` on its own as proof of fencing (see blocker).

### Spec 3 — teardown

Delete the config. Everything is removed, and no node-map cleanup job runs
(block mode doesn't use one).

## Negative tests

Grouped by setup. Cases that share a setup are one spec; cases needing
different storage are separate specs.

### Spec 4 — admission and config (one envtest table)

All five cases run against the same cluster with no storage provisioning.

| Case | Expected |
|---|---|
| Block mode with no StorageClass | Rejected |
| Invalid mode value (`block`, `Raw`) | Rejected by CRD enum. Cheap envtest — don't spend e2e cycles on it |
| Block → Filesystem on an existing config | Rejected |
| Filesystem → Block on an existing config | Rejected |
| nil → Filesystem on an existing config | **Allowed** — not an effective change |

### Specs 5–8 — storage backends (one spec each)

Each case needs a different StorageClass, so they cannot share a setup.

| Spec | Case | Expected |
|---|---|---|
| 5 | RWO-only provisioner (EBS, Azure Disk, GCE PD, vSphere, Cinder) | Rejected immediately |
| 6 | StorageClass that can't provide RWX Block | PVC stays Pending, agents never created. Verify what the controller actually reports before asserting — the designed `StorageClassIncompatible` reason does not exist in the code |
| 7 | NFS, CIFS or FUSE backed device | Agent refuses to start |
| 8 | Portworx shared block (one writer only) | Agents stay not Ready, write check never passes, fencing withheld. **Already automated** |

### Spec 9 — init job (one spec, Can use Kind loop devices)

All three cases share the same loop-device setup, re-prepared per case.

| Case | Expected |
|---|---|
| Device full of leftover junk (not starting with the SBR magic) | Wiped and formatted correctly |
| Device with SBR magic but unknown version | Init refuses to overwrite and fails |
| Re-run against an already-formatted device | No-op, data intact |

### Spec 10 — corrupt superblock (one spec, three cases)

currently has a bug, skipping this untill fixed

### Spec 11 — quiesce

Set the flag by hand (write sector 0 with the flag set and the CRC
recomputed) — nothing in the product ever sets it, so this test is the only
exercise that code will get.

Observable end state is **CrashLoopBackOff**, not "stopped": context cancel →
process exits → DaemonSet restarts → startup refuses.

### Specs 12–14 — fencing gates (one spec each)

Separate specs: each changes cluster or config state in a way the others
can't inherit.

| Spec | Case | Expected |
|---|---|---|
| 12 | Fence before the write check has passed | Withheld |
| 13 | Add a node after the write check passed | Verify the rule first. The result is not cleared; it is extended only when the desired count exceeds the probed count. Confirm whether the controller actually flips `StorageWriteable` back to False before asserting that fencing is withheld |
| 14 | Watchdog device missing on a node | That agent stays not Ready. Not block-specific |

## Automation to write

| Test | Notes |
|---|---|
| Block storage lost on one node → that node fences itself | Exists for filesystem mode only |
| All agents starting at once on a fresh device → unique slot each | Run at a node count where the 1.5–2.5s verify delay and retries actually bite |
| Agent killed mid write-verify (inside the verify window) | Torn buffer → CRC fallback to the other buffer |
| Delete and recreate the block config | Cover the **retained PVC** case specifically. Block mode skips the node-map cleanup job, so a stale node map with entries for nodes that no longer exist is exactly the RHWA-1056 failure class and has no cleanup path here |
| Failover time within 20% of filesystem mode | Design target, but flaky by construction on shared storage in CI. Record as a reported benchmark, not a gating e2e |

## False positive tests

Deliberately try to provoke a reboot that shouldn't happen. Nothing else in
this plan does that, and it is the highest-risk area for block mode.

| Test | Expected |
|---|---|
| Storage latency spike inside the timeout window | No fencing |
| Brief storage outage that recovers before the timeout | No fencing |
| Clock skew between nodes | No fencing |
| Slot reassignment churn | No fencing |
| Duplicate slot assignment | Known liveness gap — a dead node is not fenced. Assert no *live* node is fenced |

## Stress tests

| Test | Notes |
|---|---|
| Sustained load over hours | Nothing currently runs block mode for more than a single scenario |
| Node churn — repeated join and leave | Exercises slot reassignment under real conditions |
| Storage flap — repeated short outages | Combines with the false positive tests above |
