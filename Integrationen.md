# Integrationen

## REST und JavaScript

Die REST-API ist der einfachste Integrationspunkt für Browser- und Backend-Clients. Verwende JSON und authentifiziere mit Bearer Token oder API-Key.

```javascript
const response = await fetch("https://bpmn.example.com/api/decision/evaluate", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Authorization": `Bearer ${token}`
  },
  body: JSON.stringify({
    decisionKey: "approvalDecision",
    variables: { amount: 1250, country: "DE" }
  })
});

const result = await response.json();
```

Für Browserzugriffe muss die Origin in `Cors:AllowedOrigins` konfiguriert sein. Tokens nicht in URLs oder Browser-Local-Storage ablegen.

## Python

```python
import requests

response = requests.post(
    "https://bpmn.example.com/api/decision/evaluate",
    headers={"Authorization": f"Bearer {token}"},
    json={"decisionKey": "approvalDecision", "variables": {"amount": 1250}},
    timeout=30,
)
response.raise_for_status()
print(response.json())
```

Das Repository enthält `sdk-examples/sdk-example-python.py`; dieser ältere Platzhalter verwendet nicht automatisch die packbare .NET-SDK-API. Vor einer Veröffentlichung als offizielles Python-SDK muss er an einen realen Endpoint angepasst und getestet werden.

## Java

Java-Anwendungen können dieselben REST-Endpunkte mit `java.net.http.HttpClient` oder einer vorhandenen HTTP-Bibliothek aufrufen:

```java
var request = HttpRequest.newBuilder()
    .uri(URI.create(baseUrl + "/api/decision/evaluate"))
    .header("Authorization", "Bearer " + token)
    .header("Content-Type", "application/json")
    .POST(HttpRequest.BodyPublishers.ofString(jsonBody))
    .build();
var response = HttpClient.newHttpClient().send(request,
    HttpResponse.BodyHandlers.ofString());
```

## C# und NuGet SDK

Das packbare SDK liegt im Hauptrepository unter `src/VertexBPMN.Sdk`. Nach einem NuGet-Release:

```powershell
dotnet add package VertexBPMN.Sdk
```

Die API-URL wird über `VertexBpmnClientOptions` konfiguriert. Für interne Builds kann das erzeugte `.nupkg` lokal verwendet werden. Das bestehende Beispiel `sdk-examples/sdk-example-csharp.cs` sollte vor einer offiziellen Dokumentation gegen die aktuelle SDK-Oberfläche geprüft werden.

## gRPC

Die gRPC-Dienste sind für typisierte Service-zu-Service-Kommunikation vorgesehen. Verwende die generierten Clients aus den Proto-Verträgen und sichere den Kanal mit TLS. Für öffentliche oder browsernahe Integrationen ist REST meist einfacher.

```text
Client -> TLS gRPC channel -> VertexBPMN gRPC service
```

Die genaue Adresse und die aktivierten Dienste hängen von der Laufzeitkonfiguration und dem Deployment ab.

## SignalR

SignalR eignet sich für Live-Prozessmonitoring. Der Client verbindet sich mit dem konfigurierten Hub und sendet das Bearer Token über den vorgesehenen Access-Token-Mechanismus des jeweiligen Clients. Der Hub ist authentifiziert; nicht authentifizierte Verbindungen sind nicht als öffentlich anzunehmen.

```javascript
const connection = new signalR.HubConnectionBuilder()
  .withUrl("https://bpmn.example.com/hubs/process-monitoring", {
    accessTokenFactory: () => token
  })
  .withAutomaticReconnect()
  .build();

connection.on("ProcessUpdated", update => console.log(update));
await connection.start();
```

## MCP und Plugins

MCP und Plugins sind Integrationsflächen für Automatisierung und erweiterbare Komponenten. Aktiviere sie nur, wenn die benötigte Vertrauensgrenze, Authentifizierung und Netzwerkisolierung vorhanden sind. Plugin-Dateien und MCP-Zugriffe sollten wie Produktionscode versioniert, geprüft und überwacht werden.

Für die konkreten KI-Funktionen und ihre Grenzen siehe [KI-Integration](KI-Integration).

## Runtime-Messaging: Azure Service Bus, RabbitMQ und Kafka

Runtime-Ereignisse werden zuerst dauerhaft in der Datenbank-Outbox abgelegt und anschließend durch den konfigurierten Transport veröffentlicht. Der Service-Bus-Transport ist damit kein direkter Ersatz für die persistente Dispatcher-/Outbox-Grenze. Für die Nachrichtenverarbeitung gelten mindestens-einmal-Zustellung und idempotente Inbox-Verarbeitung; Broker-Duplikaterkennung allein garantiert keine genau-einmaligen Geschäftseffekte.

Azure Service Bus ist ein optionaler Transport neben RabbitMQ und Kafka. Seine Inbox-/Outbox-Verarbeitung nutzt Managed Identity, sofern die Azure-Umgebung entsprechend berechtigt und konfiguriert ist. Die Azure-Integration ist für Runtime-Nachrichten zwischen Engine-Komponenten vorgesehen. Externe Service Tasks und `VertexBPMN.AgentWorker` verwenden weiterhin HTTP, nicht den Service Bus.

Die lokale und selbst gehostete Konfiguration bleibt unverändert nutzbar. Azure Service Bus setzt eine separat bereitgestellte Azure-Umgebung voraus; im Moment ist keine VertexBPMN-Azure-Stage aktiv und der reale Broker-Ende-zu-Ende-Test muss in einer isolierten Azure-Umgebung erfolgen. Details zu Opt-in-Tests stehen im Hauptrepository unter `docs/runbooks/azure-service-bus-integration-tests.md`.

## Git und Plug-ins

Das [Git-Plugin](Git-Plugin) ergänzt den BPMN-Editor um Repositoryzugriff, Vergleich, Historie, Commit, Push und GitHub-Pull-Requests. Einrichtung, Berechtigungen und Abnahmegrenzen stehen auf der Detailseite. Der [Plug-in-Katalog](Plug-ins) bildet den Einstieg für weitere Erweiterungen.
