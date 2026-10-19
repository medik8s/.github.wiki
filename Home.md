# Current CI Status

Daily e2e jobs. Each run installs the operator bundle from the operator's `main` branch. Schedule: 04:00 UTC.

## OCP 5.0 - Branch: main

| Operator | Test Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf) |


## OCP 5.0 — branch medik8s-5.8

Daily e2e jobs. Each run uses the operator from its `medik8s-5.8` branch. Schedule: 04:00 UTC.

| Operator | Test Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf) |