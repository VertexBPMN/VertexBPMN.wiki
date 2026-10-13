# Git-Plugin

Das Git-Plugin verbindet den BPMN-Editor im VertexBPMN Studio mit Git und GitHub. Teams können Modelle aus einem Repository öffnen, Änderungen vergleichen, einen bestätigten Editorstand committen, diesen Commit pushen und einen Pull Request erstellen.

Es handelt sich um eine integrierte optionale Erweiterung, nicht um eine separat zu installierende Plugin-DLL. Die allgemeine Plugin-Verwaltung und ihr Aktivierungsschalter steuern diese Integration nicht.

Stand: 9. Oktober 2026, anhand des aktuellen Quellcodes und der dokumentierten Abnahmen. Der Studio-Arbeitsablauf ist derzeit auf **BPMN-Dateien** ausgerichtet. Gemeinsame Verträge enthalten auch DMN, CMMN und Forms; daraus folgt keine gleichwertige Git-Bedienung in deren Editoren.

### Generische Git-Server: Entwicklungsstand vom 13. Oktober 2026

Im lokalen Entwicklungsbranch `codex/git-generic-servers` ist ein zusätzlicher profilgebundener HTTPS-Pfad angeschlossen: Branchauflösung, Dateiliste, BPMN-Dateien, Historie, Diff, Entwürfe, Commit und konfliktgeschützter Push. Ein eigener Git-Server benötigt dabei keine GitHub App und keine Hosting-API. Anonymes HTTPS ist ausschließlich zum Lesen vorgesehen; Basic-/PAT-Zugriff verwendet ein geschütztes Credential vom Typ `GitHttpBasic` mit `username` und `password`.

Administratoren verwalten tenantgebundene Verbindungsprofile mit Revision, Credential-Referenz, Netzwerkpolicy und CA-Trustprofil. Profile lassen sich über die API unter `/api/source-control/connection-profiles` verwalten und einer Repositorybindung mit Revisionsprüfung zuordnen. Studio berücksichtigt die Fähigkeiten und aktuellen Grants der gewählten Bindung. Ohne qualifizierten Hostingadapter ist keine Pull-Request-Aktion verfügbar.

Dieser Entwicklungsstand ist noch keine veröffentlichte Supportfreigabe. Azure DevOps Services/Server, GitLab, Gitea, Forgejo und GitHub Enterprise sind noch nicht als Anbieter qualifiziert. SSH und ihre Hostingadapter bleiben offen; die Entra-Anwendungsidentität benötigt noch eine echte Azure-Abnahme. Die bestehenden GitHub-App-Funktionen werden getrennt weitergeführt. Der [Umsetzungsplan](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/reviews/2026-10-09_Git-Generische-Server-Unterstuetzung_Implementierungsplan.md) enthält die verbleibenden Abnahmen.

Weitere lokale Umsetzung am 12. Oktober: Profilgebundenes `HttpBearer` verwendet jetzt ein geschütztes Credential vom Typ `GitHttpBearer` mit `token` und tatsächlicher Ablaufzeit `expiresAt`. Rollen, Profil und Credentialrotation werden während der Auflösung erneut geprüft; abgelaufene Credentials geben kein Token frei. Der native Bearer-Kanal wurde unter Windows geprüft. Zusätzlich ist eine explizite Entra-Anwendungsidentität für Azure DevOps Services auf dev.azure.com angeschlossen: geschütztes Credential GitAzureDevOpsEntra mit tenantId, clientId und clientSecret, feste Azure-DevOps-Audience, aktuelle Rechteprüfung und keine implizite Hostidentität. Dies ist noch keine Azure-Anbieterfreigabe; Linux, gemeinsame API-/Studio-Abnahme und die echten Anbieterabnahmen bleiben offen.

Umsetzung am 13. Oktober: Azure DevOps Services besitzt einen getrennten PR-Adapter mit festen Projekt-/Repository-GUIDs und REST-Version 7.1, separaten PAT-/Bearer-/Entra-Credentials, Status und Abgleich nach unbekanntem Create. Azure-Votes werden getrennt von GitHub-Reviews dargestellt. Best�tigte Commit-/Push-/PR-Belege werden dauerhaft und idempotent ins zentrale Audit exportiert; notwendige Migrationen sind vor Aktivierung im freigegebenen Betriebsablauf anzuwenden.

