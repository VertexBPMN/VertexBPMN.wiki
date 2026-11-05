# Low-Code-Anwendungsplattform

VertexBPMN 1.2.0 erweitert das Low-Code Studio um eine revisions- und releasegebundene Anwendungsplattform.

## Enthalten

- App- und Endpoint-Designer im Studio
- Datenquellen, Connectoren und typisiertes Feldmapping
- unveränderliche Formular- und Anwendungsrevisionen
- durable Release-Aktivierung, Rollback und Recovery
- Portal-BFF mit serverseitiger Tenant-/Identitätsableitung
- persönliche Aufgaben-Inbox mit Claim/Complete
- PWA-Shell und Offline-Completion-Replay mit sichtbaren Konflikten
- `.http`-Anfragen für die neuen API- und Portal-Endpunkte

## Verbindliche Grenzen

Release- und Tenant-Bindungen werden serverseitig aus dem aktiven Release aufgelöst. Browser-Clients liefern keine Tenant-, Assignee- oder Revisionsauswahl. Offline-Daten enthalten keine Tokens oder gecachten Fachantworten; nur explizite Completion-Entwürfe werden namespaced lokal gehalten.

## Nachweise

- [Low-Code-Verträge](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/reference/low-code-application-contracts.md)
- [Gesamtabnahme LC12](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/reviews/2026-11-01_LowCode_Gesamtabnahme_LC12.md)
- [HTTP-Testkatalog](https://github.com/VertexBPMN/VertexBPMN/tree/master/src/VertexBPMN.Api/Http)

Die vollständige Abnahme unterscheidet automatisierte Verträge von externen Browser-, Node-RED- und PostgreSQL-Nachweisen. Eine grüne lokale Build-/Testausführung ersetzt diese externen Prüfungen nicht.
