# Проверка Kubernetes Services

Команды выполняются в PowerShell из корня репозитория. Используется Kubernetes в Docker Desktop и контекст `docker-desktop`.

## Развёртывание

```powershell
kubectl config current-context
kubectl --context docker-desktop get namespace todoapp
kubectl --context docker-desktop get services -A -o 'custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,NODEPORT:.spec.ports[*].nodePort'
```

Проверьте, что контекст — `docker-desktop`, а порт `30080` свободен или уже выделен Service `todoapp/todoapp-nodeport`.

Если namespace `todoapp` или Pod `busybox` отсутствует, примените соответствующий манифест. При проверке задания оба ресурса уже существовали. Манифесты для их создания проверены в режиме `--dry-run=client`.

```powershell
kubectl --context docker-desktop apply -f .infrastructure/namespace.yml
kubectl --context docker-desktop apply -f .infrastructure/busybox.yml
```

Проверьте готовность BusyBox и выполните серверную валидацию новых ресурсов.

```powershell
kubectl --context docker-desktop -n todoapp wait --for=condition=Ready pod/busybox --timeout=60s
kubectl --context docker-desktop apply --dry-run=server -f .infrastructure/todoapp-pod.yml -f .infrastructure/todoapp-clusterip.yml -f .infrastructure/todoapp-nodeport.yml
```

После успешной валидации примените манифесты и дождитесь готовности обоих Pod.

```powershell
kubectl --context docker-desktop apply -f .infrastructure/todoapp-pod.yml
kubectl --context docker-desktop apply -f .infrastructure/todoapp-clusterip.yml
kubectl --context docker-desktop apply -f .infrastructure/todoapp-nodeport.yml
kubectl --context docker-desktop -n todoapp wait --for=condition=Ready pod/todoapp-1 pod/todoapp-2 --timeout=90s
kubectl --context docker-desktop -n todoapp get pods -l app=todolist -o wide
kubectl --context docker-desktop -n todoapp get svc todoapp-clusterip todoapp-nodeport -o wide
```

Ожидаются два Pod со статусом `Running` и готовностью `1/1`. У обоих Service селектор `app=todolist`, входной порт `80` и целевой порт `8000`. Проверьте, что в EndpointSlice каждого Service указаны `todoapp-1` и `todoapp-2` с `conditions.ready: true` и портом `8000`.

```powershell
foreach ($service in 'todoapp-clusterip', 'todoapp-nodeport') {
    kubectl --context docker-desktop -n todoapp get endpointslices -l "kubernetes.io/service-name=$service" -o yaml
}
```

## ClusterIP из BusyBox

Выполните HTTP-запросы по DNS-имени Service. Все три запроса должны вернуть `200`.

```powershell
$clusterUrl = 'http://todoapp-clusterip.todoapp.svc.cluster.local'
foreach ($path in '/', '/api/liveness/', '/api/readiness/') {
    kubectl --context docker-desktop -n todoapp exec busybox -- curl -fsS --max-time 5 -o /dev/null -w '%{http_code}\n' "$clusterUrl$path"
}
```

Чтобы увидеть, какие Pod обработали запросы, пометьте их уникальным параметром и найдите эту метку в логах обоих Pod.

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

Записи в обоих логах подтверждают, что Service направляет запросы к обоим Pod. Доля запросов к каждому Pod может различаться. У каждого Pod своя SQLite, поэтому для этой проверки используйте главную страницу и пробы.

## Port-forward к Service

Оставьте команду запущенной в первом окне PowerShell.

```powershell
kubectl --context docker-desktop -n todoapp port-forward svc/todoapp-clusterip 18080:80
```

Во втором окне откройте приложение через локальный порт. Каждый путь должен вернуть `200`. После проверки остановите port-forward сочетанием Ctrl+C.

```powershell
foreach ($path in '/', '/api/liveness/', '/api/readiness/') {
    curl.exe --noproxy '*' -fsS --max-time 5 -o NUL -w '%{http_code}\n' "http://127.0.0.1:18080$path"
}
```

## NodePort из Windows

Откройте `http://127.0.0.1:30080/` в браузере или выполните команды ниже в PowerShell. Главная страница и обе пробы должны вернуть `200`.

```powershell
foreach ($path in '/', '/api/liveness/', '/api/readiness/') {
    curl.exe --noproxy '*' -fsS --max-time 5 -o NUL -w '%{http_code}\n' "http://127.0.0.1:30080$path"
}
```

## Диагностика

При отсутствии готовых endpoint проверьте статус обоих Pod, логи и события проб. Если ClusterIP отвечает, а NodePort недоступен из Windows, проверьте выделенный порт, готовность endpoint и подключение к локальному порту.

```powershell
kubectl --context docker-desktop -n todoapp get pods -l app=todolist -o wide
kubectl --context docker-desktop -n todoapp logs todoapp-1 --tail=30
kubectl --context docker-desktop -n todoapp get events --field-selector involvedObject.name=todoapp-1
kubectl --context docker-desktop -n todoapp get svc todoapp-nodeport -o wide
Get-NetTCPConnection -LocalPort 30080 -State Listen -ErrorAction SilentlyContinue
```

Команды для диагностики проверены на Docker Desktop. Если Pod перезапускался, `kubectl logs todoapp-1 --previous` показывает предыдущий контейнер. Этот способ диагностики проверен на старом Pod `todoapp`: его пробы запрашивали `/api/health/` и `/api/ready/` и получали `404`. У образа `dmytrotverdun/todoapp:3.0.0` рабочие пути — `/api/liveness/` и `/api/readiness/`, порт приложения — `8000`.
