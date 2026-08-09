# Konfiguration

Die API liest Standardwerte aus `appsettings.json` und überschreibt sie abhängig von Environment und Umgebungsvariablen.

## Connection Strings

```powershell
$env:ConnectionStrings__BpmnDbContext = "Data Source=dev-bpmn.db"
$env:ConnectionStrings__ProcessMiningEvents = "Data Source=dev-events.db"
$env:ConnectionStrings__DecisionDbContext = "Data Source=dev-decision.db"
```

Für Produktion sollte eine verwaltete PostgreSQL- oder SQL-Server-Datenbank verwendet werden. Zugangsdaten gehören in einen Secret Store.

## Module

```json
{
  "Modules": {
    "Engine": true,
    "Persistence": true,
    "Grpc": true,
    "SignalR": true,
    "Telemetry": true,
    "Plugins": false,
    "BackgroundJobs": true,
    "Swagger": false
  }
}
```

Als Umgebungsvariable wird aus `Modules:Telemetry` beispielsweise:

```powershell
$env:Modules__Telemetry = "true"
```

## Rate Limiting

```json
{
  "RateLimiting": {
    "PermitLimit": 120,
    "WindowSeconds": 60,
    "QueueLimit": 0
  }
}
```

Bei mehreren API-Instanzen muss ein gemeinsamer oder vorgeschalteter Rate-Limit-Mechanismus berücksichtigt werden.

## AI-Provider

```powershell
$env:OPENAI_API_KEY = "..."
$env:ANTHROPIC_API_KEY = "..."
$env:GEMINI_API_KEY = "..."
```

Tokens niemals in `appsettings.json`, BPMN-XML oder Git committen.

## Environments

Verwende `ASPNETCORE_ENVIRONMENT=Development`, `Stage` oder `Production`. Produktionswerte sollten nicht aus `appsettings.Development.json` übernommen werden.
