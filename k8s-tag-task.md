# Kubernetes: bad image tag, then fix

## Steps

1. Applied the Deployment with `image: tasks-api:local`. Both pods reached `Running`.
2. Changed the image to `tasks-api:does-not-exist` and applied. The new pod went to `ErrImagePull`, then `ImagePullBackOff`.
3. Changed the tag back to `tasks-api:local` and applied. The rollout finished.

## Events line that names the problem

```
Warning  Failed  Failed to pull image "tasks-api:does-not-exist": ... pull access denied, repository does not exist or may require authorization
```

The tag `does-not-exist` is not in the registry, so the kubelet cannot pull it.

## Pod YAML: who wrote which lines

`kubectl get pod tasks-api-7d947c9f44-mvbcd -o yaml` on the running pod. Markers: **[W]** I wrote it in the Deployment's pod template, **[C]** the cluster added it.

```yaml
apiVersion: v1                                  # [C] default
kind: Pod                                       # [C] default
metadata:
  creationTimestamp: "2026-11-28T16:56:17Z"     # [C]
  generateName: tasks-api-7d947c9f44-           # [C] set by the ReplicaSet
  generation: 1                                 # [C]
  labels:
    app: tasks-api                              # [W] from template labels
    pod-template-hash: 7d947c9f44               # [C]
  name: tasks-api-7d947c9f44-mvbcd              # [C]
  namespace: default                            # [C]
  ownerReferences: [...]                        # [C] ReplicaSet owns the pod
  resourceVersion: "660"                        # [C]
  uid: 64d43b62-...                             # [C]
spec:
  containers:
  - env:
    - name: NORMALIZER_URL                      # [W]
      value: http://title-normalizer-service:5001  # [W] (cluster normalized the quotes away)
    image: tasks-api:local                      # [W]
    imagePullPolicy: IfNotPresent               # [C] default for non-latest tags
    name: web                                   # [W]
    resources: {}                               # [C] default
    terminationMessagePath: /dev/termination-log   # [C]
    terminationMessagePolicy: File              # [C]
    volumeMounts: [...]                         # [C] service account token
  dnsPolicy: ClusterFirst                       # [C]
  enableServiceLinks: true                      # [C]
  nodeName: kind-app-cluster-control-plane      # [C] scheduler
  preemptionPolicy: PreemptLowerPriority        # [C]
  priority: 0                                   # [C]
  restartPolicy: Always                         # [C]
  schedulerName: default-scheduler              # [C]
  securityContext: {}                           # [C]
  serviceAccount: default                       # [C]
  serviceAccountName: default                   # [C]
  terminationGracePeriodSeconds: 30             # [C]
  tolerations: [...]                            # [C] added by the API server
  volumes: [...]                                # [C]
status:                                         # [C] all of status is written by the cluster
  conditions: [...]
  containerStatuses:
  - containerID: containerd://dd82a89...        # [C]
    image: docker.io/library/tasks-api:local    # [C] resolved name
    imageID: docker.io/library/import-2026-11-28@sha256:c608...  # [C]
    ready: true                                 # [C]
    restartCount: 0                             # [C]
    state: {running: {startedAt: ...}}          # [C]
  hostIP: 172.18.0.2                            # [C]
  phase: Running                                # [C]
  podIP: 10.244.0.8                             # [C]
  qosClass: BestEffort                          # [C]
  startTime: "2026-11-28T16:56:18Z"             # [C]
```

Summary: I wrote 5 values (label `app`, container name, image, env name, env value). The rest of the YAML, including all of `status`, came from the cluster.