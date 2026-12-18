# Running k8s-hack locally with k3d (behind Zscaler)

`start.sh` assumes **minikube** and **unrestricted internet access**. This guide is for
a machine that has neither:

- minikube isn't installed, but **k3d** is. k3d runs k3s inside Docker.
- Outbound HTTPS goes through **Zscaler TLS interception** (a common corporate setup). The
  host trusts the Zscaler root CA (here `/usr/local/share/ca-certificates/zscaler-root.crt`),
  but containers don't, so anything inside a container that makes an HTTPS request fails with
  `x509: certificate signed by unknown authority` / `CERTIFICATE_VERIFY_FAILED`.

The same fix works for any TLS-intercepting proxy: substitute your proxy's root CA wherever
this guide uses the Zscaler certificate. If you only lack minikube, skip the CA parts.

This guide covers the same steps as `start.sh`, adapted to this environment. The repo itself
needs no changes.

---

## What breaks, and why

| Step | Symptom | Cause |
|------|---------|-------|
| `docker build` | `pip install` fails with `SSL: CERTIFICATE_VERIFY_FAILED` | The `python:3.12-slim` build container doesn't trust the Zscaler CA |
| Pods stuck in `ContainerCreating` / `Pending` | `failed to pull image "rancher/mirrored-pause:3.6" ... x509` | The k3d node's containerd doesn't trust the Zscaler CA, so it can't pull even the k3s system images |
| PVC stuck in `Pending` | No events of its own | Knock-on effect: the `local-path-provisioner` pod can't start, for the same reason |

Note that `docker pull` on the host works fine, because the host Docker daemon uses the host's
trust store. Only the build containers and the k3d node containers have the problem.

---

## Step-by-step

All commands run from the `k8s-hack/` directory.

### 1. Create a dedicated k3d cluster that trusts the Zscaler CA

```bash
k3d cluster create k8s-hack \
  --kubeconfig-switch-context=false \
  --wait \
  --volume /usr/local/share/ca-certificates/zscaler-root.crt:/etc/ssl/certs/zscaler-root.crt@all
```

- `--volume ...@all` mounts the CA into every node's `/etc/ssl/certs/`. containerd (Go)
  reads that directory, so image pulls from Docker Hub work.
- `--kubeconfig-switch-context=false` adds the `k3d-k8s-hack` context **without making it
  current**, so any other clusters' contexts stay untouched.
  Every `kubectl` command therefore needs `--context k3d-k8s-hack`. An alias keeps that short:

```bash
alias k='kubectl --context k3d-k8s-hack'
```

> If you already created the cluster without the `--volume` flag, the fix is to recreate it:
> `k3d cluster delete k8s-hack`, then run the command above.

### 2. Build the API image with the CA available to pip

The repo's `Dockerfile` has no way to receive the CA. Rather than editing it, build from a
scratch copy that adds the CA for the `pip install` step only:

```bash
B=$(mktemp -d /tmp/k8s-hack-build.XXXX)
cp requirements.txt app.py "$B"/
cp /usr/local/share/ca-certificates/zscaler-root.crt "$B"/

cat > "$B/Dockerfile" <<'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt zscaler-root.crt ./
RUN PIP_CERT=/app/zscaler-root.crt pip install --no-cache-dir -r requirements.txt \
    && rm zscaler-root.crt
COPY app.py ./
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
EOF

docker build -t k8s-toy-api:local "$B"
```

The final image is the same as the original, except the CA file is deleted after installation.
(It stays in an intermediate layer, which is fine for a local learning image.)

### 3. Load the image into the cluster

This replaces `minikube image load`:

```bash
k3d image import k8s-toy-api:local -c k8s-hack
```

`deployment.yaml` uses `imagePullPolicy: IfNotPresent`, so the cluster uses the imported
image and never tries to pull `k8s-toy-api:local` from a registry.

`postgres:16-alpine` doesn't need importing: once step 1 is done, the cluster can pull it
from Docker Hub itself.

### 4. Apply the manifests (same order as `start.sh`)

```bash
for f in postgres-configmap postgres-secret postgres-pvc postgres-statefulset \
         postgres-service api-key-secret deployment service; do
  k apply -f $f.yaml
done

k wait --for=condition=ready pod -l app=postgres --timeout=180s
k wait --for=condition=ready pod -l app=toy-api  --timeout=120s
k get pods,svc,pvc
```

The PVC binds to k3s's built-in `local-path` storage class; no changes to
`postgres-pvc.yaml` are needed.

**Expect a few restarts on the `toy-api` pods.** On a fresh cluster Postgres takes a minute
or so to pull and start. Until then the API's database connection times out at startup
(`TimeoutError ... Application startup failed`), the container exits, and Kubernetes
restarts it with backoff until Postgres is reachable. That's normal, and a preview of the
self-healing exercise.

### 5. Run the API tests

`test-api.sh` only uses NodePort when minikube is present; otherwise it falls back to
`http://localhost:8000`. So port-forward first:

```bash
k port-forward svc/toy-api 8000:8000 &
PF=$!
sleep 3
./test-api.sh
kill $PF
```

All tests should pass. For interactive use, leave the port-forward running and open
<http://localhost:8000/api/v1/docs>.

> NodePort (as used by `minikube service toy-api --url`) isn't reachable from the host here,
> because k3d doesn't map node ports to the host unless you ask it to at cluster creation
> (`-p "30080:30080@server:0"` plus a fixed `nodePort`). Port-forwarding is simpler.

---

## Running the README exercises

Substitute `k` (the alias above) wherever the README says `kubectl`:

```bash
# Self-healing
k delete pod -l app=toy-api
k get pods -w

# Scaling
k scale deployment/toy-api --replicas=5

# Persistent storage
k delete pod postgres-0      # StatefulSet recreates it; data survives via the PVC
k get pvc

# Inspect config
k exec -it deploy/toy-api -- env | grep DATABASE
```

To rebuild after changing `app.py`: repeat steps 2–3, then
`k rollout restart deployment/toy-api`.

---

## Teardown

```bash
k3d cluster delete k8s-hack
rm -rf /tmp/k8s-hack-build.*
```

This deletes the cluster (including the Postgres volume) and removes its kubeconfig entry.
Other clusters and contexts are untouched.

---

## Quick reference: minikube → k3d

| `start.sh` / README (minikube) | This environment (k3d) |
|---|---|
| `minikube start` | `k3d cluster create k8s-hack --kubeconfig-switch-context=false --volume <zscaler-ca>:/etc/ssl/certs/zscaler-root.crt@all` |
| `docker build -t k8s-toy-api:local .` | Build from a scratch context with `PIP_CERT` (step 2) |
| `minikube image load k8s-toy-api:local` | `k3d image import k8s-toy-api:local -c k8s-hack` |
| `kubectl ...` | `kubectl --context k3d-k8s-hack ...` |
| `minikube service toy-api --url` | `kubectl --context k3d-k8s-hack port-forward svc/toy-api 8000:8000` |
| `minikube delete` | `k3d cluster delete k8s-hack` |
