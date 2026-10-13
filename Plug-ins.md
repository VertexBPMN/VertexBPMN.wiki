# Plug-ins

VertexBPMN lässt sich um zusätzliche Integrationen erweitern. Diese Seite ist der zentrale Einstieg für Plug-ins und optionale Erweiterungen. Für jedes neue Plug-in wird eine eigene Detailseite mit Zweck, Voraussetzungen, Einrichtung, Bedienung und aktuellem Abnahmestatus ergänzt.

## Katalog

| Erweiterung | Zweck | Dokumentation und Stand |
| --- | --- | --- |
| Git-Plugin | BPMN-Modelle im Studio aus Git laden, vergleichen, versionieren und über GitHub-Pull-Requests zusammenarbeiten | [Git-Plugin](Git-Plugin): implementierte Studio-/API-Pfade; ausgewählte lokale und isolierte GitHub-Abnahmen, weitere Prüfungen offen |

Das Git-Plugin ist eine integrierte, optional aktivierbare Source-Control-Erweiterung. Es wird über `SourceControl` konfiguriert und benötigt keine separat hochzuladende Plugin-DLL. Das allgemeine Assembly-Plug-in-System ist eine eigene Erweiterungsfläche; dessen Aktivierung ersetzt die Git-Konfiguration nicht.

Entwicklungsstand vom 13. Oktober 2026: Der Branch `codex/git-generic-servers` erg�nzt profilgebundene HTTPS- und SSH-Grundfunktionen f�r eigene Git-Server, einen getrennten Azure-DevOps-Services-PR-Adapter und den dauerhaften Export best�tigter Schreibbelege ins Audit. SSH umfasst Read, Commit/Push und einen optionalen Passphrasekanal. Echte Anbieter-, SSH-Server-, Linux-, Browser- und Crashabnahmen stehen aus; dies ist keine ver�ffentlichte Supportfreigabe. Details: [Git-Plugin](Git-Plugin).

## Weitere Erweiterungen dokumentieren

Ein neuer Eintrag erhält eine eigene Wiki-Seite mit diesen Angaben:

- **Zweck und Umfang:** Welche Aufgabe löst das Plug-in, und welche Modelltypen oder Anbieter unterstützt es?
- **Voraussetzungen:** Benötigte Versionen, externe Dienste und Berechtigungen.
- **Einrichtung:** Tatsächliche Konfigurationsschlüssel und sichere Credential-Referenzen.
- **Bedienung:** Ein nachvollziehbarer Arbeitsablauf mit Fehler- und Wiederanlaufverhalten.
- **Status und Grenzen:** Implementierung, lokale Tests und externe Abnahme getrennt benennen.
- **Quellen:** Relevanter Code, Tests und Betriebsanleitungen.

Neue Plug-ins werden in den Katalog aufgenommen, sobald ihr konkreter Umfang beschrieben werden kann. Geplante Erweiterungen sind entsprechend zu kennzeichnen.

## Weiterführend

- [Git-Plugin](Git-Plugin)
- [Integrationen](Integrationen)
- [KI-Integration](KI-Integration)
- [Konfiguration](Konfiguration)
