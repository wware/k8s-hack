# Track A, Steps 3–6: Run Log and Results

These are the hands-on exercises from the README's Track A, run on 2026-12-18 against the
local k3d cluster described in [RUNNING_LOCALLY_K3D.md](RUNNING_LOCALLY_K3D.md). The starting
point was a fresh deployment from that guide: 1 Postgres pod, 2 API replicas, `test-api.sh`
passing.

All commands use the alias:

```bash
alias k='kubectl --context k3d-k8s-hack'
```

## Summary

| Step | Exercise | Result |
|------|----------|--------|
| 3 | Self-healing | ✅ Deleted API pod replaced in under 1 s, Ready in ~9 s. **0 of 150** in-cluster requests failed during the deletion |
| 4 | Scaling | ✅ 2 → 5 replicas, all Ready in ~8 s. 100 requests spread over all 5 pods (11–28 each) |
| 5 | Configuration | ⚠️ Works as described, but has a catch: changing `POSTGRES_DB` crash-looped the new pods, because Postgres doesn't create new databases on its own. The rolling update kept the old pods serving, so there was no outage |
| 6 | Persistent storage | ✅ Postgres pod recreated with the same name and the same PersistentVolume, and the data survived. The API had ~10 s of failed requests and then recovered **without restarting** |

Two findings beyond the README's descriptions:
1. **ConfigMap changes don't reach running pods** that consume them as environment variables,
   and a bad config value is caught by the rolling update rather than causing an outage
   (Step 5).
2. **The liveness probe checks the database**, so a Postgres outage longer than ~30 s would
   restart every API pod at the same moment (Step 6). Here the outage was short enough that
   no restarts happened.

---

## Step 3: Self-healing

**README claim:** Delete an API pod and Kubernetes recreates it, because the Deployment
declares 2 replicas.

### 3a. Replacement timing

```bash
k delete pod <toy-api-pod> --wait=false
k get pods -l app=toy-api
k wait --for=condition=ready pod -l app=toy-api --timeout=90s
```

| Time | Event |
|------|-------|
| 12:48:23.3 | `delete pod toy-api-…-p9k64` issued |
| 12:48:23 (0 s) | Replacement `toy-api-…-g6ljp` already listed as `ContainerCreating` while the old pod was still `Terminating` |
| 12:48:32.3 | Replacement Ready (~9 s total) |

The ReplicaSet event log shows the mechanism directly:
`SuccessfulCreate  replicaset/toy-api-5fd8ff4d68  Created pod: toy-api-5fd8ff4d68-g6ljp`.
The ReplicaSet controller saw 1 pod where it wanted 2 and created another. That's the
reconciliation loop in action: it compares desired state with actual state and acts on the
difference.

### 3b. Was there any downtime?

`kubectl port-forward svc/toy-api` connects to **one pod**, not to the Service's load
balancing, so it can't answer this. Instead I ran a curl loop from a pod **inside** the
cluster, hitting the Service's DNS name every 0.1 s, and deleted an API pod partway
through:

```bash
k run probe --image=curlimages/curl --restart=Never --command -- sh -c \
  'for i in $(seq 1 150); do curl -s -o /dev/null -m 2 -w "%{http_code}\n" \
     http://toy-api:8000/api/v1/healthz; sleep 0.1; done'
k delete pod <toy-api-pod> --wait=false
k logs probe | sort | uniq -c
```

**Result: `150 × 200`, no failed requests.** When a pod starts terminating, Kubernetes removes
it from the Service's endpoints, so traffic goes to the surviving replica while the
replacement starts. That's why the Deployment runs 2 replicas: with only 1, the same delete
*would* cause an outage of roughly 9 s.

The README's "try also" (deleting the Postgres pod) is covered in Step 6.

---

## Step 4: Scaling

**README claim:** `kubectl scale` adds stateless replicas easily, and they all share the same
database.

```bash
k scale deployment/toy-api --replicas=5
k rollout status deployment/toy-api
```

- 12:49:16 → 12:49:24: all 5 replicas Ready in **~8 s**.
- All 5 pod IPs appeared as ready endpoints in the Service's EndpointSlice:

```bash
k get endpointslices -l kubernetes.io/service-name=toy-api \
  -o jsonpath='{range .items[*].endpoints[*]}{.addresses[0]} {.conditions.ready}{"\n"}{end}'
```

### Load-balancing check

