# Produktionsbetrieb

## Release

Ein Release sollte mindestens diese Artefakte versionieren:

- API-Container mit unveränderlichem Tag
- Datenbankmigrationen
- NuGet-Paket `VertexBPMN.Sdk`
- Konfigurations- und Deploymentänderungen
- Release Notes und Rollback-Referenz

Verwende beispielsweise `1.2.3` oder den vollständigen Git-Commit als Image-Tag. `latest` ist für reproduzierbare Deployments ungeeignet.

## Health und Rollout

Verwende getrennte Liveness- und Readiness-Prüfungen. Liveness soll nur erkennen, ob der Prozess feststeckt. Readiness soll zusätzlich prüfen, ob die API ihre erforderlichen Abhängigkeiten erreichen kann.

| Probe | Endpoint |
| --- | --- |
| Liveness | `/api/health/live` |
| Readiness | `/api/ready` |
| Kombinierter Zustand | `/api/health` |

Die kurzen Aspire-Endpunkte `/health` und `/alive` aus `ServiceDefaults` werden absichtlich nur im Development-Environment gemappt. Produktions-Probes müssen die `/api/...`-Endpunkte verwenden.

Vor dem Traffic-Umschalten:

```powershell
kubectl rollout status deployment/vertexbpmn
kubectl get pods -l app=vertexbpmn
```

Bei einem fehlerhaften Release:

```powershell
kubectl rollout undo deployment/vertexbpmn
kubectl rollout status deployment/vertexbpmn
```

Rollback und Migrationen müssen zusammen geplant werden; nicht jede Datenbankmigration ist rückwärtskompatibel.

## Observability

Aktiviere strukturierte Logs und korreliere Requests, Jobs und Prozessinstanzen über Trace- und Correlation-IDs. `VertexBPMN.ServiceDefaults` instrumentiert ASP.NET Core, ausgehende HTTP-Aufrufe und .NET-Runtime-Metriken. Setze `OTEL_EXPORTER_OTLP_ENDPOINT`, um Logs, Traces und Metriken an einen OTLP Collector zu senden. Prometheus-kompatible Metriken sollten mindestens Fehler, Latenz, aktive Prozessinstanzen, Queue-Zustand und Jobfehler abdecken.

Der Aspire AppHost ist eine Entwicklungs- und Orchestrierungsoberfläche, aber kein Ersatz für produktive Deployment-Manifeste, Secret Management, Netzwerkregeln, Hochverfügbarkeit und Backup-Konzepte.

Überwache außerdem:

- HTTP-Fehler und p95/p99-Latenzen
- Datenbankverbindungen und langsame Queries
- Kafka-/RabbitMQ-Lag und Zustellfehler
- SignalR-Verbindungen
- fehlgeschlagene Timer und Background Jobs
- Plugin- und MCP-Aufrufe
- Authentifizierungsfehler und Rate-Limit-Ablehnungen

## Audit und Compliance

Audit-Logs müssen geschützt, zugriffsbeschränkt und mit Aufbewahrungsregeln betrieben werden. Vermeide Secrets und personenbezogene Daten in Logs. Exportiere Auditdaten regelmäßig in einen manipulationsgeschützten Speicher, wenn Compliance dies verlangt.

## Backups

Sichere die produktive Datenbank regelmäßig und teste Wiederherstellungen. Ein Backup gilt erst dann als belastbar, wenn ein Restore-Test mit dokumentierter Wiederanlaufzeit erfolgreich war. Definiere RPO und RTO je Umgebung.

## Secrets

Secrets gehören in Kubernetes Secrets, einen Cloud-Secret-Manager oder einen vergleichbaren Vault. Rotieren:

- JWT-Signaturschlüssel
- API-Keys
- Datenbankpasswörter
- Broker-Zugangsdaten
- AI-Provider-Schlüssel

Das aktuelle `k8s-deployment.yaml` enthält ein PostgreSQL-Passwort im Klartext und darf deshalb nicht unverändert in Produktion eingesetzt werden.

## Incident-Checkliste

1. Deployment- und Pod-Status prüfen.
2. API-Logs und Metriken nach Correlation-ID untersuchen.
3. Datenbank- und Broker-Erreichbarkeit prüfen.
4. Letzten erfolgreichen Image-Tag feststellen.
5. Bei Bedarf Rollback ausführen.
6. Nach der Stabilisierung Prozessinstanzen, Jobs und Auditdaten auf Konsistenz prüfen.

## Azure-Betrieb (optionales Profil)

Das Hauptrepository enthält Bicep-Vorlagen unter `infra/` für Container Apps, ACR, PostgreSQL, Service Bus, Key Vault, Storage, Identitäten/Netzwerk und Observability. Das GitHub-Actions-Workflow-Gerüst `.github/workflows/azure-release.yml` verwendet OIDC und unveränderliche Commit-SHA-Image-Tags; es ist manuell auszulösen und ersetzt keine konfigurierte Azure-Umgebung.

Vor einer Produktionsfreigabe sind die konkreten Environment-/OIDC-/RBAC-Werte, Secret-Referenzen, Datenbankmigration, private Erreichbarkeit und Rollback-Prozedur umgebungsspezifisch zu prüfen. Der Workflow enthält noch keinen ausgeführten VNet-Readiness-/Studio-/Service-Bus-Smoke-Nachweis. Die notwendigen Schritte sind im Hauptrepository in `docs/runbooks/azure-release.md`, `docs/runbooks/azure-config-matrix.md` und `docs/runbooks/production-deployment.md` dokumentiert.

**Aktueller Betriebsstatus:** Die frühere Azure-Stage-Umgebung wurde gelöscht. Es gibt derzeit kein laufendes VertexBPMN-Hosting in Azure; daher sind Live-Readiness, OIDC-Release, Rollback, Wiederherstellung sowie Service-Bus-Ende-zu-Ende-Verhalten nicht aktuell abgenommen. Azure-Code und Bicep-Vorlagen belegen Implementierung, nicht den erfolgreichen Betrieb. Lokale und selbst gehostete Profile bleiben unabhängig davon verfügbar.
