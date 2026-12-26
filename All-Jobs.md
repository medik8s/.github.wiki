<!-- AUTO-GENERATED: Do not edit; overwritten by the wiki-ci-status workflow. -->
# All Jobs

Every periodic and presubmit for `openshift/rhwa-system-tests` and `medik8s/*` job folders in `openshift/release`. No badges.

1. [PRs (general)](#prs-general)
2. [PRs (by operator)](#prs-by-operator)
3. [Periodics](#periodics)
4. [Other](#other)

## PRs (general)

Presubmits for shared repos (`openshift/rhwa-system-tests`, `medik8s/common`, `medik8s/must-gather`).

### Version (no variant)

#### default

`(no variant)`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| Common | `pull-ci-medik8s-common-main-lint` | presubmit | `` | false | true |
| Common | `pull-ci-medik8s-common-main-test` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-main-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-main-shellcheck` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-main-verify-gather-script` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.10-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.10-verify-gather-script` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.11-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.11-shellcheck` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.11-verify-gather-script` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.12-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.12-shellcheck` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.12-verify-gather-script` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.4-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.4-shellcheck` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.4-verify-gather-script` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.6-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.6-shellcheck` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.6-verify-gather-script` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.8-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.8-verify-gather-script` | presubmit | `` | false | false |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.9-images` | presubmit | `` | false | true |
| Must Gather | `pull-ci-medik8s-must-gather-release-0.9-verify-gather-script` | presubmit | `` | false | false |

### Version 5.0

#### disconnected

`5.0-disconnected`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-aws-disconnected` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-nhc-aws-disconnected` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-sbr-aws-disconnected-nfs` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-snr-aws-disconnected` | presubmit | `` | true | false |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-nhc-interop-aws-disconnected` | presubmit | `` | true | false |

#### konflux

`5.0-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-aws` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-aws-destructive` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-aws-nondestructive` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-aws` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-aws-efs` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-aws-odf-destructive` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-aws-odf-nondestructive` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-aws-destructive` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-aws-nondestructive` | presubmit | `` | true | false |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| RHWA System Tests | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-interop-aws` | presubmit | `` | true | false |
| RHWA System Tests | `pull-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-interop-candidate-aws` | presubmit | `` | true | false |

#### s390x

`5.0-s390x`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-s390x-e2e-nhc-s390x` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-openshift-rhwa-system-tests-main-5.0-s390x-e2e-nmo-s390x` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-s390x-e2e-snr-s390x` | presubmit | `` | true | false |

#### s390x-fresh-install

`5.0-s390x-fresh-install`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-s390x-fresh-install-e2e-nhc-fresh-install-s390x` | presubmit | `` | true | false |
| RHWA System Tests | `pull-ci-openshift-rhwa-system-tests-main-5.0-s390x-fresh-install-images` | presubmit | `` | false | true |

#### upgrade

`5.0-upgrade`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upgrade-e2e-far-upgrade-presubmit-aws` | presubmit | `` | true | false |

#### upstream

`5.0-upstream`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-aws` | presubmit | `` | true | false |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-candidate-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-candidate-aws` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-aws-destructive` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-aws-nondestructive` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-candidate-aws` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-aws` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-candidate-aws` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-aws-odf-destructive` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-aws-odf-nondestructive` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-candidate-aws-odf` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-aws-destructive` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-aws-nondestructive` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-candidate-aws` | presubmit | `` | true | false |

### Version 4.22

#### disconnected

`4.22-disconnected`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-aws-disconnected` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-nhc-aws-disconnected` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-sbr-aws-disconnected-nfs` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-snr-aws-disconnected` | presubmit | `` | true | false |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-nhc-interop-aws-disconnected` | presubmit | `` | true | false |

#### konflux

`4.22-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-mdr-aws` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nhc-aws` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nmo-aws` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-aws-efs` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-aws-odf` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-hypershift-aws-odf` | presubmit | `` | true | false |
| SBR — Storage Based Remediation + ODF | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-hypershift-persistent-aws-odf` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-snr-aws` | presubmit | `` | true | false |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-nhc-interop-aws` | presubmit | `` | true | false |

#### upgrade

`4.22-upgrade`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-openshift-rhwa-system-tests-main-4.22-upgrade-e2e-far-upgrade-presubmit-aws` | presubmit | `` | true | false |

## PRs (by operator)

Presubmits defined under each operator repository.

### CUR — Customized User Remediation

`medik8s/customized-user-remediation`

#### Version 4.17

##### default

`4.17`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| CUR — Customized User Remediation | `pull-ci-medik8s-customized-user-remediation-main-4.17-ci-bundle-my-bundle` | presubmit | `` | false | true |
| CUR — Customized User Remediation | `pull-ci-medik8s-customized-user-remediation-main-4.17-images` | presubmit | `` | false | true |
| CUR — Customized User Remediation | `pull-ci-medik8s-customized-user-remediation-main-4.17-openshift-e2e` | presubmit | `` | false | false |

#### Version 4.16

##### default

`4.16`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| CUR — Customized User Remediation | `pull-ci-medik8s-customized-user-remediation-main-4.16-ci-bundle-my-bundle` | presubmit | `` | false | true |
| CUR — Customized User Remediation | `pull-ci-medik8s-customized-user-remediation-main-4.16-images` | presubmit | `` | false | true |
| CUR — Customized User Remediation | `pull-ci-medik8s-customized-user-remediation-main-4.16-openshift-e2e` | presubmit | `` | false | false |

### FAR — Fence Agents Remediation

`medik8s/fence-agents-remediation`

#### Version 5.1

##### default

`5.1`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-medik8s-5.9-5.1-e2e-system-tests-far-pr-aws` | presubmit | `` | true | false |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-medik8s-5.9-5.1-images` | presubmit | `` | true | true |

#### Version 5.0

##### default

`5.0`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-main-5.0-e2e-system-tests-far-pr-aws` | presubmit | `` | true | false |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-main-5.0-e2e-system-tests-far-upstream-pr-upgrade` | presubmit | `` | true | false |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-main-5.0-images` | presubmit | `` | true | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-images` | presubmit | `` | false | true |

#### Version 4.21

##### default

`4.21`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.7-4.21-ci-bundle-my-bundle` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.7-4.21-images` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.7-4.21-openshift-e2e` | presubmit | `` | false | false |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.7-4.21-test` | presubmit | `` | false | false |

#### Version 4.20

##### default

`4.20`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.20-ci-bundle-my-bundle` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.20-images` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.20-openshift-e2e` | presubmit | `` | false | false |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.20-test` | presubmit | `` | false | false |

#### Version 4.18

##### default

`4.18`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.18-ci-bundle-my-bundle` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.18-images` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.18-openshift-e2e` | presubmit | `` | false | false |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.18-test` | presubmit | `` | false | false |

#### Version 4.16

##### default

`4.16`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.16-ci-bundle-my-bundle` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.16-images` | presubmit | `` | false | true |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.16-openshift-e2e` | presubmit | `` | false | false |
| FAR — Fence Agents Remediation | `pull-ci-medik8s-fence-agents-remediation-release-0.6-4.16-test` | presubmit | `` | false | false |

### MDR — Machine Deletion Remediation

`medik8s/machine-deletion-remediation`

#### Version 5.1

##### default

`5.1`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-medik8s-5.9-5.1-e2e-system-tests-mdr-pr-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-medik8s-5.9-5.1-images` | presubmit | `` | true | true |

#### Version 5.0

##### default

`5.0`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-main-5.0-e2e-system-tests-mdr-pr-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-main-5.0-e2e-system-tests-mdr-upstream-pr-upgrade` | presubmit | `` | true | false |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-main-5.0-images` | presubmit | `` | true | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-images` | presubmit | `` | false | true |

#### Version 4.21

##### default

`4.21`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.6-4.21-ci-bundle-machine-deletion-remediation-bundle` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.6-4.21-images` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.6-4.21-openshift-e2e` | presubmit | `` | false | false |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.6-4.21-test` | presubmit | `` | false | false |

#### Version 4.20

##### default

`4.20`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-ci-bundle-machine-deletion-remediation-bundle` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-images` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-openshift-e2e` | presubmit | `` | false | false |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-test` | presubmit | `` | false | false |

#### Version 4.18

##### default

`4.18`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-ci-bundle-machine-deletion-remediation-bundle` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-images` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-openshift-e2e` | presubmit | `` | false | false |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-test` | presubmit | `` | false | false |

#### Version 4.16

##### default

`4.16`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-ci-bundle-machine-deletion-remediation-bundle` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-images` | presubmit | `` | false | true |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-openshift-e2e` | presubmit | `` | false | false |
| MDR — Machine Deletion Remediation | `pull-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-test` | presubmit | `` | false | false |

### NHC — Node Health Check

`medik8s/node-healthcheck-operator`

#### Version 5.1

##### default

`5.1`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-medik8s-5.9-5.1-e2e-system-tests-nhc-pr-aws` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-medik8s-5.9-5.1-images` | presubmit | `` | true | true |

#### Version 5.0

##### default

`5.0`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-main-5.0-ci-bundle-my-bundle` | presubmit | `` | true | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-main-5.0-e2e-system-tests-nhc-pr-aws` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-main-5.0-e2e-system-tests-nhc-upstream-pr-upgrade` | presubmit | `` | true | false |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-main-5.0-images` | presubmit | `` | true | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-images` | presubmit | `` | false | true |

#### Version 4.21

##### default

`4.21`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.11-4.21-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.11-4.21-images` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.11-4.21-openshift-e2e` | presubmit | `` | false | false |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.11-4.21-test` | presubmit | `` | false | false |

#### Version 4.20

##### default

`4.20`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-images` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-openshift-e2e` | presubmit | `` | false | false |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-test` | presubmit | `` | false | false |

#### Version 4.18

##### default

`4.18`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-images` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-openshift-e2e` | presubmit | `` | false | false |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-test` | presubmit | `` | false | false |

#### Version 4.16

##### default

`4.16`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-images` | presubmit | `` | false | true |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-openshift-e2e` | presubmit | `` | false | false |
| NHC — Node Health Check | `pull-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-test` | presubmit | `` | false | false |

### NMO — Node Maintenance Operator

`medik8s/node-maintenance-operator`

#### Version 5.1

##### default

`5.1`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-medik8s-5.9-5.1-e2e-system-tests-nmo-pr-aws` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-medik8s-5.9-5.1-images` | presubmit | `` | true | true |

#### Version 5.0

##### default

`5.0`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-main-5.0-e2e-system-tests-nmo-pr-aws` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-main-5.0-e2e-system-tests-nmo-upstream-pr-upgrade` | presubmit | `` | true | false |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-main-5.0-images` | presubmit | `` | true | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-images` | presubmit | `` | false | true |

#### Version 4.21

##### default

`4.21`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.20-4.21-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.20-4.21-images` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.20-4.21-openshift-e2e` | presubmit | `` | false | false |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.20-4.21-test` | presubmit | `` | false | false |

#### Version 4.20

##### default

`4.20`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.20-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.20-images` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.20-openshift-e2e` | presubmit | `` | false | false |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.20-test` | presubmit | `` | false | false |

#### Version 4.18

##### default

`4.18`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.18-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.18-images` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.18-openshift-e2e` | presubmit | `` | false | false |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.18-test` | presubmit | `` | false | false |

#### Version 4.16

##### default

`4.16`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.16-ci-bundle-my-bundle` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.16-images` | presubmit | `` | false | true |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.16-openshift-e2e` | presubmit | `` | false | false |
| NMO — Node Maintenance Operator | `pull-ci-medik8s-node-maintenance-operator-release-0.19-4.16-test` | presubmit | `` | false | false |

### SBR — Storage Based Remediation

`medik8s/storage-based-remediation`

#### Version 5.1

##### default

`5.1`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-medik8s-5.9-5.1-e2e-system-tests-sbr-pr-aws-odf` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-medik8s-5.9-5.1-images` | presubmit | `` | true | true |

#### Version 5.0

##### default

`5.0`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-pr-aws-odf` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-pr-aws-odf-block-per-node` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-upstream-pr-upgrade` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-main-5.0-images` | presubmit | `` | true | true |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-images` | presubmit | `` | false | true |

#### Version 4.22

##### default

`4.22`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-release-0.3-4.22-e2e-system-tests-sbr-pr-aws-odf` | presubmit | `` | true | false |
| SBR — Storage Based Remediation | `pull-ci-medik8s-storage-based-remediation-release-0.3-4.22-images` | presubmit | `` | false | true |

### SNR — Self Node Remediation

`medik8s/self-node-remediation`

#### Version 5.1

##### default

`5.1`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-medik8s-5.9-5.1-e2e-system-tests-snr-pr-aws` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-medik8s-5.9-5.1-images` | presubmit | `` | true | true |

#### Version 5.0

##### default

`5.0`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-main-5.0-e2e-system-tests-snr-pr-aws` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-main-5.0-e2e-system-tests-snr-upstream-pr-upgrade` | presubmit | `` | true | false |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-main-5.0-images` | presubmit | `` | true | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-images` | presubmit | `` | false | true |

#### Version 4.21

##### default

`4.21`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.12-4.21-ci-bundle-self-node-remediation-bundle` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.12-4.21-images` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.12-4.21-openshift-e2e` | presubmit | `` | false | false |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.12-4.21-test` | presubmit | `` | false | false |

#### Version 4.20

##### default

`4.20`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.20-ci-bundle-self-node-remediation-bundle` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.20-images` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.20-openshift-e2e` | presubmit | `` | false | false |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.20-test` | presubmit | `` | false | false |

#### Version 4.18

##### default

`4.18`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.18-ci-bundle-self-node-remediation-bundle` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.18-images` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.18-openshift-e2e` | presubmit | `` | false | false |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.18-test` | presubmit | `` | false | false |

#### Version 4.16

##### default

`4.16`

###### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.16-ci-bundle-self-node-remediation-bundle` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.16-images` | presubmit | `` | false | true |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.16-openshift-e2e` | presubmit | `` | false | false |
| SNR — Self Node Remediation | `pull-ci-medik8s-self-node-remediation-release-0.11-4.16-test` | presubmit | `` | false | false |

### WAO — Workload Availability Operator

`medik8s/workload-availability-operator`

#### Version 5.1

##### default

`5.1`

###### WAO

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agent Remediation Operand | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-e2e-wao-far-pr-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Operand | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-e2e-wao-mdr-pr-aws` | presubmit | `` | true | false |
| NHC — Node HealthCheck Operand | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-e2e-wao-nhc-pr-aws` | presubmit | `` | true | false |
| NMO — Node Maintenance Operand | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-e2e-wao-nmo-pr-aws` | presubmit | `` | true | false |
| SBR — Storage Based Remediation Operand | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-e2e-wao-sbr-pr-aws` | presubmit | `` | true | false |
| SNR — Self Node Remediation Operand | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-e2e-wao-snr-pr-aws` | presubmit | `` | true | false |
| WAO — Workload Availability Operator | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-ci-index` | presubmit | `` | false | true |
| WAO — Workload Availability Operator | `pull-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-images` | presubmit | `` | false | true |

#### Version 5.0

##### default

`5.0`

###### WAO

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agent Remediation Operand | `pull-ci-medik8s-workload-availability-operator-main-5.0-e2e-wao-far-pr-aws` | presubmit | `` | true | false |
| MDR — Machine Deletion Operand | `pull-ci-medik8s-workload-availability-operator-main-5.0-e2e-wao-mdr-pr-aws` | presubmit | `` | true | false |
| NHC — Node HealthCheck Operand | `pull-ci-medik8s-workload-availability-operator-main-5.0-e2e-wao-nhc-pr-aws` | presubmit | `` | true | false |
| NMO — Node Maintenance Operand | `pull-ci-medik8s-workload-availability-operator-main-5.0-e2e-wao-nmo-pr-aws` | presubmit | `` | true | false |
| SBR — Storage Based Remediation Operand | `pull-ci-medik8s-workload-availability-operator-main-5.0-e2e-wao-sbr-pr-aws` | presubmit | `` | true | false |
| SNR — Self Node Remediation Operand | `pull-ci-medik8s-workload-availability-operator-main-5.0-e2e-wao-snr-pr-aws` | presubmit | `` | true | false |
| WAO — Workload Availability Operator | `pull-ci-medik8s-workload-availability-operator-main-5.0-ci-index` | presubmit | `` | false | true |
| WAO — Workload Availability Operator | `pull-ci-medik8s-workload-availability-operator-main-5.0-images` | presubmit | `` | false | true |

## Periodics

### Version 5.1

#### default

`5.1`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-medik8s-5.9-5.1-e2e-system-tests-far-daily-aws` | periodic | `0 0 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.9-5.1-e2e-system-tests-mdr-daily-aws` | periodic | `0 1 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.9-5.1-e2e-system-tests-nhc-daily-aws` | periodic | `0 2 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-medik8s-5.9-5.1-e2e-system-tests-nmo-daily-aws` | periodic | `0 3 * * *` |  |  |
| SBR — Storage Based Remediation | `periodic-ci-medik8s-storage-based-remediation-medik8s-5.9-5.1-e2e-system-tests-sbr-daily-aws-odf` | periodic | `0 5 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-medik8s-5.9-5.1-e2e-system-tests-snr-daily-aws` | periodic | `0 4 * * *` |  |  |

##### WAO

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agent Remediation Operand | `periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-far-daily-aws` | periodic | `0 10 * * *` |  |  |
| MDR — Machine Deletion Operand | `periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-mdr-daily-aws` | periodic | `0 11 * * *` |  |  |
| NHC — Node HealthCheck Operand | `periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-nhc-daily-aws` | periodic | `0 8 * * *` |  |  |
| NMO — Node Maintenance Operand | `periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-nmo-daily-aws` | periodic | `0 6 * * *` |  |  |
| SBR — Storage Based Remediation Operand | `periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-sbr-daily-aws` | periodic | `0 9 * * *` |  |  |
| SNR — Self Node Remediation Operand | `periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-snr-daily-aws` | periodic | `0 7 * * *` |  |  |

### Version 5.0

#### default

`5.0`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-main-5.0-e2e-system-tests-far-upstream-pr-upgrade` | periodic | `0 9 * * *` |  |  |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-daily-aws` | periodic | `0 4 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-main-5.0-e2e-system-tests-mdr-upstream-pr-upgrade` | periodic | `0 10 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-daily-aws` | periodic | `0 4 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-main-5.0-e2e-system-tests-nhc-upstream-pr-upgrade` | periodic | `0 6 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-daily-aws` | periodic | `0 4 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-main-5.0-e2e-system-tests-nmo-upstream-pr-upgrade` | periodic | `0 11 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-daily-aws` | periodic | `0 4 * * *` |  |  |
| RHWA System Tests | `periodic-ci-openshift-rhwa-system-tests-main-5.0-tls-pqc-readiness-all` | periodic | `0 10 * * 3` |  |  |
| RHWA System Tests | `periodic-ci-openshift-rhwa-system-tests-main-5.0-tls13-adherence-all` | periodic | `0 10 * * 1` |  |  |
| SBR — Storage Based Remediation | `periodic-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-upstream-pr-upgrade` | periodic | `0 7 * * *` |  |  |
| SBR — Storage Based Remediation | `periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf` | periodic | `0 4 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-main-5.0-e2e-system-tests-snr-upstream-pr-upgrade` | periodic | `0 8 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-daily-aws` | periodic | `0 4 * * *` |  |  |

##### WAO

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agent Remediation Operand | `periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-far-daily-aws` | periodic | `0 8 * * *` |  |  |
| MDR — Machine Deletion Operand | `periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-mdr-daily-aws` | periodic | `0 9 * * *` |  |  |
| NHC — Node HealthCheck Operand | `periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-nhc-daily-aws` | periodic | `0 6 * * *` |  |  |
| NMO — Node Maintenance Operand | `periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-nmo-daily-aws` | periodic | `0 4 * * *` |  |  |
| SBR — Storage Based Remediation Operand | `periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-sbr-daily-aws` | periodic | `0 7 * * *` |  |  |
| SNR — Self Node Remediation Operand | `periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-snr-daily-aws` | periodic | `0 5 * * *` |  |  |

#### disconnected

`5.0-disconnected`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-weekly-aws-disconnected` | periodic | `0 0 * * 5` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-nhc-weekly-aws-disconnected` | periodic | `0 0 * * 3` |  |  |
| SBR — Storage Based Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-sbr-weekly-aws-disconnected-nfs` | periodic | `0 4 * * 4` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-snr-weekly-aws-disconnected` | periodic | `0 0 * * 4` |  |  |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-nhc-interop-weekly-aws-disconnected` | periodic | `0 12 * * 5` |  |  |

#### konflux

`5.0-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-daily-aws` | periodic | `0 1 * * *` |  |  |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-weekly-aws` | periodic | `0 16 * * 2` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-daily-aws` | periodic | `0 1 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-weekly-aws` | periodic | `0 16 * * 4` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-daily-aws` | periodic | `0 1 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-weekly-aws` | periodic | `0 16 * * 5` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-daily-aws` | periodic | `0 1 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-weekly-aws` | periodic | `0 20 * * 4` |  |  |
| SBR — Storage Based Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-weekly-aws-efs` | periodic | `0 20 * * 3` |  |  |
| SBR — Storage Based Remediation + ODF | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-daily-aws-odf` | periodic | `0 1 * * *` |  |  |
| SBR — Storage Based Remediation + ODF | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-weekly-aws-odf` | periodic | `0 20 * * 2` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-daily-aws` | periodic | `0 1 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-weekly-aws` | periodic | `0 16 * * 3` |  |  |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| RHWA System Tests | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-interop-candidate-daily-aws` | periodic | `0 2 * * *` |  |  |
| RHWA System Tests | `periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-interop-weekly-aws` | periodic | `0 0 * * 6` |  |  |

#### upgrade

`5.0-upgrade`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upgrade-e2e-far-upgrade-aws` | periodic | `0 20 * * 5` |  |  |

#### upstream

`5.0-upstream`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-candidate-daily-aws` | periodic | `0 6 * * *` |  |  |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws` | periodic | `0 4 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-candidate-daily-aws` | periodic | `0 6 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws` | periodic | `0 4 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-candidate-daily-aws` | periodic | `0 6 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws` | periodic | `0 4 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-candidate-daily-aws` | periodic | `0 6 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws` | periodic | `0 4 * * *` |  |  |
| SBR — Storage Based Remediation + ODF | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-candidate-daily-aws-odf` | periodic | `0 6 * * *` |  |  |
| SBR — Storage Based Remediation + ODF | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf` | periodic | `0 4 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-candidate-daily-aws` | periodic | `0 6 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws` | periodic | `0 4 * * *` |  |  |

### Version 4.23

#### konflux

`4.23-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-far-daily-aws` | periodic | `0 3 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-mdr-daily-aws` | periodic | `0 4 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-nhc-daily-aws` | periodic | `0 2 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-nmo-daily-aws` | periodic | `0 5 * * *` |  |  |
| SBR — Storage Based Remediation + ODF | `periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-sbr-daily-aws-odf` | periodic | `0 0 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-snr-daily-aws` | periodic | `0 1 * * *` |  |  |

### Version 4.22

#### disconnected

`4.22-disconnected`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-weekly-aws-disconnected` | periodic | `0 12 * * 4` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-nhc-weekly-aws-disconnected` | periodic | `0 12 * * 2` |  |  |
| SBR — Storage Based Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-sbr-weekly-aws-disconnected-nfs` | periodic | `0 16 * * 3` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-snr-weekly-aws-disconnected` | periodic | `0 12 * * 3` |  |  |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-nhc-interop-weekly-aws-disconnected` | periodic | `0 12 * * 5` |  |  |

#### konflux

`4.22-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-weekly-aws` | periodic | `0 4 * * 2` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-mdr-weekly-aws` | periodic | `0 4 * * 4` |  |  |
| NHC — Node Health Check | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nhc-weekly-aws` | periodic | `0 4 * * 5` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nmo-weekly-aws` | periodic | `0 8 * * 4` |  |  |
| SBR — Storage Based Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-weekly-aws-efs` | periodic | `0 8 * * 3` |  |  |
| SBR — Storage Based Remediation + ODF | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-weekly-aws-odf` | periodic | `0 8 * * 2` |  |  |
| SNR — Self Node Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-snr-weekly-aws` | periodic | `0 4 * * 3` |  |  |

##### Interop

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-nhc-interop-weekly-aws` | periodic | `0 12 * * 5` |  |  |

#### upgrade

`4.22-upgrade`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.22-upgrade-e2e-far-upgrade-aws` | periodic | `0 8 * * 5` |  |  |

### Version 4.21

#### default

`4.21`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-release-0.7-4.21-e2e-far-daily-aws` | periodic | `0 2 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-release-0.6-4.21-e2e-mdr-daily-aws` | periodic | `0 5 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-release-0.11-4.21-e2e-nhc-daily-aws` | periodic | `0 4 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-release-0.20-4.21-e2e-nmo-daily-aws` | periodic | `0 6 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-release-0.12-4.21-e2e-snr-daily-aws` | periodic | `0 3 * * *` |  |  |

#### disconnected

`4.21-disconnected`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| SBR — Storage Based Remediation | `periodic-ci-openshift-rhwa-system-tests-main-4.21-disconnected-e2e-sbr-weekly-aws-disconnected-nfs` | periodic | `0 12 * * 3` |  |  |

### Version 4.20

#### default

`4.20`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.20-e2e-far-daily-aws` | periodic | `0 2 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-e2e-mdr-daily-aws` | periodic | `0 5 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-e2e-nhc-daily-aws` | periodic | `0 4 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.20-e2e-nmo-daily-aws` | periodic | `0 6 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-release-0.11-4.20-e2e-snr-daily-aws` | periodic | `0 3 * * *` |  |  |

#### konflux

`4.20-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.20-konflux-e2e-far-daily-aws` | periodic | `0 14 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-konflux-e2e-mdr-daily-aws` | periodic | `0 17 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-konflux-e2e-nhc-daily-aws` | periodic | `0 16 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.20-konflux-e2e-nmo-daily-aws` | periodic | `0 18 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-release-0.11-4.20-konflux-e2e-snr-daily-aws` | periodic | `0 15 * * *` |  |  |

### Version 4.18

#### default

`4.18`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.18-e2e-far-daily-aws` | periodic | `0 2 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-e2e-mdr-daily-aws` | periodic | `0 5 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-e2e-nhc-daily-aws` | periodic | `0 4 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.18-e2e-nmo-daily-aws` | periodic | `0 6 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-release-0.11-4.18-e2e-snr-daily-aws` | periodic | `0 3 * * *` |  |  |

#### konflux

`4.18-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.18-konflux-e2e-far-daily-aws` | periodic | `0 14 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-konflux-e2e-mdr-daily-aws` | periodic | `0 17 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-konflux-e2e-nhc-daily-aws` | periodic | `0 16 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.18-konflux-e2e-nmo-daily-aws` | periodic | `0 18 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-release-0.11-4.18-konflux-e2e-snr-daily-aws` | periodic | `0 15 * * *` |  |  |

### Version 4.16

#### default

`4.16`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.16-e2e-far-daily-aws` | periodic | `0 2 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-e2e-mdr-daily-aws` | periodic | `0 5 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-e2e-nhc-daily-aws` | periodic | `0 4 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.16-e2e-nmo-daily-aws` | periodic | `0 6 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-release-0.11-4.16-e2e-snr-daily-aws` | periodic | `0 3 * * *` |  |  |

#### konflux

`4.16-konflux`

##### Operators

| Operator | Name | Type | Cron | Optional | Always run |
| --- | --- | --- | --- | --- | --- |
| FAR — Fence Agents Remediation | `periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.16-konflux-e2e-far-daily-aws` | periodic | `0 14 * * *` |  |  |
| MDR — Machine Deletion Remediation | `periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-konflux-e2e-mdr-daily-aws` | periodic | `0 17 * * *` |  |  |
| NHC — Node Health Check | `periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-konflux-e2e-nhc-daily-aws` | periodic | `0 16 * * *` |  |  |
| NMO — Node Maintenance Operator | `periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.16-konflux-e2e-nmo-daily-aws` | periodic | `0 18 * * *` |  |  |
| SNR — Self Node Remediation | `periodic-ci-medik8s-self-node-remediation-release-0.11-4.16-konflux-e2e-snr-daily-aws` | periodic | `0 15 * * *` |  |  |

## Other

_None._
