# Authentifizierung

Studio kann über Keycloak optional Passkeys für die passwortlose Anmeldung nutzen.
Einrichtung, Registrierung, Kontoverwaltung und Betriebsgrenzen stehen unter
[Passkeys](Passkeys). Die API verwendet weiterhin ihre bestehenden JWT- und
Tenantprüfungen.

Außerhalb der Development-Konfiguration erwartet die API eine JWT-Konfiguration. Standardmäßig werden Bearer Tokens verwendet.

## JWT mit Authority

```powershell
$env:Jwt__Authority = "https://identity.example.com"
$env:Jwt__Issuer = "https://identity.example.com"
$env:Jwt__Audience = "vertexbpmn-api"
$env:ASPNETCORE_ENVIRONMENT = "Production"
```

Alternativ kann eine symmetrische Signatur verwendet werden:

```powershell
$env:Jwt__SecretKey = "at-least-32-bytes-long-production-secret"
$env:Jwt__Audience = "vertexbpmn-api"
```

In Produktion ist ein externer Identity Provider mit `Jwt:Authority` vorzuziehen. `Jwt:SecretKey` nicht in Shell-History, Compose-Dateien oder Git speichern.

## API-Key

API-Keys werden aus `ApiKeys` gelesen:

```powershell
$env:ApiKeys__0 = "replace-with-a-long-random-key"
```

Der Client sendet:

```http
X-API-Key: replace-with-a-long-random-key
```

Der API-Key authentifiziert als `ApiUser` mit Rolle `ApiAccess`. Für `Admin` oder `ProcessManager` ist ein JWT mit passenden Claims erforderlich.

## Rollen und Policies

| Policy | Erforderlicher Role Claim |
| --- | --- |
| `AdminOnly` | `Admin` |
| `ProcessManager` | `Admin` oder `ProcessManager` |
| `ReadOnly` | `Admin`, `ProcessManager` oder `ReadOnly` |
| `ApiKeyRequired` | Authentifizierter API-Key |

Die API verwendet eine Fallback-Policy, die standardmäßig Authentifizierung verlangt. Endpunkte ohne sichtbares `[Authorize]` sollten nicht automatisch als öffentlich betrachtet werden.

## Testaufruf

```powershell
$headers = @{ Authorization = "Bearer $env:VERTEXBPMN_TOKEN" }
Invoke-RestMethod -Uri http://localhost:51870/api/vertex/process-instance -Headers $headers
```

Aktiviere in Produktion HTTPS, schütze Swagger und rotiere Schlüssel regelmäßig.
