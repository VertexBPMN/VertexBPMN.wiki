# Azure-Deployment

Azure ist ein optionales Betriebsprofil für VertexBPMN. Es ergänzt die lokalen und selbst gehosteten Profile, ersetzt sie nicht und wird beim Start der lokalen Anwendung nicht vorausgesetzt.

## Implementierungsumfang

Das Hauptrepository enthält Bicep-Vorlagen (`infra/`) für Azure Container Apps, Azure Container Registry, PostgreSQL, Azure Service Bus, Key Vault, Blob Storage, Netzwerk/Identitäten und Observability. Container-Images für API und AgentWorker sowie ein manuell startbarer GitHub-Actions-Release-Workflow mit OIDC und Commit-SHA-Tags sind ebenfalls vorhanden.

Die Messaging-Grenze bleibt dauerhaft: `PersistentMessageDispatcher` schreibt Nachrichten zunächst in die Datenbank-Outbox; danach veröffentlicht `IRuntimeOutboxTransport` sie an den ausgewählten Broker. Azure Service Bus unterstützt die Runtime-Outbox und -Inbox. Zustellung erfolgt mindestens einmal; Inbox-Verarbeitung muss idempotent sein. Azure Service Bus wird nicht für externe Service Tasks verwendet: `VertexBPMN.AgentWorker` bleibt ein HTTP-Worker.

Für mehrere Azure-Replikate sind PostgreSQL-Provider für Dependency Registry und OIDC-Sitzungen vorgesehen. Der Data-Protection-Keyring kann in Blob Storage liegen und durch Key Vault geschützt werden; Key-Vault-Secret-Referenzen können zur Laufzeit aufgelöst werden.

Lokale und selbst gehostete Profile bleiben erhalten: SQLite, PostgreSQL, RabbitMQ, Aspire sowie Docker/Podman oder WSLC. Azure-Konfiguration ist optional und umgebungsspezifisch.

## Release- und Betriebsgrenzen

Der Workflow `.github/workflows/azure-release.yml` ist manuell auszulösen und OIDC-basiert. Das Runbook beschreibt Setup, Release und Rollback: [Azure Release Runbook](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/runbooks/azure-release.md). Ressourcen werden nicht ohne explizite Konfiguration und Deployment bereitgestellt.

Der Workflow ist noch kein vollständiger Produktionsnachweis: Der VNet-Readiness-/Studio-/Service-Bus-Smoke-Test ist ein dokumentierter, nicht ausführender Platzhalter. Das Azure-Service-Bus-Integrationspaket ist opt-in und benötigt eine isolierte, reale Azure-Umgebung: [Service-Bus-Integrationstests](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/runbooks/azure-service-bus-integration-tests.md). Ein erfolgreicher Release und Rollback müssen dort tatsächlich nachgewiesen werden, bevor die Azure-Bereitstellung als abgenommen gelten kann.

**Aktueller Status:** Die frühere Azure-Stage-Umgebung wurde gelöscht. Derzeit läuft keine VertexBPMN-Azure-Umgebung. Es gibt daher keine aktuelle Live-Abnahme für Azure-Readiness, OIDC-Deployment, Rollback, Wiederherstellung oder Service-Bus-Ende-zu-Ende-Verarbeitung. Vorhandener Code und Bicep-Vorlagen belegen Implementierung, aber keinen laufenden Cloud-Betrieb.

## Weiterführende Quellen

- [Architektur](Architektur)
- [Integrationen und Runtime-Messaging](Integrationen)
- [Produktionsbetrieb](Produktionsbetrieb)
- [Azure-Infrastruktur-README](https://github.com/VertexBPMN/VertexBPMN/blob/master/infra/README.md)
- [Azure-Konfigurationsmatrix](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/runbooks/azure-config-matrix.md)