The README suggests `kubectl logs -f` on each pod. To get numbers instead, I sent 100
requests from inside the cluster, each tagged with a unique `X-Request-ID`. The app's JSON
logs record that ID along with the pod name, so the per-pod counts can be read straight from
the logs:

```bash
k run lb --image=curlimages/curl --restart=Never --command -- sh -c \
  'for i in $(seq 1 100); do curl -s -o /dev/null -H "X-Request-ID: lbtest-$i" \
     http://toy-api:8000/api/v1/items; done'
for p in $(k get pods -l app=toy-api -o name); do
  echo "$p $(k logs $p | grep '"request completed"' | grep -c lbtest-)"
done
```

| Pod | Requests |
|-----|----------|
| toy-api-…-w4rm4 | 28 |
| toy-api-…-stklc | 24 |
| toy-api-…-pmplq | 20 |
| toy-api-…-g8z27 | 17 |
| toy-api-…-zxn4q | 11 |
| **Total** | **100** |

Every pod served traffic, but the split isn't even. That's expected: kube-proxy picks a
backend **at random for each new connection**, not round-robin, and each `curl` invocation
opens a new connection. Every pod answered `/items` from the same Postgres database.

Afterwards I scaled back to `--replicas=2`, which matches `deployment.yaml`.

---

## Step 5: Configuration management

**README claim:** Edit the ConfigMap's database name, apply it, restart the pods, and they
pick up the new `DATABASE_URL`, with no image rebuild.

How it's wired: `deployment.yaml` reads `POSTGRES_HOST/PORT/DB/USER` from the
`postgres-config` ConfigMap and `POSTGRES_PASSWORD` from `postgres-secret`, then builds
`DATABASE_URL` from them with `$(VAR)` substitution.

To leave the repo file unchanged, I patched the live object instead of editing the YAML.
The effect on the cluster is the same as edit + `kubectl apply`:

```bash
k patch configmap postgres-config --type merge -p '{"data":{"POSTGRES_DB":"toyapi_v2"}}'
```

### 5a. Running pods do not see the change

```bash
k exec deploy/toy-api -- sh -c 'echo $POSTGRES_DB'
# toyapi        <- still the old value
```

Environment variables are set **once, when a container starts**. A ConfigMap change only
reaches env-var consumers after a restart. (ConfigMaps mounted as *volumes* are different:
the files update in place after a delay of up to a minute or so, but the app still has to
re-read them.)

### 5b. Restart, and the new pods crash

```bash
k rollout restart deployment/toy-api
```

After 45 s:

```
toy-api-5fd8ff4d68-w4rm4   1/1   Running            (old)
toy-api-5fd8ff4d68-zxn4q   1/1   Running            (old)
toy-api-7f479f5ccb-l8jcj   0/1   CrashLoopBackOff   3 restarts   (new)
```

The new pod's log: `database_url: postgres:5432/toyapi_v2` → `InvalidCatalogNameError`
(database "toyapi_v2" does not exist) → `Application startup failed`.

**Why:** the Postgres image creates `POSTGRES_DB` only when it **first initializes an empty
data directory**. The volume already holds a database cluster, so changing the ConfigMap (even
though the StatefulSet reads it too) never creates a new database. Following the README
literally, you'll hit this.

### 5c. The rolling update prevented an outage

The Deployment uses the default strategy, `RollingUpdate` with `maxSurge: 25%` and
`maxUnavailable: 25%`. With 2 replicas, `maxUnavailable` rounds **down to 0**. So
Kubernetes:
- added 1 new pod (surge);
- would not remove an old pod until a new one passed its readiness probe;
- since the new pod never became Ready, left **both old pods serving**.

During the crash loop, `GET /items` through the Service still returned `200`. A bad config
rollout stalled instead of taking the app down.

### 5d. Resolving it

```bash
k exec postgres-0 -- psql -U postgres -c 'CREATE DATABASE toyapi_v2;'
k rollout status deployment/toy-api
```

On its next crash-loop retry the new pod connected, and the rollout then completed on its
own. The app's `init_db()` created the `items` table in the new database and inserted its
two seed rows. **No data moved from `toyapi`**: switching the config just points the app at a
different, freshly seeded database. A real database rename or move would need a migration;
config alone doesn't do it.

### 5e. Reverted

```bash
k apply -f postgres-configmap.yaml        # back to POSTGRES_DB=toyapi
k rollout restart deployment/toy-api
k exec postgres-0 -- psql -U postgres -c 'DROP DATABASE toyapi_v2;'
```