SSH verwendet administrative Netzwerk- und Host-Key-Regeln, einen expliziten Port und ein gesch�tztes `GitSshKey`-Credential mit `username`/`privateKey`, optional `passphrase`. Reads sind an Worker/API und den Studio-Provider angeschlossen; Commit/Push nutzen eigene gesch�tzte Version-5-Auftr�ge und die bestehende Intent-/Wiederaufnahmekette. Passphrasen werden nur f�r die eigene tempor�re Schl�sseldatei �ber einen privaten Kanal freigegeben. Eigene abgelaufene Authentifizierungsdateien werden anhand eines gesch�tzten Besitznachweises bereinigt. Ein ungewisser Push wird �ber den Remote-Ref abgeglichen und nicht blind wiederholt. Azure-PR-Hosting ist aktuell an die dokumentierte HTTPS-Repositoryform gebunden; eine Azure-SSH-PR-Kombination ist damit nicht zugesagt. [Codeabschluss und offene Abnahmen](https://github.com/VertexBPMN/VertexBPMN/blob/codex/git-generic-servers/docs/reviews/2026-10-13_Git-GS07_SSH-Schreibauftraege-und-Passphrase.md).

Die fr�her vorbereitete DeepSeek-�bergabe beschreibt einen historischen Zwischenstand; ma�geblich ist der oben verlinkte aktuelle Bericht.

## Funktionen

| Funktion | Verhalten |
| --- | --- |
| Repository und Branch auswählen | Tenantbezogene Repositorybindungen und freigegebene Modellverzeichnisse; Branch wird auf einen konkreten Commit aufgelöst |
| Modell öffnen | BPMN-Datei aus der gewählten Revision im bestehenden Editor bearbeiten |
| Vergleich und Historie | Aktuellen Snapshot vergleichen und Git-Commithistorie lesen; weitere Ergebnisse seitenweise laden |
| Entwurf und Commit | Entwurfssnapshot speichern und bestätigten Editorstand mit Commit-Nachricht auf einem `vertex/`-Arbeitsbranch committen |
| Push | Nur den zuletzt bestätigten Commit als gesonderten Auftrag pushen |
| Pull Request | Aus einem bestätigten Push einen GitHub-PR auf den konfigurierten Standard- oder Releasebranch erstellen |
| PR-Beleg und Live-Status | Gespeicherten eigenen PR-Auftrag über seine Operation-ID wieder öffnen; aktuellen GitHub-Zustand, tatsächlichen Mergecommit und Reviewhistorie gesondert abfragen |
| Originaldatei | Ursprüngliche Quelldatei herunterladen |

**Entwurf, Commit, Push, Pull Request, Merge und Runtime-Deployment sind getrennte Schritte.** Die Oberfläche führt keinen automatischen Merge aus. Ein PR-Review oder Merge ist keine verifizierte Branch-Protection- oder Releasefreigabe. Der Git-Arbeitsbereich bietet derzeit keinen Git-zu-Runtime-Deploymentablauf.

## Voraussetzungen und Einrichtung

Die Integration ist standardmäßig deaktiviert. Der derzeitige Remote- und Hostingpfad verwendet GitHub über HTTPS mit einer GitHub App; daraus folgt keine Unterstützung beliebiger Git-Hostinganbieter.

Benötigt werden:

- Eine Gitinstallation auf dem **API-Host**, ein absoluter Pfad zur ausführbaren Datei und ein eigenes, geschütztes Workspace-Verzeichnis.
- Eine explizite Hostfreigabe über `SourceControl:AllowedHosts`, insbesondere `github.com` und `api.github.com` für den GitHub-Pfad. Keine Wildcards, URLs oder IP-Adressen in dieser Liste.
- Eine passende JWT-/Keycloak-Konfiguration. `SourceControl:IdentityAuthority` muss mit `Jwt:Authority` ohne abschließenden Schrägstrich übereinstimmen; `Jwt:Audience` bezeichnet den API-Client.
- Ein tenantgebundenes geschütztes Credential vom Typ `KeycloakAdmin`, referenziert durch `SourceControl:IdentityCredentialReference`, mit `clientId` und `clientSecret` für die aktuelle Rollenprüfung. Die lokale Abnahme verwendet `view-users`, `query-clients` und `view-clients` statt `realm-admin`.
- Eine für das Zielrepository installierte GitHub App sowie ein geschütztes Credential vom Typ `GitHubApp` mit `appId`, `installationId`, `repositoryId` und `privateKey`. Die Repositorybindung enthält ausschließlich die Credential-ID. Die App benötigt die jeweils erforderlichen Contents-/Pull-Request-Rechte.
- Persistenz und Data Protection für geschützte Credentials, Editorstände und Aufträge. Workspace-Zugriff und Aufbewahrung müssen zum Betriebsprofil passen.

Die vorhandenen Schlüssel im Abschnitt `SourceControl` sind:

| Schlüssel | Zweck |
| --- | --- |
| `Enabled` | Integration aktivieren oder deaktivieren; Standard ist `false` |
| `GitExecutablePath` | Absoluter Pfad zur Gitinstallation auf dem API-Host |
| `AuthHelperExecutablePath` | Optionaler absoluter Pfad zu einem vertrauenswürdigen Authentifizierungshelper |
| `WorkspaceRoot` | Eigenes absolutes Workspace-Verzeichnis, kein Laufwerkswurzelverzeichnis |
| `AllowedHosts` | Explizit erlaubte HTTPS-DNS-Hosts |
| `IdentityAuthority` | Passender Keycloak-Realm zur JWT-Authority |
| `IdentityCredentialReference` | ID des geschützten Keycloak-Credentials |
| `WorkBranchPrefix` | Muss aktuell `vertex/` sein |
| `Limits` | Größen-, Seiten-, Parallelitäts-, Timeout- und Aufbewahrungsgrenzen |

Konfigurationswerte und Credentials müssen zusammen eingerichtet werden; `Enabled=true` allein genügt nicht. Geheimnisse gehören in die geschützte Credential-Verwaltung, nicht in Repository-URLs, Screenshots oder Dokumentationsbeispiele.

### Integration ausblenden

In der API-Konfiguration:

```json
{
  "SourceControl": {
    "Enabled": false
  }
}
```

Alternativ als Umgebungsvariable:

```powershell
$env:SourceControl__Enabled = "false"
```

API neu starten und Studio-Seite neu laden. Der Git-Arbeitsbereich wird ausgeblendet. Gespeicherte Bindungen, Credentials und Aufträge werden nicht gelöscht. Bei API-Fehlern oder fehlendem Git bleiben Diagnose und erneute Verbindungsprüfung erreichbar.

## Berechtigungen

Die API verlangt ein JWT; ein API-Key allein genügt für `/api/source-control` nicht. Tenant, angemeldeter Benutzer, aktuelle Rollen und Repository-Grants werden serverseitig geprüft. Die Rolle allein berechtigt noch nicht zum Repositoryzugriff; auch ein Admin benötigt einen passenden Grant.

| Rolle | Obergrenze der Berechtigungen |
| --- | --- |
| `ReadOnly` | Lesen |
| `ProcessManager` | Lesen und fachliche Aktionen gemäß expliziten Grants; keine Repositoryverwaltung |
| `Admin` | Auch Verwaltung, jeweils mit expliziten Grants |

Repository-Grants unterscheiden `Read`, `Commit`, `Push`, `PullRequest`, `Deploy` und `Manage`. Jede Aktion benötigt zusätzlich Leserecht. Der vorhandene `Deploy`-Grant ist kein Beleg für einen fertig angeschlossenen Git-Deploymentpfad.

## Arbeitsablauf im Studio

1. Im BPMN-Editor **Git model workspace** öffnen und **Connect / refresh repositories** wählen.
2. Repository, Branch und Modellverzeichnis auswählen. Mit **Resolve branch / browse files** die Dateiliste aus einer festgelegten Revision laden.
3. Eine BPMN-Datei auswählen und mit **Open in existing BPMN editor** öffnen. Änderungen im vorhandenen Editor vornehmen.
4. Mit **Compare current snapshot** den Unterschied prüfen; bei Bedarf **Git history** öffnen oder **Save draft snapshot** verwenden.
5. Eine Commit-Nachricht eingeben und **Commit confirmed editor snapshot** ausführen. Auf den abgeschlossenen Auftragsstatus und Commit-Beleg warten.
6. Mit **Push last confirmed commit only** genau diesen Commit pushen. Danach PR-Ziel, Titel und Beschreibung eingeben und **Create PR for confirmed push** wählen.
7. Den PR auf GitHub prüfen. Mit **Check current GitHub PR status** den aktuellen Zustand und die Reviewhistorie lesen. Historischer Erstellungsbeleg und zuletzt abgefragter Hostingzustand werden getrennt angezeigt.
8. Nach einem Neustart kann ein eigener bestätigter PR-Auftrag über **Confirmed PR operation ID** und **Reopen stored PR receipt (read only)** wieder geöffnet werden. Dazu muss kein Modell geladen werden.

Admins können im Bereich **Repository administration** eine HTTPS-Repositorybindung mit Credential-Referenz, Standard-/Releasebranch und Modellverzeichnis anlegen sowie die Grants mit Revisionsprüfung ersetzen.

## Aufträge, Fehler und Wiederanlauf

Commit, Push und PR-Erstellung werden als persistente Aufträge verarbeitet. **Cancel waiting (accepted jobs continue)** beendet das Warten in der Oberfläche; bereits angenommene Aufträge laufen weiter. Den Status mit **Refresh durable job status** prüfen.

Wiederholungen desselben angenommenen Editorstands beziehungsweise PR-Auftrags verwenden dessen bestehende Identität. Bei unbekanntem Remote-Ergebnis, Revisionskonflikt oder Rechteentzug zuerst den gespeicherten Status und die Diagnose prüfen. Kein neuer Schreibauftrag sollte allein wegen einer verlorenen Antwort erzeugt werden. Der PR-Pfad enthält einen Abgleich nach ungewissem Erstellungsergebnis.

## Abnahmestatus und Grenzen

Dokumentiert sind lokale Vertrags-, Transport-, Persistenz- und Keycloak-Prüfungen sowie ausgewählte sichtbare Abläufe in einem isolierten GitHub-Testrepository. PR-Erstellung, Wiederöffnung eines gespeicherten Belegs und positive Live-Mergeabfrage wurden dort sichtbar geprüft. Für das Ein-/Ausblenden des Git-Panels sind vier lokale UI-Fälle dokumentiert.

Die Reviewhistorie ist implementiert und durch Adaptertests geprüft; ihre sichtbare Abnahme im laufenden Studio ist im aktuellen Reviewbericht noch offen. Ebenso offen bleiben unter anderem unabhängige Audit-/Reviewverifikation, reale Lost-Response-/Rechteentzugsfälle, vollständige automatisierte HTTP-/UI-Regression und strenger Gesamtbuild/Gesamtregression. **G07 ist nicht insgesamt abgeschlossen; daraus wird keine Produktionsfreigabe abgeleitet.** Die früheren Testergebnisse wurden für diese Dokumentationsänderung nicht erneut ausgeführt.

## Quellen und weiterführende Dokumentation

- [Plug-in-Katalog](Plug-ins)
- [Konfiguration](Konfiguration) und [Authentifizierung](Authentifizierung)
- [Source-Control-Verträge und Optionen](https://github.com/VertexBPMN/VertexBPMN/tree/master/src/VertexBPMN.SourceControl.Abstractions)
- [API-Endpunkte](https://github.com/VertexBPMN/VertexBPMN/blob/master/src/VertexBPMN.Api/Controllers/SourceControlController.cs)
- [Studio-Arbeitsbereich](https://github.com/VertexBPMN/VertexBPMN/blob/master/src/VertexBPMN.Studio/Components/Modeling/SourceControlWorkspacePanel.razor)
- [Source-Control-Tests](https://github.com/VertexBPMN/VertexBPMN/tree/master/tests/VertexBPMN.SourceControl.Tests)
- [Lokale Git-/Keycloak-Abnahme](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/testing/git-keycloak-local-acceptance.md)
- [PR-Implementierung und Abnahmegrenzen](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/reviews/2026-10-08_Git-G07_PR-Antwortvalidierung.md)
- [Git-Konfigurationsschalter im Studio](https://github.com/VertexBPMN/VertexBPMN/blob/master/docs/reviews/2026-10-08_Git-Konfigurationsschalter-Studio.md)
