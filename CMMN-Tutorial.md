# CMMN Tutorial

CMMN eignet sich für fallbasierte Abläufe, bei denen der nächste Schritt von Ereignissen, Case File Items oder menschlichen Entscheidungen abhängt.

## Case-Modell registrieren

Ein minimales Modell kann über `POST /api/cmmn/register` registriert werden:

```powershell
$cmmn = @'
<?xml version="1.0" encoding="UTF-8"?>
<cmmn:definitions xmlns:cmmn="http://www.omg.org/spec/CMMN/20151109/MODEL"
                  targetNamespace="https://vertexbpmn.dev/examples">
  <cmmn:case id="CustomerOnboarding" name="Customer Onboarding">
    <cmmn:casePlanModel id="CustomerOnboardingPlan">
      <cmmn:stage id="OnboardingStage" />
    </cmmn:casePlanModel>
  </cmmn:case>
</cmmn:definitions>
'@

$body = @{ CaseId = "CustomerOnboarding"; CmmnXml = $cmmn } |
  ConvertTo-Json

Invoke-RestMethod -Method Post `
  -Uri http://localhost:51870/api/cmmn/register `
  -ContentType application/json -Body $body
```

## Case ausführen

```powershell
$body = @{ CaseId = "CustomerOnboarding"; CmmnXml = $cmmn } |
  ConvertTo-Json

Invoke-RestMethod -Method Post `
  -Uri http://localhost:51870/api/cmmn/execute `
  -ContentType application/json -Body $body
```

Die Antwort enthält einen Trace der ausgeführten Case-Schritte.

## Ereignisse und Case File Items

Ein User Event kann Daten übergeben:

```powershell
$body = @{
  CaseId = "CustomerOnboarding"
  EventId = "DocumentsReceived"
  EventData = @{ documentId = "DOC-42" }
} | ConvertTo-Json -Depth 10

Invoke-RestMethod -Method Post `
  -Uri http://localhost:51870/api/cmmn/trigger-event `
  -ContentType application/json -Body $body
```

Ein Case File Item wird aktualisiert:

```json
{
  "CaseId": "CustomerOnboarding",
  "CaseFileItemId": "riskLevel",
  "NewValue": "low"
}
```

Der zugehörige Endpunkt ist `POST /api/cmmn/update-casefile`.

## Ad-hoc-Subprozess

Für fallbezogene, dynamisch hinzugefügte Arbeit:

```http
POST /api/cmmn/generate-adhoc
Content-Type: application/json

{"CaseId":"CustomerOnboarding"}
```

## Tipps

- Verwende stabile `CaseId`-Werte und dokumentiere deren Lebenszyklus.
- Prüfe CMMN-XML vor dem Registrieren mit einem CMMN-Modeler.
- Nutze Case File Items für fachliche Daten, nicht für Secrets.
- Schütze alle CMMN-Endpunkte in produktiven Umgebungen mit HTTPS und Authentifizierung.