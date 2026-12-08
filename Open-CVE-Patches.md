# CVE Scan Summary

**Run:** 38281543018 | **Date:** 2026-10-12 | **Repos scanned:** 7 | **Total fixable:** 34

| Release | Repos | Critical | High | Fixable |
|---------|-------|----------|------|---------|
| medik8s-5.8 | 7 | 0 | 34 | 34 |

# CVE Scan Report: medik8s-5.8

| Repo | Wave | Critical | High | Fixable | Action |
|------|------|----------|------|---------|--------|
| medik8s/fence-agents-remediation |  | 0 | 8 | 8 | [#231](https://github.com/medik8s/fence-agents-remediation/pull/231) |
| medik8s/machine-deletion-remediation |  | 0 | 5 | 5 | [#205](https://github.com/medik8s/machine-deletion-remediation/pull/205) |
| medik8s/node-healthcheck-operator |  | 0 | 1 | 1 | [#470](https://github.com/medik8s/node-healthcheck-operator/pull/470) |
| medik8s/node-maintenance-operator |  | 0 | 5 | 5 | [#196](https://github.com/medik8s/node-maintenance-operator/pull/196) |
| medik8s/node-remediation-console |  | 0 | 4 | 4 | [#153](https://github.com/medik8s/node-remediation-console/pull/153) |
| medik8s/self-node-remediation |  | 0 | 5 | 5 | [#365](https://github.com/medik8s/self-node-remediation/pull/365) |
| medik8s/storage-based-remediation |  | 0 | 6 | 6 | [#136](https://github.com/medik8s/storage-based-remediation/pull/136) |

## Summary

- **Branch:** medik8s-5.8
- **Repos scanned:** 7
- **Clean repos:** 0
- **Total CVEs (HIGH+CRITICAL):** 34
- **Fixable:** 34

### medik8s_fence-agents-remediation_medik8s-5.8

| CVE | Severity | Package | Installed | Fixed |
|-----|----------|---------|-----------|-------|
| CVE-2026-39883 | HIGH | go.opentelemetry.io/otel/sdk | v1.40.0 | 1.43.0 |
| CVE-2026-56864 | HIGH | golang.org/x/mod | v0.36.0 | 0.40.0 |
| CVE-2026-56865 | HIGH | golang.org/x/mod | v0.36.0 | 0.40.0 |
| CVE-2026-78669 | HIGH | golang.org/x/net | v0.56.0 | 0.60.0 |
| CVE-2026-56852 | HIGH | golang.org/x/text | v0.38.0 | 0.39.0 |
| CVE-2026-84304 | HIGH | google.golang.org/grpc | v1.79.3 | 1.83.1 |
| CVE-2026-84445 | HIGH | google.golang.org/grpc | v1.79.3 | 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, 1.85.0-dev.0.20260825072537-93e31b48545e |
| GHSA-hrxh-6v49-42gf | HIGH | google.golang.org/grpc | v1.79.3 | 1.82.1 |

### medik8s_machine-deletion-remediation_medik8s-5.8

| CVE | Severity | Package | Installed | Fixed |
|-----|----------|---------|-----------|-------|
| CVE-2026-56864 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-56865 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-78669 | HIGH | golang.org/x/net | v0.57.0 | 0.60.0 |
| CVE-2026-84304 | HIGH | google.golang.org/grpc | v1.82.1 | 1.83.1 |
| CVE-2026-84445 | HIGH | google.golang.org/grpc | v1.82.1 | 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, 1.85.0-dev.0.20260825072537-93e31b48545e |

### medik8s_node-healthcheck-operator_medik8s-5.8

| CVE | Severity | Package | Installed | Fixed |
|-----|----------|---------|-----------|-------|
| CVE-2026-78669 | HIGH | golang.org/x/net | v0.58.0 | 0.60.0 |

### medik8s_node-maintenance-operator_medik8s-5.8

| CVE | Severity | Package | Installed | Fixed |
|-----|----------|---------|-----------|-------|
| CVE-2026-56864 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-56865 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-78669 | HIGH | golang.org/x/net | v0.57.0 | 0.60.0 |
| CVE-2026-84304 | HIGH | google.golang.org/grpc | v1.82.1 | 1.83.1 |
| CVE-2026-84445 | HIGH | google.golang.org/grpc | v1.82.1 | 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, 1.85.0-dev.0.20260825072537-93e31b48545e |

### medik8s_node-remediation-console_medik8s-5.8

| CVE | Severity | Package | Installed | Fixed |
|-----|----------|---------|-----------|-------|
| CVE-2026-84375 | HIGH | js-yaml | 3.15.0 | 4.3.2, 3.15.2 |
| GHSA-5p4m-2wfm-xmqj | HIGH | js-yaml | 3.15.0 | 4.3.1, 3.15.1 |
| CVE-2026-48801 | HIGH | linkify-it | 2.2.0 | 5.0.1 |
| CVE-2026-59887 | HIGH | linkify-it | 2.2.0 | 5.0.2 |

### medik8s_self-node-remediation_medik8s-5.8

| CVE | Severity | Package | Installed | Fixed |
|-----|----------|---------|-----------|-------|
| CVE-2026-56864 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-56865 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-78669 | HIGH | golang.org/x/net | v0.57.0 | 0.60.0 |
| CVE-2026-84304 | HIGH | google.golang.org/grpc | v1.82.1 | 1.83.1 |
| CVE-2026-84445 | HIGH | google.golang.org/grpc | v1.82.1 | 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, 1.85.0-dev.0.20260825072537-93e31b48545e |

### medik8s_storage-based-remediation_medik8s-5.8

| CVE | Severity | Package | Installed | Fixed |
|-----|----------|---------|-----------|-------|
| CVE-2026-56864 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-56865 | HIGH | golang.org/x/mod | v0.37.0 | 0.40.0 |
| CVE-2026-78669 | HIGH | golang.org/x/net | v0.57.0 | 0.60.0 |
| CVE-2026-84304 | HIGH | google.golang.org/grpc | v1.82.1 | 1.83.1 |
| CVE-2026-84445 | HIGH | google.golang.org/grpc | v1.82.1 | 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, 1.85.0-dev.0.20260825072537-93e31b48545e |
| CVE-2026-78669 | HIGH | golang.org/x/net | v0.57.0 | 0.60.0 |

