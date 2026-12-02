# VertexBPMN Wiki

VertexBPMN ist eine .NET-Engine für BPMN 2.0, CMMN 1.1 und DMN 1.4.

## Einstieg

- [Getting Started](Getting-Started) - API lokal starten und ersten Prozess deployen
- [BPMN ausführen](BPMN-ausführen) - Instanzen, Variablen und User-Tasks
- [CMMN Tutorial](CMMN-Tutorial) - Case Management und Case File Items
- [DMN Tutorial](DMN-Tutorial) - Entscheidungstabellen deployen und auswerten
- [REST API](REST-API) - wichtige Endpunkte und curl-Beispiele
- [.NET SDK](SDK-Dotnet) - NuGet-Paket `VertexBPMN.Sdk`
- [CLI](CLI) - Terminal-Control-Plane, lokale Ausführung, Dashboard und Trigger
- [Docker und Kubernetes](Docker-Kubernetes) - Container und Clusterbetrieb
- [Aspire AppHost](Aspire-AppHost) - API, Studio, PostgreSQL und RabbitMQ lokal orchestrieren
- [Konfiguration](Konfiguration) - Module, Datenbanken und Umgebungsvariablen
- [Authentifizierung](Authentifizierung) - JWT, API-Keys und Rollen
- [Passkeys mit Keycloak](Passkeys) - optionale Studio-Anmeldung, Registrierung und Kontoverwaltung
- [Plug-ins](Plug-ins) - Erweiterungskatalog mit Einrichtung und Abnahmestatus
- [Git-Plugin](Git-Plugin) - BPMN-Modelle versionieren, pushen und GitHub-Pull-Requests erstellen
- [KI-Integration](KI-Integration) - AI-Service-Tasks, MCP-Agenten und lokaler Ollama-Worker
- [Architektur](Architektur) - Komponenten und Verantwortlichkeiten
- [Produktionsbetrieb](Produktionsbetrieb) - Datenbanken, Telemetrie und Releases
- [Azure-Deployment](Azure-Deployment) - optionales Azure-Profil, Infrastruktur und Abnahmestatus
- [Tipps und Tricks](Tipps-und-Tricks)
- [Troubleshooting](Troubleshooting)

## Welche Variante passt?

| Ziel | Einstieg |
| --- | --- |
| Engine in einer .NET-Anwendung einbetten | Application-/Engine-Projekte |
| Remote-Engine aus .NET nutzen | `VertexBPMN.Sdk` |
| JavaScript, Python oder Java verwenden | REST/OpenAPI |
| Modelle grafisch bearbeiten | VertexBPMN Studio und bpmn.io |
| Gesamtsystem lokal starten und beobachten | `VertexBPMN.AppHost` und Aspire Dashboard |
| Engine im Terminal steuern oder skripten | `VertexBPMN.Cli` |

Azure ist ein optionales Deployment-Profil, keine Voraussetzung für die lokale Nutzung. Die früheren Azure-Stage-Ressourcen sind gelöscht; derzeit läuft keine VertexBPMN-Umgebung in Azure. Siehe [Azure-Deployment](Azure-Deployment) für Implementierungsumfang und noch offene reale Betriebsabnahmen.

Die Beispiele beziehen sich auf die aktuelle API im Repository. OpenAPI und SDK sollten aus demselben Release stammen.

- [Produktneuigkeiten](Produktneuigkeiten)
