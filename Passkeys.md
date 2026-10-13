# Passkeys mit Keycloak

VertexBPMN Studio unterstützt optional die passwortlose Anmeldung über Keycloak.
Keycloak registriert, speichert und prüft Passkeys. Studio und API bleiben OIDC-
und JWT-Clients; Rollen und Tenant-Zuordnung werden weiterhin geprüft.

## Einrichtung

Voraussetzung ist eine funktionierende Studio-OIDC-Konfiguration mit Keycloak.
Die [Studio-Anleitung](https://github.com/VertexBPMN/VertexBPMN/blob/codex/keycloak-passkeys/docs/runbooks/studio-authentication.md)
beschreibt OIDC, Claims und Sitzungen. Danach können Betreiber diese optionalen
Einstellungen ergänzen:

```powershell
$env:StudioAuthentication__AccountManagementUrl = "https://identity.example.com/realms/vertexbpmn/account/"
$env:StudioAuthentication__PasskeyRegistrationEnabled = "true"
```

Die Account-URL muss außerhalb des lokalen OidcTest-Profils HTTPS verwenden.
Ohne URL erscheint kein Verwaltungslink. Die Keycloak-spezifische Registrierung
ist standardmäßig deaktiviert und bleibt bei lokaler Entwicklungs- oder
UI-Testauthentifizierung ausgeschaltet.

Die Realm-Vorlage für Keycloak 26.7.3 aktiviert discoverable Passkeys mit
erforderlicher Benutzerverifikation. Die Aktion `webauthn-register-passwordless`
ist aktiviert, aber keine Standardaktion für alle Benutzer. Hardware-Sicherheitsschlüssel
sind durch die offene Authenticator-Auswahl ebenfalls zugelassen.
`localhost` ist ausschließlich die RP ID des lokalen Piloten. Für Produktion
muss der Betreiber vor der ersten Einschreibung eine zur öffentlichen
Keycloak-Domain und WebAuthn-Origin passende RP ID festlegen.

## Nutzung

1. Im Studio anmelden und die SSO-Seite öffnen.
2. **Add a passkey** wählen. Keycloak führt durch die Registrierung auf einem
   kompatiblen Gerät oder Sicherheitsschlüssel.
3. Bei Abbruch bleibt die vorhandene Studio-Sitzung erhalten. Das Studio zeigt
   kein selbst abgeleitetes Erfolgsbanner für die Provider-Aktion.
4. Für eine neue Anmeldung die Passkey-Option bei Keycloak verwenden.
5. Über **Manage sign-in methods** weitere Anmeldemethoden im Providerkonto
   verwalten.

Die Registrierung nutzt den bestehenden OIDC-Handler mit State, Nonce, PKCE
und PAR. Keycloak entscheidet anhand seiner Reauthentifizierungskonfiguration,
ob eine erneute Bestätigung notwendig ist; nicht jeder Klick erzwingt eine
frische Anmeldung. Ohne gültigen Tenant entsteht auch nach erfolgreicher
Passkeyprüfung keine Studio-Sitzung.

## Lokaler Nachweis und Betriebsgrenzen

Am 13.10.2026 bestanden 20/20 kombinierte Keycloak-Browser-Sicherheitsfälle,
darunter Registrierung und erneute Passkeyanmeldung, Registrierung aus Studio
über PAR, Abbruch und Ablehnung echter Tokens ohne Tenant. Verwendet wurde ein
virtueller Chromium-Authenticator mit Keycloak 26.7.3. Das ist keine Abnahme
realer Geräte oder einer Produktionsumgebung.

Vor dem Rollout sind RP ID, Recovery bei Verlust aller Passkeys, MFA/TOTP,
Unternehmens-SSO und Offboarding festzulegen. Eine spätere RP-ID-Änderung kann
vorhandene Passkeys unbrauchbar machen. Passkeys werden bei einem Providerwechsel
nicht automatisch übertragen. Die Funktion verpflichtet nicht alle Benutzer
zur Einschreibung und verändert nicht die bestehende MFA-Policy.

- [Lokaler Pilot und Testbefehle](https://github.com/VertexBPMN/VertexBPMN/blob/codex/keycloak-passkeys/deploy/keycloak/README.md)
- [Abnahme und verbleibende Grenzen](https://github.com/VertexBPMN/VertexBPMN/blob/codex/keycloak-passkeys/docs/reviews/2026-10-13_Keycloak-Passkeys_AIA-und-Tenant-Abnahme.md)

Die verlinkte Implementierung liegt im Featurebranch `codex/keycloak-passkeys`;
die Verfügbarkeit im Hauptbranch setzt den Merge des zugehörigen Pull Requests voraus.
