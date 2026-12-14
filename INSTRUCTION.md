# Deploy and test the ToDo application on Kubernetes

Run these commands in PowerShell from the repository root. Enable Kubernetes in Docker Desktop and use the `docker-desktop` context.

The Pod manifests use the prebuilt image `dmytrotverdun/todoapp:3.0.0` from the previous assignment. It listens on port `8000` and serves `/api/liveness/` and `/api/readiness/`. Rebuilding this repository's `src/` as-is produces an image that listens on port `8080` and serves `/api/health` and `/api/ready` (both without trailing slashes). That build is incompatible with the port and probe paths in the Task 4 manifests.

## Deploy the manifests

```powershell
kubectl config current-context
kubectl --context docker-desktop get namespace todoapp
kubectl --context docker-desktop get services -A -o 'custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,NODEPORT:.spec.ports[*].nodePort'
```

Confirm that the current context is `docker-desktop` and that NodePort `30080` is available or already assigned to `todoapp/todoapp-nodeport`.

If the `todoapp` namespace is missing, apply its manifest first. Then apply the BusyBox manifest if the `busybox` Pod is missing. Both resources already existed in the validation cluster, so the two manifests were checked with `--dry-run=client`.

```powershell
kubectl --context docker-desktop apply -f .infrastructure/namespace.yml
kubectl --context docker-desktop apply -f .infrastructure/busybox.yml
```

Wait for BusyBox to become ready, then validate the application and Service manifests against the Kubernetes API.

```powershell
kubectl --context docker-desktop -n todoapp wait --for=condition=Ready pod/busybox --timeout=60s
kubectl --context docker-desktop apply --dry-run=server -f .infrastructure/todoapp-pod.yml -f .infrastructure/todoapp-clusterip.yml -f .infrastructure/todoapp-nodeport.yml
```

After validation succeeds, apply the application Pod manifest, then the two Service manifests. Wait for both application Pods to become ready.

```powershell
kubectl --context docker-desktop apply -f .infrastructure/todoapp-pod.yml
kubectl --context docker-desktop apply -f .infrastructure/todoapp-clusterip.yml
kubectl --context docker-desktop apply -f .infrastructure/todoapp-nodeport.yml
kubectl --context docker-desktop -n todoapp wait --for=condition=Ready pod/todoapp-1 pod/todoapp-2 --timeout=90s
kubectl --context docker-desktop -n todoapp get pods -l app=todolist -o wide
kubectl --context docker-desktop -n todoapp get svc todoapp-clusterip todoapp-nodeport -o wide
```

Expect two `Running` Pods with `READY` showing `1/1`. Both run `dmytrotverdun/todoapp:3.0.0` and set `DJANGO_SETTINGS_MODULE=todolist.settings`, `PYTHONUNBUFFERED=1`, and `PYTHONDONTWRITEBYTECODE=1` in the Pod manifest.

Both Services select `app=todolist` and route port `80` to target port `8000`. Check that each Service's EndpointSlices list exactly `todoapp-1` and `todoapp-2`, with `conditions.ready: true` for both and endpoint port `8000`.

```powershell
foreach ($service in 'todoapp-clusterip', 'todoapp-nodeport') {
    kubectl --context docker-desktop -n todoapp get endpointslices -l "kubernetes.io/service-name=$service" -o yaml
}
```

## Test ClusterIP from BusyBox

The `busybox` Pod in `.infrastructure/busybox.yml` uses `ikulyk404/busyboxplus:curl`, a BusyBox variant that includes `curl`. Verify that `curl` is available in the running Pod.

```powershell
kubectl --context docker-desktop -n todoapp exec busybox -- curl --version
```

From BusyBox, send HTTP requests to the Service's Kubernetes DNS name. The home page, liveness endpoint, and readiness endpoint should each return HTTP `200`.

```powershell
$clusterUrl = 'http://todoapp-clusterip.todoapp.svc.cluster.local'
foreach ($path in '/', '/api/liveness/', '/api/readiness/') {
    kubectl --context docker-desktop -n todoapp exec busybox -- curl -fsS --max-time 5 -o /dev/null -w '%{http_code}\n' "$clusterUrl$path"
}
```

To see which Pods handled the requests, add a unique query parameter and look for it in both Pod logs. Run this in the same PowerShell session so that `$clusterUrl` is available.

```powershell
$run = 'svc-check-' + [guid]::NewGuid().ToString('N')
1..30 | ForEach-Object {
    kubectl --context docker-desktop -n todoapp exec busybox -- curl -fsS --max-time 5 -o /dev/null "$clusterUrl/?validation=$run-$_"
}
foreach ($pod in 'todoapp-1', 'todoapp-2') {
    Write-Output $pod
    kubectl --context docker-desktop -n todoapp logs $pod --since=5m | Select-String -SimpleMatch "$run-"
}
```

Matching entries in both logs confirm that requests reached both Pods. The number of requests each Pod receives can vary. Each Pod has its own SQLite database, so use the home page and probe URLs for these checks.

## Test port forwarding through the Service

Run this command in the first PowerShell window and leave it running.

```powershell
kubectl --context docker-desktop -n todoapp port-forward svc/todoapp-clusterip 18080:80
```

In a second PowerShell window, send requests through local port `18080`. Each path should return HTTP `200`. Press Ctrl+C in the first window when you finish testing.

```powershell
foreach ($path in '/', '/api/liveness/', '/api/readiness/') {
    curl.exe --noproxy '*' -fsS --max-time 5 -o NUL -w '%{http_code}\n' "http://127.0.0.1:18080$path"
}
```

## Access NodePort from Windows

Open `http://127.0.0.1:30080/` in a browser or run the HTTP checks below in PowerShell. The home page and both probe endpoints should return HTTP `200`.

```powershell
foreach ($path in '/', '/api/liveness/', '/api/readiness/') {
    curl.exe --noproxy '*' -fsS --max-time 5 -o NUL -w '%{http_code}\n' "http://127.0.0.1:30080$path"
}
```

## Troubleshoot connectivity and readiness

If the Service has no ready endpoints, check Pod status, container logs, and probe events. If ClusterIP works and NodePort is unreachable from Windows, check the assigned NodePort, endpoint readiness, and whether Windows has a listener on the local port.

```powershell
kubectl --context docker-desktop -n todoapp get pods -l app=todolist -o wide
kubectl --context docker-desktop -n todoapp logs todoapp-1 --tail=30
kubectl --context docker-desktop -n todoapp get events --field-selector involvedObject.name=todoapp-1
kubectl --context docker-desktop -n todoapp get svc todoapp-nodeport -o wide
Get-NetTCPConnection -LocalPort 30080 -State Listen -ErrorAction SilentlyContinue
```

These troubleshooting steps were checked on Docker Desktop. If a container has restarted, add `--previous` to the `kubectl logs` command to read the previous container's logs. On the older `todoapp` Pod, those logs showed HTTP `404` for `/api/health/` and `/api/ready/`. The deployed image serves `/api/liveness/` and `/api/readiness/` on port `8000`.
