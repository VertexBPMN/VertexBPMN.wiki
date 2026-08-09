# Docker und Kubernetes

## Wichtiger Versionshinweis

Das Repository verwendet aktuell `.NET 10`. Das vorhandene Root-Dockerfile referenziert noch `.NET 9` und alte Projektpfade. Prüfe oder aktualisiere das Dockerfile vor einem produktiven Build; diese Anleitung behauptet nicht, dass der aktuelle Stand unverändert buildbar ist.

## Lokaler Build

```powershell
docker build -f Dockerfile -t vertexbpmn:local .
docker run --rm -p 8080:80 `
  -e ASPNETCORE_ENVIRONMENT=Development `
  vertexbpmn:local
```

Prüfe danach `http://localhost:8080/api/Health` und `/swagger`. Wenn der Container wegen der alten Projektpfade fehlschlägt, aktualisiere `COPY`, `restore` und `publish` auf `src/VertexBPMN.Api/VertexBPMN.Api.csproj` und die passende .NET-10-Runtime.

## Konfiguration im Container

```powershell
docker run --rm -p 8080:80 `
  -e ConnectionStrings__BpmnDbContext="Data Source=/data/bpmn.db" `
  -e OperationalMode=Production `
  -e Jwt__Authority="https://identity.example.com" `
  -e Jwt__Audience="vertexbpmn-api" `
  vertexbpmn:local
```

Secrets nicht in Images oder Dockerfiles einbauen. Verwende Docker Secrets, Kubernetes Secrets oder einen externen Secret Store.

## Kubernetes

Das Repository enthält `k8s-deployment.yaml` als Ausgangspunkt:

```powershell
kubectl apply -f k8s-deployment.yaml
kubectl rollout status deployment/vertexbpmn
kubectl get service vertexbpmn
```

Für Produktion sind mindestens erforderlich:

- unveränderliches Image-Tag statt `latest`
- `Secret` statt Klartextpasswort in `ConnectionStrings__ProcessMiningEvents`
- Readiness- und Liveness-Probe auf dem Health-Endpunkt
- Ressourcenlimits und Requests
- TLS/Ingress
- persistenter Speicher für Datenbanken außerhalb des API-Pods

Ein API-Pod sollte nicht gleichzeitig die produktive PostgreSQL-Datenbank hosten.
