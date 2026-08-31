# Aspire AppHost

Der `VertexBPMN.AppHost` orchestriert API, Studio und die lokalen Infrastrukturabhängigkeiten. Er startet Ressourcen in der richtigen Reihenfolge, wartet auf Readiness und bündelt Logs, Traces und Metriken im Aspire Dashboard.

Für reine Terminal-Steuerung, einzelne Validierungs-/Deployment-Befehle und den direkten Start von API und Studio steht alternativ die [VertexBPMN CLI](CLI) bereit. Der AppHost ergänzt diesen Workflow um PostgreSQL, RabbitMQ, Ressourcereferenzen und das Aspire Dashboard.

## Voraussetzungen

- .NET SDK 10
- eine von .NET Aspire erreichbare Container-Runtime für PostgreSQL und RabbitMQ
- geklontes VertexBPMN-Repository

## Projektprofil

Das Standardprofil startet API und Studio als .NET-Projekte. PostgreSQL und RabbitMQ werden von Aspire provisioniert; Verbindungsdaten und Zugangsdaten werden als Referenzen injiziert.

```powershell
dotnet run --project src/VertexBPMN.AppHost --no-launch-profile -e DOTNET_ENVIRONMENT=Development
```

| Ressource | Zweck |
| --- | --- |
| `postgres` | PostgreSQL mit getrennten Datenbanken für BPMN, Tenants, Simulation, Process Mining und DMN |
| `messaging` | RabbitMQ mit Management Plugin und persistentem Datenvolume |
| `api` | VertexBPMN API auf `http://localhost:51870` |
| `studio` | VertexBPMN Studio auf `http://localhost:5263` |

Die API wartet auf PostgreSQL und RabbitMQ. Das Studio wartet auf die API. Datenbankmigrationen und die RabbitMQ-Outbox sind im lokalen Profil aktiviert.

## Containerprofil

Das Containerprofil baut die API aus dem Dockerfile im Repository und speichert die lokalen SQLite-Datenbanken im persistenten Volume `vertexbpmn-state`. Das Studio läuft weiterhin als .NET-Projekt.

```powershell
dotnet run --project src/VertexBPMN.AppHost --no-launch-profile -e DOTNET_ENVIRONMENT=Containers
```

Das Profil setzt `VertexBPMN:ApiHostingMode=Container` über die Environment-Konfiguration des AppHost. Der veröffentlichte API-Port bleibt `51870`, der interne Container-Port ist `8080`.

## Health Checks

Aspire verwendet folgende Readiness-Prüfungen:

| Ressource | Endpoint | Bedeutung |
| --- | --- | --- |
| API | `/api/ready` | API und erforderliche Abhängigkeiten sind betriebsbereit |
| Studio | `/health` | Studio ist betriebsbereit; nur im Development-Environment verfügbar |

Zusätzlich stellt `ServiceDefaults` im Development-Environment bereit:

- `/health` für alle registrierten Health Checks
- `/alive` ausschließlich für den mit `live` markierten Self-Check

Die produktiven API-Endpunkte `/api/health`, `/api/health/live` und `/api/ready` bleiben davon unabhängig verfügbar.

## Telemetrie und Resilienz

API und Studio verwenden das gemeinsame Projekt `VertexBPMN.ServiceDefaults`. Es konfiguriert:

- OpenTelemetry für ASP.NET Core, ausgehende HTTP-Aufrufe und Runtime-Metriken
- korrelierte OpenTelemetry-Logs
- Service Discovery
- den Standard-Resilience-Handler für `HttpClient`
- gemeinsame Health- und Liveness-Endpunkte

Für einen externen OTLP Collector wird bevorzugt die Standardvariable gesetzt:

```powershell
$env:OTEL_EXPORTER_OTLP_ENDPOINT = "http://localhost:4317"
```

Aus Kompatibilitätsgründen wird außerdem `Telemetry__Otlp__Endpoint` als gRPC-Endpunkt unterstützt.

## Secrets und persistente Daten

PostgreSQL- und RabbitMQ-Zugangsdaten werden im Projektprofil von Aspire erzeugt und injiziert. Sie gehören nicht in `appsettings.json` oder `aspire.config.json`.

Die Volumes `vertexbpmn-state` sowie die von Aspire angelegten PostgreSQL- und RabbitMQ-Volumes überleben einen normalen Neustart. Beim bewussten Löschen dieser Volumes gehen die lokalen Entwicklungsdaten verloren.

## Validierung der Topologie

Die Architekturtests prüfen beide Hosting-Modi:

```powershell
dotnet test tests/VertexBPMN.Tests/VertexBPMN.Tests.csproj --filter FullyQualifiedName~AppHostTopologyTests
```

Für eine vollständige Validierung sollten zusätzlich der Solution-Build und die gesamte Testsuite ausgeführt werden.
