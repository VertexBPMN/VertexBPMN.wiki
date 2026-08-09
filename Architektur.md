# Architektur

## Schichten

VertexBPMN ist als ASP.NET-Core-Anwendung mit getrennten Verantwortlichkeiten organisiert:

- API: REST-Controller, gRPC, SignalR und MCP
- Core: Prozessausführung, BPMN-/CMMN-/DMN-Modelle und Domänenlogik
- Persistence: EF-Core-Kontexte, Migrationen und Datenbankprovider
- SDK: typisierter .NET-Client für die API
- Integrationen: Kafka, RabbitMQ, OpenTelemetry, Plugins und externe Provider
- UI: Studio- und Browseroberflächen für Modellierung und Monitoring

Die API sollte fachliche Abläufe an Services delegieren. Datenbankzugriffe gehören in die Persistence-Schicht und nicht in Controller.

## Laufzeitfluss

```text
Client
  -> API / Authentifizierung
  -> Prozess- oder Entscheidungsservice
  -> Core Engine
  -> Persistence / Messaging / externe Integration
```

## Datenhaltung

SQLite eignet sich für lokale Entwicklung und kleine Einzelinstanzen. PostgreSQL oder SQL Server sind für hochverfügbare Deployments vorzuziehen. Die Datenbank muss unabhängig vom kurzlebigen API-Container betrieben und gesichert werden.

Migrationen sind Teil des Releases. Führe sie kontrolliert aus und prüfe vorab die Auswirkungen auf bestehende Prozessinstanzen.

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
