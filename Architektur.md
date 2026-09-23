# Architektur

## Schichten

VertexBPMN ist als ASP.NET-Core-Anwendung mit getrennten Verantwortlichkeiten organisiert:

- API: REST-Controller, gRPC, SignalR und MCP
- Core: Prozessausführung, BPMN-/CMMN-/DMN-Modelle und Domänenlogik
- Persistence: EF-Core-Kontexte, Migrationen und Datenbankprovider
- SDK: typisierter .NET-Client für die API
- Integrationen: Kafka, RabbitMQ, OpenTelemetry, Plugins und externe Provider
- UI: Studio- und Browseroberflächen für Modellierung und Monitoring
- AppHost: lokale Aspire-Orchestrierung von API, Studio, PostgreSQL und RabbitMQ
- ServiceDefaults: gemeinsame Health-, OpenTelemetry-, Service-Discovery- und HTTP-Resilience-Konfiguration

Die API sollte fachliche Abläufe an Services delegieren. Datenbankzugriffe gehören in die Persistence-Schicht und nicht in Controller.

## Laufzeitfluss

```text
Client
  -> API / Authentifizierung
  -> Prozess- oder Entscheidungsservice
  -> Core Engine
  -> Persistence / Messaging / externe Integration
```

Im Aspire-Projektprofil injiziert der AppHost Datenbank- und Brokerreferenzen in die API und wartet auf deren Verfügbarkeit. Das Studio erhält die API-Adresse als Resource-Referenz und startet erst nach erfolgreicher API-Readiness. Das Containerprofil ersetzt nur die API-Ressource durch das aus dem Root-Dockerfile gebaute Image und verwendet persistente SQLite-Volumes.

`VertexBPMN.ServiceDefaults` wird von API und Studio verwendet. Dadurch sind Instrumentierung, Service Discovery, Standardresilienz für ausgehende HTTP-Aufrufe und Entwicklungs-Health-Endpunkte konsistent konfiguriert.

## Datenhaltung

SQLite eignet sich für lokale Entwicklung und kleine Einzelinstanzen. PostgreSQL oder SQL Server sind für hochverfügbare Deployments vorzuziehen. Die Datenbank muss unabhängig vom kurzlebigen API-Container betrieben und gesichert werden.

Migrationen sind Teil des Releases. Führe sie kontrolliert aus und prüfe vorab die Auswirkungen auf bestehende Prozessinstanzen.

## Azure- und Self-Hosting-Profile

Azure ist ein optionales Betriebsprofil; es ersetzt die lokalen und selbst gehosteten Varianten nicht. Die Bicep-Vorlagen unter `infra/` beschreiben Azure Container Apps, Container Registry, PostgreSQL, Azure Service Bus, Key Vault, Storage, Netzwerk/Identitäten und Observability. Die Ressourcen werden nicht automatisch beim lokalen Start angelegt.

Die Runtime-Outbox bleibt die dauerhafte Zustellgrenze: `PersistentMessageDispatcher` schreibt zuerst in die Datenbank, danach liefert `IRuntimeOutboxTransport` an RabbitMQ, Kafka oder Azure Service Bus aus. Die Inbox verarbeitet mindestens-einmal zugestellte Nachrichten idempotent. Azure Service Bus ist für Runtime-Outbox/Inbox vorgesehen; `VertexBPMN.AgentWorker` und Remote-Service-Tasks bleiben HTTP-basiert.

Für replizierte Azure-Instanzen stehen PostgreSQL-Provider für Dependency Registry und OIDC-Sitzungen bereit. ASP.NET Data Protection kann einen Key Ring in Azure Blob Storage mit einem Azure Key Vault-Schlüssel absichern; Secret-Referenzen können aus Key Vault aufgelöst werden. Lokal bleiben SQLite, PostgreSQL, RabbitMQ sowie Aspire mit Docker/Podman oder WSLC nutzbar.

Der Azure-Infrastrukturcode ist keine Aussage über ein aktives Hosting: Die bisherige Stage-Umgebung ist gelöscht. Ein realer Azure-Release-, Wiederherstellungs- und Service-Bus-Abnahmelauf steht damit noch aus.

## Skalierung

Mehrere API-Instanzen benötigen:

- gemeinsame Datenbank
- gemeinsame oder brokerbasierte Messaging-Infrastruktur
- konsistente Konfiguration und Secrets
- Sticky Sessions oder Backplane-Strategie für SignalR
- idempotente Jobs und externe Aufrufe

Background Jobs und Prozessinstanzen dürfen bei einem Replica-Wechsel nicht doppelt ausgeführt werden.

## Vertrauensgrenzen

Authentifizierung, Autorisierung und Rate Limiting liegen an der API-Grenze. Plugins, MCP, Message Broker und Datenbanken sind eigene Vertrauensbereiche und sollten über TLS, Netzwerkrichtlinien und minimale Berechtigungen abgesichert werden.
