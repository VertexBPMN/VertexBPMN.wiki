# VertexBPMN CLI

Die `VertexBPMN.Cli` ist die Terminal-Control-Plane für lokale Ausführung, Deployment, Validierung, Konfiguration und Workflow-Trigger. Sie verwendet dieselben Engine-, Application- und Infrastructure-Registrierungen wie der übrige Produktpfad.

## Voraussetzungen

- .NET SDK 10
- geklontes VertexBPMN-Repository
- für persistente Produktionspfade die entsprechenden Datenbank- und Broker-Verbindungen

## Aus dem Repository starten

Interaktive Sitzung:

```powershell
dotnet run --project src/VertexBPMN.Cli
```

Einzelnen Befehl ausführen:

```powershell
dotnet run --project src/VertexBPMN.Cli -- validate models/order.bpmn
dotnet run --project src/VertexBPMN.Cli -- deploy-bpmn models/order.bpmn acme
dotnet run --project src/VertexBPMN.Cli -- dashboard
```

Hilfe anzeigen, ohne Host oder Persistenz zu initialisieren:

```powershell
dotnet run --project src/VertexBPMN.Cli -- --help
```

## Installation als .NET Tool

Das Projekt ist als .NET Tool mit der Package-ID `VertexBPMN.Cli` und dem Kommando `vertexbpmn` paketiert. Sobald die gewünschte Version auf NuGet veröffentlicht ist, erfolgt die Installation mit:

```powershell
dotnet tool install --global VertexBPMN.Cli
vertexbpmn --help
```

Vor der Installation muss die Version auf [NuGet.org](https://www.nuget.org/packages/VertexBPMN.Cli) verfügbar sein. Ein erfolgreicher lokaler `dotnet pack` oder CI-Build allein bedeutet noch keine Veröffentlichung.

## Interaktiver und One-shot-Modus

Im interaktiven Modus bleibt der Host aktiv und Befehle werden am Prompt ausgeführt:

```text
vertexbpmn> validate models/order.bpmn
vertexbpmn> register-bpmn order models/order.bpmn
vertexbpmn> execute-id order
vertexbpmn> status
vertexbpmn> exit
```

Im One-shot-Modus folgt der Befehl nach `--`. Dieser Modus eignet sich für Skripte und CI-Aufgaben:

```powershell
dotnet run --project src/VertexBPMN.Cli -- test-run models/order.bpmn '{"amount":120}' acme
```

## Befehlsübersicht

### BPMN, DMN, CMMN und Formulare

| Befehl | Zweck |
| --- | --- |
| `validate <bpmn-file>` | BPMN-Semantik validieren |
| `test-run <bpmn-file> <variables-json> [tenant]` | BPMN deployen und als Testinstanz starten |
| `execute <bpmn-file>` | BPMN-Datei direkt ausführen |
| `execute-id <process-id>` | registrierten BPMN-Prozess ausführen |
| `deploy-bpmn <bpmn-file> [tenant]` | BPMN persistent für API-Ausführung oder Trigger deployen |
| `deploy-dmn <dmn-file> [tenant]` | DMN-Definition deployen |
| `deploy-form <form-json> [tenant]` | Formularschema deployen |
| `register-bpmn <id> <bpmn-file>` | BPMN lokal registrieren |
| `register-dmn <id> <dmn-file>` | DMN lokal registrieren |
| `register-cmmn <id> <cmmn-file>` | CMMN lokal registrieren |
| `execute-case <cmmn-file>` | CMMN-Case lokal ausführen |
| `import-n8n <workflow-json> [output-bpmn] [tenant]` | n8n-Workflow konvertieren und Importbericht ausgeben |

### Runtime und Dashboard

| Befehl | Zweck |
| --- | --- |
| `status` | Worker- und Pending-Zusammenfassung anzeigen |
| `pending` | wartende Prozess- und Case-Tokens anzeigen |
| `workers` | aktive Worker auflisten |
| `dashboard` oder `studio` | API und Studio starten und Browser öffnen |

### Workflow-Trigger

```text
trigger create <name> <process-key> [tenant]
trigger list [tenant]
trigger invoke <id> <secret> [variables-json] [business-key]
trigger enable|disable <id> [tenant]
trigger delete <id> [tenant]
```

Das Secret eines neuen Triggers muss wie ein Zugangstoken behandelt und darf nicht in Git, Logs oder BPMN-Modelle geschrieben werden.

### Konfiguration

```text
config list
config get <key>
config set <key> <value>
config remove <key>
```

Die CLI akzeptiert abgeflachte .NET-Konfigurationsschlüssel:

```powershell
dotnet run --project src/VertexBPMN.Cli -- config set Dependencies__Ai__DefaultModel gpt-4o-mini
dotnet run --project src/VertexBPMN.Cli -- config set Dependencies__Mcp__Enabled true
```

Persistierte Werte liegen standardmäßig in der SQLite-Datenbank aus `ConnectionStrings:DependencyRegistry` (`vertexbpmn-dependencies.db`). Die Priorität ist:

1. `VERTEXBPMN_`-Umgebungsvariablen
2. persistierte Datenbankwerte
3. JSON-Konfiguration

Prozess- und Runtime-Daten verwenden weiterhin die separat konfigurierte Infrastructure-Persistenz.

### Credentials und Connectoren

Die CLI stellt außerdem Befehle für Credential-Metadaten, Secret-Rotation, Connectoren und Templates bereit:

```text
credential create|list|rotate ...
connector create|list|test ...
template list [tenant]
```

Die vollständige Syntax der installierten Version liefert `vertexbpmn --help`.

## Dashboard-Control-Plane

`dashboard` beziehungsweise `studio` führt folgenden Ablauf aus:

1. Eine bereits erreichbare API auf `http://localhost:51870/` wiederverwenden.
2. Andernfalls `VertexBPMN.Api` starten.
3. Bis zum erfolgreichen API-Health-Check warten.
4. `VertexBPMN.Studio` auf `http://localhost:5263/` starten.
5. Studio im Standardbrowser öffnen.

Die Werte unter `Dashboard` in `src/VertexBPMN.Cli/appsettings.json` steuern Projektpfade, URLs, Auto-Start, Browseröffnung und Timeout.

Der CLI-Dashboard-Befehl startet API und Studio direkt. Der [Aspire AppHost](Aspire-AppHost) orchestriert zusätzlich PostgreSQL und RabbitMQ und bietet das Aspire Dashboard mit Logs, Traces, Metriken und Ressourcenzuständen.

## Fehlerdiagnose

- `--help` funktioniert ohne Datenbankzugriff und ist der erste Diagnosebefehl.
- Bei `Dashboard project was not found` muss der Befehl aus dem Repository oder mit gültigen absoluten Projektpfaden ausgeführt werden.
- Bei einem Dashboard-Timeout zuerst `http://localhost:51870/api/health` und die API-Logs prüfen.
- Persistenz zwischen getrennten CLI-Prozessen erfordert korrekt konfigurierte Connection Strings.

