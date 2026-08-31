# Troubleshooting

## `401 Unauthorized` oder `403 Forbidden`

Prüfe Token, Authorization-Header, erforderliche Rolle und Tenant-ID.

## `404 Not Found` beim Starten

Prüfe den exakten `ProcessDefinitionKey`. Eine Definition muss zuerst erfolgreich über `POST /api/repository` deployed worden sein. Liste sie danach über `GET /api/repository?key=...`.

## `429 Too Many Requests`

Die API verwendet Rate Limiting. Implementiere begrenztes Exponential Backoff für wiederholbare GET-Aufrufe. POST-Aufrufe dürfen nur wiederholt werden, wenn sie idempotent abgesichert sind.

## Deployment akzeptiert das XML nicht

Prüfe Namespace, `process id`, `isExecutable="true"`, Start Event und erreichbare Sequence Flows. Teste das Modell außerdem im bpmn.io Modeler und prüfe die Serverlogs.

## SDK liefert `null`

Der SDK-Client interpretiert `404 Not Found` bei einzelnen Get-Methoden als nicht gefunden und liefert `null`. Andere Fehler lösen `HttpRequestException` aus.

## Falscher Port

Verlasse dich nicht auf den alten Beispielport `5000`. Verwende die URL aus Launch-Profil, CLI-Ausgabe oder Swagger. Der CLI-Workflow verwendet standardmäßig `http://localhost:51870`.

## AppHost startet PostgreSQL oder RabbitMQ nicht

Prüfe, ob eine von .NET Aspire erreichbare Container-Runtime läuft. Im Projektprofil werden PostgreSQL und RabbitMQ als Containerressourcen gestartet. Kontrolliere anschließend im Aspire Dashboard die Ressourcen `postgres` und `messaging`, bevor du API-Fehler untersuchst.

## Studio bleibt im Status `Waiting`

Das Studio wartet absichtlich auf die API. Prüfe zuerst die API-Ressource und `http://localhost:51870/api/ready`. Im Projektprofil wartet die API ihrerseits auf PostgreSQL und RabbitMQ.

## OTLP-Daten werden nicht exportiert

Setze bevorzugt `OTEL_EXPORTER_OTLP_ENDPOINT` auf eine absolute Collector-URL und starte API beziehungsweise AppHost neu. Alternativ wird `Telemetry__Otlp__Endpoint` als gRPC-Endpunkt unterstützt. Ohne einen der beiden Werte bleibt die lokale Instrumentierung aktiv, es wird aber kein externer OTLP Exporter registriert.

## Containerprofil verwendet das Projektprofil

Starte den AppHost mit `DOTNET_ENVIRONMENT=Containers` und `--no-launch-profile`:

```powershell
dotnet run --project src/VertexBPMN.AppHost --no-launch-profile -e DOTNET_ENVIRONMENT=Containers
```

Im Aspire Dashboard muss `api` dann als Dockerfile-Ressource erscheinen. Der veröffentlichte Port bleibt `51870`.
