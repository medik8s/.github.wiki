# SBR Block Mode — Known Issues

Findings from a read of the block-mode code paths. Ordered by severity.

| # | Issue | Effect |
|---|-------|--------|
| 1 | Init job can reformat a live device | Heartbeats, node maps and fences zeroed under running agents |
| 2 | Transient read error wipes the node map | Cluster-wide slot reassignment; wrong-node fence window |
| 3 | Timed-out I/O is abandoned while buffers are reused | Torn heartbeats, corrupt node-map parses |
| 4 | 2.5s write-verify delay runs inside hot loops | Peer monitor and fencing reconcile stall |
| 5 | Liveness check uses the assigning lookup | Can report "fenced" for a node that was never fenced |
| 6 | Missing pieces from the design | No self-check, no leader election |

---

## 1. The init job can reformat a live device

`internal/blockformat/init.go:93` — zero first, write the superblock last:

```go
// 1. zero 2,224,128 bytes starting at offset 0
for off := int64(0); off < BlockMinDeviceSize; off += chunkSize { ... }

// 2. then write the superblock
dev.WriteAt(ioBuffer[:BlockSectorSize], BlockSuperblockOffset)
```

Three gaps:

**The magic guard can be skipped.** It sits behind `if n >= SuperblockTotalSize` (`init.go:69`). A short read skips both the idempotency check and the guard, and goes straight to zeroing.

**Damaged magic means no guard at all.** A bad CRC is caught (magic still matches → refuse). Damaged first 6 bytes are not → full zero of heartbeats, node maps and pending fence messages, under running agents.

**It re-runs every hour, forever.** `storagebasedremediationconfig_controller.go:624` sets `TTLSecondsAfterFinished: 3600`. The Job object is garbage collected, `ensureDeviceInitJob` sees "not found", and creates it again. Harmless when the superblock is valid; a standing hazard when it isn't.

`--init` never checks the quiesce flag, which is the exact mechanism the design reserved for "it is safe to reformat this device now".

---

## 2. A transient read error wipes the node map cluster-wide

`internal/sbdprotocol/nodemanager.go:509`

```
loadFromDevice() fails
  → attemptTableRecovery()
      → retryLoadWithDelay()        (3 tries)
      → diagnoseAndFixCorruption()
      → clearCorruptedSlot()        ← creates an EMPTY table and Saves it
```

`clearCorruptedSlot` (`nodemanager.go:647`) doesn't care *why* the load failed. A single I/O error on one buffer, or a cluster-name mismatch, is enough to erase every node→slot assignment on shared storage.

Surviving agents reload an empty map and re-hash. Nodes can land on different IDs while peers still hold the old mapping — that is a real wrong-node-fence window.

The spec asks for the opposite (`docs/design/rwx-block-volume-format.md:352`):

> refuses to start if both are corrupted with non-zero generations (requiring operator intervention via the Init Job)

The genuinely-corrupt case *does* hard-stop (Save rejects non-zero generations). First boot correctly routes through `fs.ErrNotExist`. It's only the transient-error path that's wrong.

---

## 3. Timed-out I/O is abandoned, not cancelled

`internal/blockdevice/blockdevice.go:195` and `:234` return on `time.After`, but the goroutine keeps running and still holds the caller's buffer `p`.

In block mode every I/O buffer is pre-allocated and reused (`main.go:555`, `internal/blockformat/blocknodemap.go:80`). Three concrete consequences:

**Node map parse corruption.** `readBuffer` uses the *same* `s.readBuf` for buffer A and buffer B (`blocknodemap.go:294`). An abandoned read of A landing during `parseBuffer(B)` produces garbage → "corruption" → issue #2 fires and wipes the map.

**Torn heartbeats.** `heartbeatSlotBuf` is cleared and refilled every tick while an abandoned write may still be reading it. A torn heartbeat has a bad CRC, peers can't parse it, it counts as silence → spurious remediation.

