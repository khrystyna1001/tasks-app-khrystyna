# Kubernetes: broken Service selector, then fix

## Part 1: break the selector, then fix it

### Steps

1. Changed `kubernetes/tasks-api-service.yaml` so `spec.selector` is `app: tasks-api-wrong`. No Pod has that label.
2. Ran `kubectl apply -f tasks-api-service.yaml`. Output: `service/tasks-api-service configured`.
3. Checked the endpoints: `kubectl get endpoints tasks-api-service` showed `ENDPOINTS <none>`.
4. Ran the port-forward in the foreground with an 8-second limit:

   ```
   kubectl port-forward service/tasks-api-service 5050:5050
   ```

   It printed:

   ```
   error: timed out waiting for the condition
   ```

   It exited with code 1 and never opened a local port. The Service had no Pod to forward to.

   (A first attempt, run in the background with its output redirected to a file, produced no output at all. It was not useful, so I reran it in the foreground.)

5. Restored the selector to `app: tasks-api` and applied it again.
6. Checked again: the endpoints are `10.244.0.7:5000,10.244.0.8:5000`. The port-forward printed `Forwarding from 127.0.0.1:5050 -> 5000`, and `curl http://127.0.0.1:5050/` returned HTTP 404. The 404 comes from the app's root path, so the connection works.

### What this shows

A Service finds Pods only through its selector. When the selector matches no Pod, the Service has no endpoints. A port-forward to that Service has nothing to connect to and times out.

## Part 2: what the Deployment created that I did not write

I wrote the Deployment manifest. Everything below was created by the Deployment controller or the cluster. I confirmed each one with `kubectl get` and `ownerReferences`, not from memory.

| Object | Created by | Label that ties it | How it is tied |
|---|---|---|---|
| ReplicaSet `tasks-api-7d947c9f44` (current, 2 replicas) | Deployment `tasks-api` | `app=tasks-api`, `pod-template-hash=7d947c9f44` | `ownerReferences` points to Deployment `tasks-api` (controller=true). The Deployment's selector `app=tasks-api` matches it. |
| ReplicaSet `tasks-api-6f4d847f96` (old, 0 replicas) | Deployment `tasks-api` | `app=tasks-api`, `pod-template-hash=6f4d847f96` | Same owner reference. It was created by the bad-image-tag task and kept as revision history. |
| Pod `tasks-api-7d947c9f44-mvbcd` | ReplicaSet `tasks-api-7d947c9f44` | `app=tasks-api`, `pod-template-hash=7d947c9f44` | `ownerReferences` points to ReplicaSet `tasks-api-7d947c9f44` (controller=true). |
| Pod `tasks-api-7d947c9f44-pxfs6` | ReplicaSet `tasks-api-7d947c9f44` | `app=tasks-api`, `pod-template-hash=7d947c9f44` | Same as above. |
| Projected volume `kube-api-access-*` in each Pod (service account token, `ca.crt`, namespace) | The cluster, through the `default` ServiceAccount admission | None | It is a volume in each Pod's spec, mounted at `/var/run/secrets/kubernetes.io/serviceaccount`. It is not tied by a label. |

### Which label ties what

- `app=tasks-api` links the Deployment's selector to its ReplicaSets and Pods. The Service selector also uses this label, which is why changing the Service selector broke the link to the Pods.
- `pod-template-hash` links each ReplicaSet to its own Pods. Each template change makes a new hash and a new ReplicaSet.
- `ownerReferences` is the real parent link: Deployment → ReplicaSet → Pod. Labels select objects, but owner references decide which controller manages them.

### Summary

- Objects the Deployment created: 2 ReplicaSets and 2 Pods.
- Additional object added by the cluster: the service account token volume in each Pod (not a separate object).
- The Deployment does not create a Service. The Service is a separate object I wrote, and it selects Pods by label.
