# Current CI Status

Daily e2e jobs. Each run installs the operator bundle from the operator's `main` branch. Schedule: 04:00 UTC.

## RHWA Branch: main

| Operator | Test Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf) |

## Workload Availability Operator POC :RHWA Branch: wao
| Operator | Test Status |
| --- | --- |
| NMO — Node Maintenance Operand | [![wao-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-nmo-daily-aws) |
| SBR — Storage Based Remediation Operand | [![wao-sbr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-sbr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-sbr-daily-aws) |
| NHC — Node HealthCheck Operand | [![wao-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-nhc-daily-aws) |
| SNR — Self Node Remediation Operand | [![wao-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-snr-daily-aws) |
| FAR — Fence Agent Remediation Operand | [![wao-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-far-daily-aws) |
| MDR — Machine Deletion Operand | [![wao-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-workload-availability-operator-wao-5.0-install-wao-mdr-daily-aws) |



## Previous Versions

- ### [5.8](https://github.com/medik8s/.github/wiki/RHWA%E2%80%905.8-CI)