**Going deeper (README):** `k exec deploy/toy-api -- env` shows the assembled `DATABASE_URL`,
including the password in plain text. Anyone with `exec` permission on the pod can read
the Secret.

---

## Step 6: Persistent storage

**README claim:** Delete the Postgres pod; the StatefulSet recreates it with the same identity
and storage, and the data survives.

### Procedure

1. Wrote a marker row through the API, so it went through the full app path:
   ```bash
   POST /api/v1/items  {"id":"persist-marker","name":"Survives pod deletion","value":42}
   # -> 200
   ```
2. Recorded the pod and volume identity.
3. Started an in-cluster probe that hits `GET /api/v1/items` every 0.5 s for 60 s.
4. `k delete pod postgres-0`, then waited for Ready.

### Identity: what changed and what stayed

| | Before | After |
|---|---|---|
| Pod name | `postgres-0` | `postgres-0` (same) |
| Pod UID | `97ba7c51-…` | `a780c410-…` (**new pod object**) |
| Pod IP | `10.42.0.12` | `10.42.0.25` (changed) |
| PersistentVolume | `pvc-bd0fbad6-…` | `pvc-bd0fbad6-…` (same) |

Delete → Ready took **~8 s** (12:52:21 → 12:52:29).

It's a brand-new pod that keeps the **same name and the same volume**. The IP changes, which
is why the API connects to the DNS name `postgres` (a headless Service) instead of an IP.
A Deployment would have given the replacement a random name suffix. The stable name is what
makes a StatefulSet useful for databases.

### Data

```
$ k exec postgres-0 -- psql -U postgres -d toyapi -tAc "select id,name,value from items"
item1|First Item|100
item2|Second Item|200
persist-marker|Survives pod deletion|42
```

`GET /api/v1/items/persist-marker` through the API returned the row as well. ✅ The data
lives on the PVC (k3s `local-path` storage class), not in the container.

### What the API experienced during the outage

Probe results (120 requests, in order):

```
  9 × 200
  4 × 000   <- no response within 2 s
  3 × 200
  2 × 000
102 × 200
```

The failures were confined to a **~10 s window**, which matches the Postgres restart. (The
few 200s inside the window probably came from requests that hit while Postgres was still
shutting down gracefully.) Both API pods recovered **with 0 restarts**: asyncpg's pool
discarded the dead connections and opened new ones once Postgres was back. `test-api.sh`
passed afterwards.

### Finding: the liveness probe depends on the database

Events during the outage:

```
Warning  Unhealthy  pod/toy-api-…-4p9zb  Liveness probe failed:  ... context deadline exceeded
Warning  Unhealthy  pod/toy-api-…-g7x9l  Liveness probe failed:  ... context deadline exceeded
Warning  Unhealthy  pod/toy-api-…-g7x9l  Readiness probe failed: ... context deadline exceeded
Warning  Unhealthy  pod/toy-api-…-4p9zb  Readiness probe failed: ... context deadline exceeded
```

Both probes call `/api/v1/healthz`, which runs `SELECT 1` against Postgres (`app.py:248`).
The liveness probe is set to `periodSeconds: 10, failureThreshold: 3`, so a database outage
of **more than ~30 s would cause Kubernetes to kill and restart every API pod at once**. That
wouldn't help, because the API process is fine and only its dependency is down. Restarting
would just add startup churn and crash loops (compare the 5 startup restarts noted in
RUNNING_LOCALLY_K3D.md) on top of the database outage.

The usual pattern:
- **Readiness** checks dependencies ("can I serve traffic right now?"), and a failure only
  takes the pod out of the Service.
- **Liveness** checks only the process itself ("am I hung or deadlocked?"), using a
  separate endpoint that doesn't touch the database.

That's a code change and I haven't made it here. It's a good follow-up exercise.

---

## Cluster state after these exercises

- `toy-api`: 2 replicas, config matches `postgres-configmap.yaml` (`POSTGRES_DB=toyapi`).
- `postgres-0`: running on the original PVC.
- The database still contains the **`persist-marker`** row from Step 6. Delete it with:
  ```bash
  k exec postgres-0 -- psql -U postgres -d toyapi -c "delete from items where id='persist-marker'"
  ```
- Scratch database `toyapi_v2`: dropped.
- No repository files were modified (besides adding this file and RUNNING_LOCALLY_K3D.md).
- Note: the in-cluster probe logs print UTC (17:xx). The host timestamps above are local
  time (12:xx).