**Cross-target fence writes.** The controller's `r.fenceWriteBuf` is reused across different victims. An abandoned write can land node B's payload at node A's offset.

Minor, same file: `resultCh` has capacity 1, so the `default:` "timeout already occurred" branch is unreachable.

---

## 4. The 2.5s write-verify delay runs inside hot loops

The format spec is explicit (`docs/design/rwx-block-volume-format.md:426`):

> The write-verify Wait step (1.5–2.5 seconds) must not block the heartbeat loop.

It does:

- `Save` holds `s.mu` across the sleep (`blocknodemap.go:160` and `:247`), so any concurrent `Load` blocks for up to 2.5s.
- `peerMonitor.updatePeer` calls `nodeManager.ReloadFromDevice()` **inline** on every newly discovered peer (`main.go:333`) — inside the peer monitor loop. If that load fails it can reach `clearCorruptedSlot` → a 2.5s `Save` in the monitor loop.
- `atomicAssignSlot` retries 5× with exponential backoff, each attempt a full write-verify cycle. Startup registration is effectively serialized cluster-wide at ~2.5s per successful write.

---

## 5. The liveness check uses the assigning lookup

Two call sites, two different functions:

```go
// storagebasedremediation_controller.go:505 — correct
targetNodeID, err := r.nodeManager.LookupNodeIDForNode(targetNodeName)

// storagebasedremediation_controller.go:934 — wrong
targetNodeID, err := r.nodeManager.GetNodeIDForNode(nodeName)
```

`GetNodeIDForNode` does two things a liveness check should never do:

1. **Refreshes `LastSeen` for the dead node** on shared storage, defeating `CleanupStaleNodes` — and in block mode that's a 2.5s save per reconcile.
2. **Assigns a new slot** if the node isn't in the map. The fresh slot is empty, the header parse fails, and `hasNodeStoppedHeartbeating` returns `true` — reporting "fencing confirmed" for a node that was never fenced.

Swap it for `LookupNodeIDForNode`.

---

## 6. Missing pieces from the design

**No heartbeat slot self-check.** `docs/design/rwx-block-volume-support.md:311` says each block-mode agent periodically reads back its own heartbeat slot and verifies the embedded NodeID. There is no such code — only the *fence* slot is self-read (`readOwnSlotForFenceMessage`, `main.go:2328`). The duplicate-assignment detection story in the design has no implementation behind it.

**No leader election.** `main.go:2530`:

```go
options := ctrl.Options{
	Scheme: s.getScheme(),
}
```

Every agent on every node reconciles the same `StorageBasedRemediation`. All of them cordon, write the fence, write status, and apply the taint — and in block mode all of them start concurrent write-verify saves. `SBRRemediationConditionLeadershipAcquired` exists in the API (`api/v1alpha1/storagebasedremediation_types.go:30`) and is never set anywhere.

**`clearPreflightSlot` over-claims its safety.** `main.go:2058` unconditionally zeroes heartbeat slot 1 at startup. The comment says *"~0.4% chance, 1/256 nodes"* — but it's 1/255 *per node in the cluster* that someone owns slot 1, and every *other* agent's startup zeroes it.

---

## Already documented elsewhere

`docs/design/storage-validation.md` records these; listing them so the picture is complete.

- Block mode **hangs** rather than fails on coordinator-exclusive backends (e.g. Portworx shared block) where only the first attacher can write.
- The preflight write check is a same-node round-trip. It does not prove peers can see a node's fresh timestamp — no cross-node read-freshness handshake.
- No quorum in `checkFencingCompletion`. One stale slot for 60 seconds is the entire decision.
- The O_DIRECT / `fstatfs` gate (`internal/blockdevice/storage_check_linux.go`) is a blocklist of NFS / CIFS / FUSE. It is a support policy, not a coherence proof.
whayutin@fedora:~/OPENSHIFT/git/MEDIK8S/rhwa-system-tests$ 
