# wao testing

## test setup
```
export KUBECONFIG=/absolute/path/to/kubeconfig
export ECO_TEST_FEATURES=snr-operator
export ECO_TEST_LABELS='operator:snr && tier:acceptance'
export ECO_REPORTS_DUMP_DIR="$(mktemp -d)"
export WORKLOAD_IMAGE=registry.access.redhat.com/ubi9/ubi-minimal:latest
```

- [Environment](#environment)
- [SNR](#snr)
  - [Test 1:](#test-1) - passed
  - [Test 2:](#test-2) - passed
- [SBR](#sbr)
  - [Test 3:](#test-3) - passed
  - [Test 4:](#test-4) - failed
    - fails the same way as rhwa-5.8 in periodic https://gcsweb-test-platform-results-ci.apps.ci.l2s4.p1.openshiftapps.com/gcs/test-platform-results/logs/periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf/2114567810272202752/artifacts/e2e-system-tests-sbr-daily-aws-odf/e2e-test/build-log.txt
- [NHC](#nhc)
  - [Test 5:](#test-5) - passed
  - [Test 6:](#test-6) - passed


versions
```
oc version
Client Version: 4.8.11
Server Version: 5.0.0-rc.7
Kubernetes Version: v1.36.5
whayutin@whayutin-thinkpadp1gen7:~/OPENSHIFT/git/MEDIK8S/wao_poc$ oc get csv
NAME                                    DISPLAY                          VERSION   RELEASE   REPLACES   PHASE
workload-availability-operator.v0.1.0   Workload Availability Operator   0.1.0                          Succeeded

```

## SNR
- env
```
oc get all
W1026 14:22:46.802107  349520 warnings.go:70] apps.openshift.io/v1 DeploymentConfig is deprecated in v4.14+, unavailable no sooner than v6.0+
NAME                                                                  READY   STATUS    RESTARTS        AGE
pod/engineering-whayutin-workload-availability-operator-bundle-dev    1/1     Running   0               55m
pod/self-node-remediation-controller-manager-5d64b6bb55-h6bjx         1/1     Running   0               47m
pod/self-node-remediation-controller-manager-5d64b6bb55-vx472         1/1     Running   0               47m
pod/self-node-remediation-ds-8jrhn                                    1/1     Running   0               5m42s
pod/self-node-remediation-ds-9wddw                                    1/1     Running   0               5m55s
pod/self-node-remediation-ds-b5tq6                                    1/1     Running   0               5m28s
pod/self-node-remediation-ds-hvl4h                                    1/1     Running   0               5m49s
pod/self-node-remediation-ds-r7kdr                                    1/1     Running   0               6m2s
pod/self-node-remediation-ds-wcnqn                                    1/1     Running   0               5m35s
pod/workload-availability-operator-controller-manager-5495bfd9kklck   1/1     Running   3 (3m41s ago)   52m

NAME                                                               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
service/self-node-remediation-controller-manager-metrics-service   ClusterIP   172.30.110.197   <none>        8443/TCP   47m
service/self-node-remediation-webhook-service                      ClusterIP   172.30.26.125    <none>        443/TCP    47m

NAME                                      DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
daemonset.apps/self-node-remediation-ds   5         5         5       5            5           <none>          46m

NAME                                                                READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/self-node-remediation-controller-manager            2/2     2            2           47m
deployment.apps/workload-availability-operator-controller-manager   1/1     1            1           52m

NAME                                                                           DESIRED   CURRENT   READY   AGE
replicaset.apps/self-node-remediation-controller-manager-5d64b6bb55            2         2         2       47m
replicaset.apps/workload-availability-operator-controller-manager-5495bfd98b   1         1         1       52m
```

### test 1
```
go run github.com/onsi/ginkgo/v2/ginkgo -v --no-color   --focus="Verify SNR conditions with non-existent node name" ./tests/snr-operator/ 2>&1 | tee /tmp/test1
```

```
Running Suite: SNR - /home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/snr-operator
[medik8s, snr] 
==============================================================================================
Random Seed: 1793045580

Will run 1 of 22 specs
SSSSSSSSSSSSSSSSSSSSS
------------------------------
SNR Processing Condition tests when SNR targets a non-existent node Verify SNR conditions with non-existent node name [operator:snr, 70584, test_id:70584, tier:acceptance, disruption:nondestructive, platform:any, frequency:weekly, component:controller]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/snr-operator/tests/processing_conditions.go:105
  STEP: Verify SNR deployment is ready @ 10/26/26 14:13:01.556
  STEP: Verifying test node name does not exist in the cluster @ 10/26/26 14:13:01.798
  STEP: Creating SNR with non-existent node name @ 10/26/26 14:13:01.886
  STEP: Waiting for Processing and Succeeded conditions to reflect node-not-found state @ 10/26/26 14:13:01.986
• [5.583 seconds]
------------------------------
[ReportAfterSuite] 
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/snr-operator/snr_suite_test.go:30
[ReportAfterSuite] PASSED [0.001 seconds]
------------------------------
[ReportAfterSuite] Autogenerated ReportAfterSuite for --junit-report
autogenerated by Ginkgo
[ReportAfterSuite] PASSED [0.001 seconds]
------------------------------

Ran 1 of 22 Specs in 5.584 seconds
SUCCESS! -- 1 Passed | 0 Failed | 0 Pending | 21 Skipped
PASS

Ginkgo ran 1 suite in 6.694960704s
Test Suite Passed

```
### test 2
```
go run github.com/onsi/ginkgo/v2/ginkgo -v --no-color   --focus="Verify SNR auto-detects softdog path" ./tests/snr-operator/ 2>&1 | tee /tmp/test2
```
```
Running Suite: SNR - /home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/snr-operator
[medik8s, snr] 
==============================================================================================
Random Seed: 1793045761

Will run 1 of 22 specs
SSSSSSSSSSSSSSSSSSS
------------------------------
SNR Config Lifecycle tests when SNRC watchdog path is set to an invalid path Verify SNR auto-detects softdog path [snr, 50770, test_id:50770, tier:acceptance, disruption:nondestructive, platform:any, frequency:weekly, component:controller]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/snr-operator/tests/config_lifecycle.go:44
  STEP: Verify SNR deployment is ready @ 10/26/26 14:16:02.269
  STEP: Reading current SNRC to preserve original watchdog path @ 10/26/26 14:16:02.509
  STEP: Capturing pre-patch DS pod UIDs @ 10/26/26 14:16:02.584
  STEP: Patching SNRC with invalid watchdog path /dev/foo @ 10/26/26 14:16:02.711
  STEP: Waiting for DS pods to be replaced (new UIDs) @ 10/26/26 14:16:02.777
  STEP: Checking SNR DS pod logs for softdog auto-detection message @ 10/26/26 14:16:43.947
  STEP: DeferCleanup: restoring original watchdog path @ 10/26/26 14:16:44.069
  STEP: DeferCleanup: waiting for DS pods to be running after restore @ 10/26/26 14:16:44.124
• [41.914 seconds]
------------------------------
SS
------------------------------
[ReportAfterSuite] 
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/snr-operator/snr_suite_test.go:30
[ReportAfterSuite] PASSED [0.001 seconds]
------------------------------
[ReportAfterSuite] Autogenerated ReportAfterSuite for --junit-report
autogenerated by Ginkgo
[ReportAfterSuite] PASSED [0.001 seconds]
------------------------------

Ran 1 of 22 Specs in 41.915 seconds
SUCCESS! -- 1 Passed | 0 Failed | 0 Pending | 21 Skipped
PASS

Ginkgo ran 1 suite in 42.989279749s
Test Suite Passed

```
## SBR
### test 3
```
 go run github.com/onsi/ginkgo/v2/ginkgo -v --no-color \
  --focus="Discover /dev/watchdog\* devices on all cluster nodes" \
  ./tests/sbr-operator/ | tee /tmp/test3
2026/10/26 14:57:06 Creating new GeneralConfig struct
2026/10/26 14:57:06 Creating new Medik8sConfig struct
2026/10/26 14:57:06 Creating new GeneralConfig struct
2026/10/26 14:57:06 Creating new GeneralConfig struct
Running Suite: SBR - /home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/sbr-operator
[medik8s, sbr] 
==============================================================================================
Random Seed: 1793048225

Will run 1 of 30 specs
------------------------------
[BeforeSuite] 
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/sbr-operator/sbr_suite_test.go:30
  STEP: Checking if Self Node Remediation (SNR) operator is installed @ 10/26/26 14:57:06.956
  ✓ SNR operator is installed (CRD "selfnoderemediationconfigs.self-node-remediation.medik8s.io" found)
  STEP: Checking SNR SelfNodeRemediationConfig for isSoftwareRebootEnabled setting @ 10/26/26 14:57:07.138
  ⚠ WARNING: SelfNodeRemediationConfig openshift-workload-availability/self-node-remediation-config has isSoftwareRebootEnabled: true
    This may interfere with SBR watchdog-based fencing tests
    RECOMMENDATION: Set spec.isSoftwareRebootEnabled: false
[BeforeSuite] PASSED [0.292 seconds]
------------------------------
SSSSS
------------------------------
SBR Debug — Cluster Watchdog Inventory Discover /dev/watchdog* devices on all cluster nodes [operator:sbr, component:post-deploy, 90163, test_id:90163, disruption:nondestructive, tier:smoke, platform:any, component:controller, frequency:presubmit]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/sbr-operator/tests/sbr.go:62
  STEP: Probing 6 node(s) for /dev/watchdog* devices @ 10/26/26 14:57:07.332
  STEP: Creating watchdog discovery pod on node master-0 @ 10/26/26 14:57:07.332
  STEP: Creating watchdog discovery pod on node master-1 @ 10/26/26 14:57:10.936
  STEP: Creating watchdog discovery pod on node master-2 @ 10/26/26 14:57:15.378
  STEP: Creating watchdog discovery pod on node worker-0 @ 10/26/26 14:57:19.838
  STEP: Creating watchdog discovery pod on node worker-1 @ 10/26/26 14:57:24.33
  STEP: Creating watchdog discovery pod on node worker-5 @ 10/26/26 14:57:28.825
  === /dev/watchdog* Inventory ===
    master-0: [/dev/watchdog /dev/watchdog0 /dev/watchdog1]
    master-1: [/dev/watchdog /dev/watchdog0 /dev/watchdog1]
    master-2: [/dev/watchdog /dev/watchdog0]
    worker-0: [/dev/watchdog /dev/watchdog0 /dev/watchdog1]
    worker-1: [/dev/watchdog /dev/watchdog0 /dev/watchdog1]
    worker-5: [/dev/watchdog /dev/watchdog0 /dev/watchdog1]
• [26.397 seconds]
------------------------------
SSSSSSSSSSSSSSSSSSSSSSSS
------------------------------
[ReportAfterSuite] 
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/sbr-operator/sbr_suite_test.go:114
[ReportAfterSuite] PASSED [0.002 seconds]
------------------------------
[ReportAfterSuite] Autogenerated ReportAfterSuite for --junit-report
autogenerated by Ginkgo
[ReportAfterSuite] PASSED [0.002 seconds]
------------------------------

Ran 1 of 30 Specs in 26.691 seconds
SUCCESS! -- 1 Passed | 0 Failed | 0 Pending | 29 Skipped
PASS

Ginkgo ran 1 suite in 28.479715737s
Test Suite Passed
```
### test 4

```
go run github.com/onsi/ginkgo/v2/ginkgo -v --no-color \
  --focus="Verify SBRC detectOnlyMode field" \
  ./tests/sbr-operator/ 2>&1 | tee /tmp/test4
2026/10/26 15:03:21 Creating new GeneralConfig struct
2026/10/26 15:03:21 Creating new Medik8sConfig struct
2026/10/26 15:03:21 Creating new GeneralConfig struct
2026/10/26 15:03:21 Creating new GeneralConfig struct
Running Suite: SBR - /home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/sbr-operator
[medik8s, sbr] 
==============================================================================================
Random Seed: 1793048600

Will run 1 of 30 specs
------------------------------
[BeforeSuite] 
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/sbr-operator/sbr_suite_test.go:30
  STEP: Checking if Self Node Remediation (SNR) operator is installed @ 10/26/26 15:03:21.856
  ✓ SNR operator is installed (CRD "selfnoderemediationconfigs.self-node-remediation.medik8s.io" found)
  STEP: Checking SNR SelfNodeRemediationConfig for isSoftwareRebootEnabled setting @ 10/26/26 15:03:22.047
  ⚠ WARNING: SelfNodeRemediationConfig openshift-workload-availability/self-node-remediation-config has isSoftwareRebootEnabled: true
    This may interfere with SBR watchdog-based fencing tests
    RECOMMENDATION: Set spec.isSoftwareRebootEnabled: false
[BeforeSuite] PASSED [0.279 seconds]
------------------------------
S
------------------------------
SBR Functional — detectOnlyMode Verify SBRC detectOnlyMode field: spec reflection, storage-fault suppression, toggle, and DaemonSet GC [operator:sbr, 88876, test_id:88876, tier:acceptance, frequency:nightly, disruption:nondestructive, platform:any, component:controller]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/sbr-operator/tests/detect_only.go:514
  STEP: Verifying SBR operator deployment is ready @ 10/26/26 15:03:22.135
  STEP: Discovering RWX storage class @ 10/26/26 15:03:22.275
  Auto-discovered CephFS StorageClass: ocs-external-storagecluster-cephfs (provisioner: openshift-storage.cephfs.csi.ceph.com)
  Using storage class: ocs-external-storagecluster-cephfs
  STEP: Listing schedulable worker nodes @ 10/26/26 15:03:22.316
  Skipping node worker-0 (SBR controller pod runs there)
  Skipping node worker-1 (SBR controller pod runs there)
  STEP: Cleaning up any stale detectOnly StorageBasedRemediationConfig from a previous run @ 10/26/26 15:03:22.516
  STEP: Waiting for stale StorageBasedRemediationConfig to be fully removed before recreating @ 10/26/26 15:03:22.613
  Skipping watchdog-keepalive pods — SBR_TEST_RHWA1068 not set (RHWA-1068 regression test will be skipped)
  STEP: Creating StorageBasedRemediationConfig with detectOnlyMode: Enabled @ 10/26/26 15:03:22.652
  STEP: Waiting for agent DaemonSet pods to be Running with detectOnlyMode: Enabled @ 10/26/26 15:03:22.706
  STEP: Fetching the StorageBasedRemediationConfig from the cluster @ 10/26/26 15:03:48.369
  STEP: Patching StorageBasedRemediationConfig to detectOnlyMode: Disabled @ 10/26/26 15:03:48.422
  STEP: Verifying detectOnlyMode is now Disabled in the StorageBasedRemediationConfig spec @ 10/26/26 15:03:48.473
  STEP: Verifying agent DaemonSet rolls out running pods with detectOnlyMode: Disabled @ 10/26/26 15:03:48.529

```
- config
```
 oc get storagebasedremediationconfigs.storage-based-remediation.medik8s.io test-sbrc-detect-only -o yaml
apiVersion: storage-based-remediation.medik8s.io/v1alpha1
kind: StorageBasedRemediationConfig
metadata:
  creationTimestamp: "2026-10-26T21:03:22Z"
  finalizers:
  - sbr-operator.medik8s.io/cleanup
  generation: 2
  name: test-sbrc-detect-only
  namespace: openshift-workload-availability
  resourceVersion: "350923"
  uid: d26ea930-7d93-418d-9d2c-cf53afdbec0c
spec:
  detectOnlyMode: Disabled
  sbrTimeoutSeconds: 10
  sharedStorageClass: ocs-external-storagecluster-cephfs
  watchdogPath: /dev/watchdog
status:
  conditions:
  - lastTransitionTime: "2026-10-26T21:03:33Z"
    message: 0 of 3 SBR agent pods are ready
    observedGeneration: 2
    reason: PodsNotReady
    status: "False"
    type: DaemonSetReady
  - lastTransitionTime: "2026-10-26T21:03:33Z"
    message: Shared storage PVC 'test-sbrc-detect-only-shared-storage' is configured
    observedGeneration: 2
    reason: SharedStorageConfigured
    status: "True"
    type: SharedStorageReady
  - lastTransitionTime: "2026-10-26T21:03:33Z"
    message: 'StorageBasedRemediationConfig is not ready: DaemonSet not ready, Storage
      write check not yet confirmed'
    observedGeneration: 2
    reason: NotReady
    status: "False"
    type: Ready
  storageValidation:
    lastProbeTime: "2026-10-26T21:03:52Z"
    message: Waiting for at least 2 of 3 SBR agents to become ready before confirming
      concurrent write

```
```
whayutin@whayutin-thinkpadp1gen7:~/OPENSHIFT/git/MEDIK8S/wao_poc$ oc get all
W1026 15:11:23.391900  509861 warnings.go:70] apps.openshift.io/v1 DeploymentConfig is deprecated in v4.14+, unavailable no sooner than v6.0+
NAME                                                                  READY   STATUS             RESTARTS       AGE
pod/engineering-whayutin-workload-availability-operator-bundle-dev    1/1     Running            0              103m
pod/sbr-agent-test-sbrc-detect-only-94ws8                             0/1     CrashLoopBackOff   6 (2m8s ago)   7m34s
pod/sbr-agent-test-sbrc-detect-only-9ws79                             0/1     CrashLoopBackOff   6 (115s ago)   7m34s
pod/sbr-agent-test-sbrc-detect-only-nf28n                             0/1     CrashLoopBackOff   6 (119s ago)   7m34s
pod/sbr-operator-controller-manager-6866c7f6c6-g7f8h                  1/1     Running            0              17m
pod/sbr-operator-controller-manager-6866c7f6c6-gwzbw                  1/1     Running            0              17m
pod/self-node-remediation-controller-manager-5d64b6bb55-h6bjx         1/1     Running            0              95m
pod/self-node-remediation-controller-manager-5d64b6bb55-vx472         1/1     Running            0              95m
pod/self-node-remediation-ds-8jrhn                                    1/1     Running            0              54m
pod/self-node-remediation-ds-9wddw                                    1/1     Running            0              54m
pod/self-node-remediation-ds-b5tq6                                    1/1     Running            0              54m
pod/self-node-remediation-ds-hvl4h                                    1/1     Running            0              54m
pod/self-node-remediation-ds-r7kdr                                    1/1     Running            1              54m
pod/self-node-remediation-ds-wcnqn                                    1/1     Running            0              54m
pod/test-sbrc-detect-only-sbr-device-init-gr2gc                       0/1     Completed          0              7m59s
pod/workload-availability-operator-controller-manager-5495bfd9kklck   1/1     Running            3 (52m ago)    100m

NAME                                                               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
service/sbr-operator-controller-manager-metrics-service            ClusterIP   172.30.53.101    <none>        8443/TCP   17m
service/self-node-remediation-controller-manager-metrics-service   ClusterIP   172.30.110.197   <none>        8443/TCP   95m
service/self-node-remediation-webhook-service                      ClusterIP   172.30.26.125    <none>        443/TCP    95m

NAME                                             DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR                                            AGE
daemonset.apps/sbr-agent-test-sbrc-detect-only   3         3         0       3            0           kubernetes.io/os=linux,node-role.kubernetes.io/worker=   7m49s
daemonset.apps/self-node-remediation-ds          6         6         6       6            6           <none>                                                   95m

NAME                                                                READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/sbr-operator-controller-manager                     2/2     2            2           17m
deployment.apps/self-node-remediation-controller-manager            2/2     2            2           95m
deployment.apps/workload-availability-operator-controller-manager   1/1     1            1           100m

NAME                                                                           DESIRED   CURRENT   READY   AGE
replicaset.apps/sbr-operator-controller-manager-6866c7f6c6                     2         2         2       17m
replicaset.apps/self-node-remediation-controller-manager-5d64b6bb55            2         2         2       95m
replicaset.apps/workload-availability-operator-controller-manager-5495bfd98b   1         1         1       100m

NAME                                              STATUS     COMPLETIONS   DURATION   AGE
job.batch/test-sbrc-detect-only-sbr-device-init   Complete   1/1           10s        8m
whayutin@whayutin-thinkpadp1gen7:~/OPENSHIFT/git/MEDIK8S/wao_poc$ 
```
```
 oc describe pod/sbr-agent-test-sbrc-detect-only-94ws8
Name:                 sbr-agent-test-sbrc-detect-only-94ws8
Namespace:            openshift-workload-availability
Priority:             2000001000
Priority Class Name:  system-node-critical
Node:                 worker-5/192.168.126.26
Start Time:           Mon, 26 Oct 2026 15:03:48 -0600
Labels:               app=sbr-agent
                      component=sbr-agent
                      controller-revision-hash=cdc6746ff
                      managed-by=sbr-operator
                      pod-template-generation=2
                      sbrconfig=test-sbrc-detect-only
                      version=latest
Annotations:          k8s.ovn.org/pod-networks:
                        {"default":{"ip_addresses":["10.128.2.24/23"],"mac_address":"0a:58:0a:80:02:18","gateway_ips":["10.128.2.1"],"routes":[{"dest":"10.128.0.0...
                      k8s.v1.cni.cncf.io/network-status:
                        [{
                            "name": "ovn-kubernetes",
                            "interface": "eth0",
                            "ips": [
                                "10.128.2.24"
                            ],
                            "mac": "0a:58:0a:80:02:18",
                            "default": true,
                            "dns": {}
                        }]
                      openshift.io/scc: privileged
                      prometheus.io/scrape: false
                      security.openshift.io/validated-scc-subject-type: serviceaccount
Status:               Running
IP:                   10.128.2.24
IPs:
  IP:           10.128.2.24
Controlled By:  DaemonSet/sbr-agent-test-sbrc-detect-only
Containers:
  sbr-agent:
    Container ID:  cri-o://c3dd9682fcd8d53ddba5b9d94c568c745a08530924425f5cf5e9768a573e5dd7
    Image:         quay.io/medik8s/storage-based-remediation-agent:wao
    Image ID:      quay.io/medik8s/storage-based-remediation-agent@sha256:3faaab8327996fd0fb4650dbe12c0ee7428d3e42423b094580ed4186436d545a
    Ports:         8080/TCP, 8082/TCP
    Host Ports:    0/TCP, 0/TCP
    Args:
      --watchdog-path=/dev/watchdog
      --log-level=debug
      --cluster-name=test-sbrc-detect-only
      --sbr-config-name=test-sbrc-detect-only
      --stale-node-timeout=1h0m0s
      --io-timeout=2s
      --reboot-method=systemctl-reboot
      --sbr-timeout-seconds=10
      --max-consecutive-failures=7
      --sbr-update-interval=1.666666666s
      --peer-check-interval=1.666666666s
      --sbr-device=/dev/sbr/sbr-device
      --sbr-file-locking=true
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
      Started:      Mon, 26 Oct 2026 15:09:14 -0600
      Finished:     Mon, 26 Oct 2026 15:09:14 -0600
    Ready:          False
    Restart Count:  6
    Limits:
      cpu:     100m
      memory:  256Mi
    Requests:
      cpu:      50m
      memory:   128Mi
    Liveness:   exec [/bin/sh -c grep -l sbr-agent /proc/*/cmdline 2>/dev/null] delay=30s timeout=10s period=30s #success=1 #failure=3
    Readiness:  exec [/bin/sh -c test -f /var/run/sbr-agent/preflight-ok && test -c /dev/watchdog && grep -l sbr-agent /proc/*/cmdline 2>/dev/null] delay=60s timeout=5s period=10s #success=1 #failure=6
    Startup:    exec [/bin/sh -c grep -l sbr-agent /proc/*/cmdline 2>/dev/null] delay=5s timeout=5s period=5s #success=1 #failure=6
    Environment:
      NODE_NAME:       (v1:spec.nodeName)
      POD_NAME:       sbr-agent-test-sbrc-detect-only-94ws8 (v1:metadata.name)
      POD_NAMESPACE:  openshift-workload-availability (v1:metadata.namespace)
      POD_IP:          (v1:status.podIP)
    Mounts:
      /dev from dev (rw)
      /dev/sbr from shared-storage (rw)
      /proc from proc (ro)
      /sys from sys (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-6szh5 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       False 
  ContainersReady             False 
  PodScheduled                True 
Volumes:
  sys:
    Type:          HostPath (bare host directory volume)
    Path:          /sys
    HostPathType:  Directory
  proc:
    Type:          HostPath (bare host directory volume)
    Path:          /proc
    HostPathType:  Directory
  dev:
    Type:          HostPath (bare host directory volume)
    Path:          /dev
    HostPathType:  Directory
  shared-storage:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  test-sbrc-detect-only-shared-storage
    ReadOnly:   false
  kube-api-access-6szh5:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
    ConfigMapName:           openshift-service-ca.crt
    ConfigMapOptional:       <nil>
QoS Class:                   Burstable
Node-Selectors:              kubernetes.io/os=linux
                             node-role.kubernetes.io/worker=
Tolerations:                 :NoSchedule op=Exists
                             :NoExecute op=Exists
                             CriticalAddonsOnly op=Exists
Events:
  Type     Reason          Age                    From               Message
  ----     ------          ----                   ----               -------
  Normal   Scheduled       8m25s                  default-scheduler  Successfully assigned openshift-workload-availability/sbr-agent-test-sbrc-detect-only-94ws8 to worker-5
  Normal   AddedInterface  8m24s                  multus             Add eth0 [10.128.2.24/23] from ovn-kubernetes
  Normal   Pulled          3m (x7 over 8m24s)     kubelet            Container image "quay.io/medik8s/storage-based-remediation-agent:wao" already present on machine and can be accessed by the pod
  Normal   Created         2m59s (x7 over 8m24s)  kubelet            Container created
  Normal   Started         2m59s (x7 over 8m24s)  kubelet            Container started
  Warning  BackOff         13s (x25 over 8m22s)   kubelet            Back-off restarting failed container sbr-agent in pod sbr-agent-test-sbrc-detect-only-94ws8_openshift-workload-availability(262bcb21-1c61-496e-9e99-8f44ef1a0204)
```

## NHC 

### Test 5

```
go run github.com/onsi/ginkgo/v2/ginkgo -v --no-color \
  --focus="should update observed nodes when selector is edited" \
  ./tests/nhc-operator/ 2>&1 | tee /tmp/test5
2026/10/26 19:40:15 Creating new GeneralConfig struct
2026/10/26 19:40:15 Creating new Medik8sConfig struct
2026/10/26 19:40:15 Creating new GeneralConfig struct
2026/10/26 19:40:15 Creating new GeneralConfig struct
Running Suite: NHC - /home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator
[medik8s, nhc] 
==============================================================================================
Random Seed: 1793065214

Will run 1 of 29 specs
SSSSSSSSSS
------------------------------
NHC Functional -- Selector and CR Management should update observed nodes when selector is edited [Serial, operator:nhc, nhc, disruption:nondestructive, frequency:weekly, 56938, test_id:56938, tier:acceptance, platform:any, component:remediation]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator/tests/nhc_remediation_trigger.go:569
  STEP: Checking SNR CRD is installed @ 10/26/26 19:40:15.629
  STEP: Verifying NHC operator deployment is ready @ 10/26/26 19:40:15.816
  STEP: Creating NHC CR for workers @ 10/26/26 19:40:15.941
  STEP: Waiting for NHC to reach Enabled phase @ 10/26/26 19:40:16.038
  STEP: Verifying observed nodes > 0 @ 10/26/26 19:40:21.139
  STEP: Editing NHC selector to non-existent key via merge patch @ 10/26/26 19:40:21.309
  STEP: Verifying observed nodes dropped to 0 @ 10/26/26 19:40:21.359
  STEP: Verifying NHC is still Enabled (not crashed) @ 10/26/26 19:40:21.514
  STEP: Verifying invalid selector operator value is rejected by webhook @ 10/26/26 19:40:21.579
  Invalid operator edit rejected (expected): admission webhook "vnodehealthcheck.kb.io" denied the request: Invalid selector: "doesNotExist" is not a valid label selector operator
  STEP: Verifying empty selector is rejected by webhook @ 10/26/26 19:40:21.718
  Empty selector edit rejected (expected): admission webhook "vnodehealthcheck.kb.io" denied the request: Selector is mandatory
  STEP: Verifying NHC state unchanged after rejected edits @ 10/26/26 19:40:21.792
• [11.448 seconds]
------------------------------
SSSSSSSSSSSSSSSSSS
------------------------------
[ReportAfterSuite] 
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator/nhc_suite_test.go:30
[ReportAfterSuite] PASSED [0.002 seconds]
------------------------------
[ReportAfterSuite] Autogenerated ReportAfterSuite for --junit-report
autogenerated by Ginkgo
[ReportAfterSuite] PASSED [0.002 seconds]
------------------------------

Ran 1 of 29 Specs in 11.449 seconds
SUCCESS! -- 1 Passed | 0 Failed | 0 Pending | 28 Skipped
PASS

```

### test 6 

```
go run github.com/onsi/ginkgo/v2/ginkgo -v --no-color \
  --focus="NHC Escalation -- Validation and Webhook" \
  ./tests/nhc-operator/ 2>&1 | tee /tmp/test6
2026/10/26 20:01:12 Creating new GeneralConfig struct
2026/10/26 20:01:12 Creating new Medik8sConfig struct
2026/10/26 20:01:12 Creating new GeneralConfig struct
2026/10/26 20:01:12 Creating new GeneralConfig struct
Running Suite: NHC - /home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator
[medik8s, nhc] 
==============================================================================================
Random Seed: 1793066471

Will run 4 of 29 specs
S
------------------------------
NHC Escalation -- Validation and Webhook escalation webhook validation Verifying escalation order field validation [Serial, operator:nhc, nhc, disruption:nondestructive, frequency:weekly, 60863, test_id:60863, tier:acceptance, platform:any, component:webhook]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator/tests/nhc_escalation_validation.go:71
  STEP: Verifying NHC controller deployment is ready @ 10/26/26 20:01:12.69
  STEP: Checking SNR CRD is installed @ 10/26/26 20:01:12.91
  STEP: Pre-cleaning stale NHC CRs from previous interrupted runs @ 10/26/26 20:01:12.99
  STEP: Attempting to create NHC with missing order field @ 10/26/26 20:01:13.307
  STEP: Attempting to create NHC with duplicate order values @ 10/26/26 20:01:13.399
  STEP: Creating NHC with escalation order values exceeding int32 max (accepted) @ 10/26/26 20:01:13.487
• [7.091 seconds]
------------------------------
NHC Escalation -- Validation and Webhook escalation webhook validation Verifying escalation timeout field is required and has minimum value [Serial, operator:nhc, nhc, disruption:nondestructive, frequency:weekly, 60862, test_id:60862, tier:acceptance, platform:any, component:webhook]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator/tests/nhc_escalation_validation.go:116
  STEP: Attempting to create NHC with missing timeout field @ 10/26/26 20:01:19.781
  STEP: Attempting to create NHC with timeout below minimum (30s < 60s) @ 10/26/26 20:01:19.874
• [0.553 seconds]
------------------------------
NHC Escalation -- Validation and Webhook escalation webhook validation Verifying duplicate remediator kind is forbidden in escalation chain [Serial, operator:nhc, nhc, disruption:nondestructive, frequency:weekly, 66838, test_id:66838, tier:acceptance, platform:any, component:webhook]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator/tests/nhc_escalation_validation.go:146
  STEP: Attempting to create NHC with two TestRemediation templates (same Kind) @ 10/26/26 20:01:20.334
• [1.805 seconds]
------------------------------
NHC Escalation -- Validation and Webhook escalation webhook validation Verifying duplicate remediator kind is accepted when templates support multiple [Serial, operator:nhc, nhc, disruption:nondestructive, frequency:weekly, 74932, test_id:74932, tier:acceptance, platform:any, component:webhook]
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator/tests/nhc_escalation_validation.go:166
  STEP: Creating two same-Kind TestRemediationTemplates that support multiple templates @ 10/26/26 20:01:22.139
  STEP: Creating MultiTemplateRemediationTemplate CRD @ 10/26/26 20:01:22.139
  STEP: Creating two annotated MultiTemplateRemediationTemplate CRs @ 10/26/26 20:01:22.25
  STEP: Creating RBAC for the NHC webhook to list MultiTemplateRemediationTemplate CRs @ 10/26/26 20:01:24.408
  STEP: Creating NHC with two same-Kind templates carrying the multiple-templates annotation @ 10/26/26 20:01:24.554
• [9.092 seconds]
------------------------------
SSSSSSSSSSSSSSSSSSSSSSSS
------------------------------
[ReportAfterSuite] 
/home/whayutin/OPENSHIFT/git/MEDIK8S/rhwa-system-tests/tests/nhc-operator/nhc_suite_test.go:30
[ReportAfterSuite] PASSED [0.004 seconds]
------------------------------
[ReportAfterSuite] Autogenerated ReportAfterSuite for --junit-report
autogenerated by Ginkgo
[ReportAfterSuite] PASSED [0.001 seconds]
------------------------------

Ran 4 of 29 Specs in 18.542 seconds
SUCCESS! -- 4 Passed | 0 Failed | 0 Pending | 25 Skipped
PASS

Ginkgo ran 1 suite in 19.641077619s
Test Suite Passed

```



