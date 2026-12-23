# Open Release Bump PRs — [RHWA-2421](https://redhat.atlassian.net/browse/RHWA-2421) · [CVE-2026-134923](https://access.redhat.com/security/cve/cve-2026-134923)

**Last checked:** 2026-12-23 08:20 UTC · **20 tracked PRs** · **Discovery window:** Dec 22–24, 2026.

Public GitHub status board for release-version/CSV bumps in medik8s. Target versions come from each PR head’s `Makefile` (`DEFAULT_VERSION`), not its title. CI and review statuses are point-in-time; a passing check is not release approval. Dependency-bump PRs are excluded. Related: [Open CVE Patches](https://github.com/medik8s/.github/wiki/Open-CVE-Patches).

**Markers:** 🟢 merged · 🟩 open with passing CI, awaiting approval or merge · 🟡 CI pending, no checks, or draft · 🔴 blocked (failing CI, changes requested, hold label, or closed without merge). Markers summarize GitHub status, not release readiness.

## Campaign at a glance

| Operator | OCP 4.20 | OCP 4.21 | OCP 4.22 | medik8s-5.8 |
|---|---|---|---|---|
| FAR · Fence Agents Remediation | 🔴 [#277](https://github.com/medik8s/fence-agents-remediation/pull/277) `v0.6.3` | 🟡 [#278](https://github.com/medik8s/fence-agents-remediation/pull/278) `v0.7.2` | 🟩 [#276](https://github.com/medik8s/fence-agents-remediation/pull/276) `v0.8.3` | — |
| MDR · Machine Deletion Remediation | 🔴 [#243](https://github.com/medik8s/machine-deletion-remediation/pull/243) `v0.5.2` | 🟡 [#241](https://github.com/medik8s/machine-deletion-remediation/pull/241) `v0.6.2` | 🟩 [#242](https://github.com/medik8s/machine-deletion-remediation/pull/242) `v0.7.3` | — |
| NHC · Node Healthcheck Operator | 🔴 [#514](https://github.com/medik8s/node-healthcheck-operator/pull/514) `v0.10.5` | 🔴 [#513](https://github.com/medik8s/node-healthcheck-operator/pull/513) `v0.11.2` | 🟩 [#515](https://github.com/medik8s/node-healthcheck-operator/pull/515) `v0.12.3` | — |
| NMO · Node Maintenance Operator | 🟩 [#238](https://github.com/medik8s/node-maintenance-operator/pull/238) `v0.19.2` | 🟩 [#236](https://github.com/medik8s/node-maintenance-operator/pull/236) `v0.20.3` | 🟩 [#237](https://github.com/medik8s/node-maintenance-operator/pull/237) `v0.21.3` | — |
| SNR · Self Node Remediation | 🔴 [#438](https://github.com/medik8s/self-node-remediation/pull/438) `v0.11.3` | 🟩 [#439](https://github.com/medik8s/self-node-remediation/pull/439) `v0.12.3` | 🟩 [#440](https://github.com/medik8s/self-node-remediation/pull/440) `v0.13.3` | 🟩 [#442](https://github.com/medik8s/self-node-remediation/pull/442) `v5.8.2` |
| SBR · Storage Based Remediation | — | — | 🟢 [#248](https://github.com/medik8s/storage-based-remediation/pull/248) `v0.3.3` | — |
| Console · Node Remediation Console | 🟩 [#173](https://github.com/medik8s/node-remediation-console/pull/173) `v0.10.5` | 🟩 [#172](https://github.com/medik8s/node-remediation-console/pull/172) `v0.11.2` | 🟩 [#174](https://github.com/medik8s/node-remediation-console/pull/174) `v0.12.3` | — |

## Campaign PRs by operator

### FAR · Fence Agents Remediation

| Stream / base | Target | PR | State | Approvals | Review | CI | Labels | Updated (UTC) |
|---|---|---|---|---:|---|---|---|---|
| OCP 4.20 (`release-0.6`) | `v0.6.3` | [#277](https://github.com/medik8s/fence-agents-remediation/pull/277) | 🔴 Open (blocked) | 0 | ⏳ Review required | ❌ Failing | — | 2026-12-23 08:02 |
| OCP 4.21 (`release-0.7`) | `v0.7.2` | [#278](https://github.com/medik8s/fence-agents-remediation/pull/278) | 🟡 Open | 0 | ⏳ Review required | ⏳ Pending | — | 2026-12-23 06:34 |
| OCP 4.22 (`release-0.8`) | `v0.8.3` | [#276](https://github.com/medik8s/fence-agents-remediation/pull/276) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-23 06:48 |

### MDR · Machine Deletion Remediation

| Stream / base | Target | PR | State | Approvals | Review | CI | Labels | Updated (UTC) |
|---|---|---|---|---:|---|---|---|---|
| OCP 4.20 (`release-0.5`) | `v0.5.2` | [#243](https://github.com/medik8s/machine-deletion-remediation/pull/243) | 🔴 Open (blocked) | 1 | ⏳ Review required | ❌ Failing | approved | 2026-12-23 08:19 |
| OCP 4.21 (`release-0.6`) | `v0.6.2` | [#241](https://github.com/medik8s/machine-deletion-remediation/pull/241) | 🟡 Open | 0 | ⏳ Review required | ⏳ Pending | — | 2026-12-23 07:48 |
| OCP 4.22 (`release-0.7`) | `v0.7.3` | [#242](https://github.com/medik8s/machine-deletion-remediation/pull/242) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-22 23:35 |

### NHC · Node Healthcheck Operator

| Stream / base | Target | PR | State | Approvals | Review | CI | Labels | Updated (UTC) |
|---|---|---|---|---:|---|---|---|---|
| OCP 4.20 (`release-0.10`) | `v0.10.5` | [#514](https://github.com/medik8s/node-healthcheck-operator/pull/514) | 🔴 Open (blocked) | 0 | ⏳ Review required | ❌ Failing | — | 2026-12-23 08:05 |
| OCP 4.21 (`release-0.11`) | `v0.11.2` | [#513](https://github.com/medik8s/node-healthcheck-operator/pull/513) | 🔴 Open (blocked) | 0 | ⏳ Review required | ❌ Failing | — | 2026-12-23 07:58 |
| OCP 4.22 (`release-0.12`) | `v0.12.3` | [#515](https://github.com/medik8s/node-healthcheck-operator/pull/515) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-22 23:03 |

### NMO · Node Maintenance Operator

| Stream / base | Target | PR | State | Approvals | Review | CI | Labels | Updated (UTC) |
|---|---|---|---|---:|---|---|---|---|
| OCP 4.20 (`release-0.19`) | `v0.19.2` | [#238](https://github.com/medik8s/node-maintenance-operator/pull/238) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-23 07:29 |
| OCP 4.21 (`release-0.20`) | `v0.20.3` | [#236](https://github.com/medik8s/node-maintenance-operator/pull/236) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-23 07:29 |
| OCP 4.22 (`release-0.21`) | `v0.21.3` | [#237](https://github.com/medik8s/node-maintenance-operator/pull/237) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-23 07:29 |

### SNR · Self Node Remediation

| Stream / base | Target | PR | State | Approvals | Review | CI | Labels | Updated (UTC) |
|---|---|---|---|---:|---|---|---|---|
| OCP 4.20 (`release-0.11`) | `v0.11.3` | [#438](https://github.com/medik8s/self-node-remediation/pull/438) | 🔴 Open (blocked) | 0 | ⏳ Review required | ❌ Failing | — | 2026-12-23 07:53 |
| OCP 4.21 (`release-0.12`) | `v0.12.3` | [#439](https://github.com/medik8s/self-node-remediation/pull/439) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-22 23:00 |
| OCP 4.22 (`release-0.13`) | `v0.13.3` | [#440](https://github.com/medik8s/self-node-remediation/pull/440) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-22 23:00 |
| medik8s-5.8 (`medik8s-5.8`) | `v5.8.2` | [#442](https://github.com/medik8s/self-node-remediation/pull/442) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | approved | 2026-12-23 06:40 |

### SBR · Storage Based Remediation

| Stream / base | Target | PR | State | Approvals | Review | CI | Labels | Updated (UTC) |
|---|---|---|---|---:|---|---|---|---|
| OCP 4.22 (`release-0.3`) | `v0.3.3` | [#248](https://github.com/medik8s/storage-based-remediation/pull/248) | 🟢 Merged | 2 | ✅ Approved | ✅ Passing | approved, lgtm | 2026-12-23 07:06 |

### Console · Node Remediation Console

| Stream / base | Target | PR | State | Approvals | Review | CI | Labels | Updated (UTC) |
|---|---|---|---|---:|---|---|---|---|
| OCP 4.20 (`release-0.10`) | `v0.10.5` | [#173](https://github.com/medik8s/node-remediation-console/pull/173) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-22 23:01 |
| OCP 4.21 (`release-0.11`) | `v0.11.2` | [#172](https://github.com/medik8s/node-remediation-console/pull/172) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-22 23:01 |
| OCP 4.22 (`release-0.12`) | `v0.12.3` | [#174](https://github.com/medik8s/node-remediation-console/pull/174) | 🟩 Open (CI passed · awaiting approval) | 0 | ⏳ Review required | ✅ Passing | — | 2026-12-22 23:01 |


## Update policy

This page tracks the Dec 22–24 release-bump cohort as PRs open, merge, or close. Hourly read-only checks prepare local drafts; maintainers publish approved snapshots. This is a point-in-time snapshot, not a live feed.
