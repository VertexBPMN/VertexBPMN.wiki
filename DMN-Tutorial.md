# DMN Tutorial

DMN-Entscheidungstabellen kapseln fachliche Regeln und können aus BPMN oder über REST ausgewertet werden.

## Entscheidung deployen

Ein minimales DMN-Modell mit `decisionTable` wird über `POST /api/decision/deploy` registriert. Verwende für produktive Modelle den vollständigen DMN-XML-Export aus dem Modeler.

```powershell
$dmn = Get-Content .\loan-approval.dmn -Raw
$body = @{
  DecisionKey = "LoanApproval"
  Name = "Loan approval"
  DmnXml = $dmn
  TenantId = "sales"
} | ConvertTo-Json

Invoke-RestMethod -Method Post `
  -Uri http://localhost:51870/api/decision/deploy `
  -ContentType application/json -Body $body
```

## Entscheidung suchen

```http
GET /api/decision/by-key?decisionKey=LoanApproval&tenantId=sales
```

## Entscheidung auswerten

```powershell
$body = @{
  DecisionKey = "LoanApproval"
  Inputs = @{
    creditScore = 720
    monthlyIncome = 4500
    requestedAmount = 15000
  }
} | ConvertTo-Json -Depth 10

Invoke-RestMethod -Method Post `
  -Uri http://localhost:51870/api/decision/evaluate `
  -ContentType application/json -Body $body
```

## BPMN-Integration

Ein BPMN `BusinessRuleTask` kann eine Entscheidung über den registrierten Decision Key referenzieren. Halte die Eingaben des Tasks und die Spaltennamen der DMN-Tabelle stabil.

## Tipps

- Teste Grenzwerte wie `0`, `null` und den Übergang zwischen zwei Regeln.
- Definiere eine eindeutige Default-Regel oder behandle keinen Treffer explizit.
- Versioniere DMN-Dateien zusammen mit den zugehörigen BPMN-Modellen.
- Verwende keine Geheimnisse als DMN-Eingaben oder -Ausgaben.