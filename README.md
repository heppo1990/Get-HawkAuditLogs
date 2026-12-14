# Get-HawkAuditLogs

PowerShell-Skript zum Sammeln von Hawk-Forensikdaten und Entra-Anmeldeprotokollen.

## Einrichtung

1. Lade `Get-HawkAuditLogs.ps1` und `Get-HawkAuditLogs.settings.json` aus dem neuesten [GitHub-Release](https://github.com/heppo1990/Get-HawkAuditLogs/releases) herunter.
2. Trage die `TenantID` in der Settings-Datei ein. Ergänze bei Bedarf die Mail-Einstellungen.
3. Für die Standortanreicherung mit Stadt und Region trägst du unter `GeoLocation.ApiToken` einen IPinfo-Legacy-API-Token ein. IPinfo Lite liefert keine Stadt- oder Regionsangaben. Fehlt der Token oder schlägt eine Abfrage fehl, läuft das Skript mit unbekanntem Standort weiter.
4. Starte das Skript in PowerShell 7 als Administrator.

## Voraussetzungen

- Windows mit PowerShell 7. Das Skript benötigt Administratorrechte, da es die benötigten PowerShell-Module systemweit installiert und aktualisiert.
- Internetzugriff auf GitHub und die PowerShell Gallery für Skriptupdates, Modulinstallation und Versionsprüfungen.
- Ein Entra-Konto, mit dem du dich interaktiv bei Microsoft Graph und Exchange Online anmelden kannst. Die angeforderten Graph-Berechtigungen müssen im Tenant genehmigt sein; für die Hawk-Abfragen sind außerdem ausreichende Exchange-Online-Berechtigungen erforderlich. Die nötigen Berechtigungen hängen von der Tenant-Konfiguration ab.

Beim ersten Start installiert das Skript die in der Settings-Datei festgelegten Module. Die Anmeldung bei Microsoft Graph und Exchange Online erfolgt interaktiv.

## Skript- und Settings-Updates

Beim Start prüft das Skript das neueste GitHub-Release und kontrolliert die SHA-256-Prüfsummen. Ist eine neuere Skriptversion verfügbar, wird sie heruntergeladen und automatisch neu gestartet. Die Settings-Datei wird ebenfalls aktualisiert: Neue Schlüssel werden ergänzt, vorhandene Werte und zusätzliche eigene Schlüssel bleiben erhalten. `SettingsVersion` wird aus der veröffentlichten Settings-Datei übernommen. Mit `ScriptUpdates.Enabled: false` kannst du Online-Updates abschalten.

## Modulversionen

Die festgelegten Modulversionen stehen unter `ModuleVersions` in der Settings-Datei. Nach einem Modulupdate und der Sammlung fragt das Skript, ob der Lauf erfolgreich war. Mit `J` werden die neuen Modulversionen in der Settings-Datei gespeichert.

## Ausgabe und Aufbewahrung

Die Ergebnisse werden standardmäßig unter `C:\Skripte\AuditLogs` in einem eigenen Hawk-Ordner pro Lauf gespeichert. Das Skript löscht Hawk-Laufordner, deren Änderungsdatum mehr als 730 Tage zurückliegt. Leere ältere Hawk-Ordner werden ebenfalls entfernt. Die aktuelle Ausgabe bleibt erhalten. Interne `*_logs.csv`-Telemetriedateien werden bei der Bereinigung entfernt.

Die Aufbewahrungsfrist und der Ausgabe-Basisordner sind im Skript festgelegt und nicht über die Settings-Datei änderbar.

## Protokollabfrage und Bereinigung

Die Graph-Abfrage begrenzt Anmeldeereignisse auf den eingestellten Zeitraum und gruppiert sie nach Benutzer, damit nicht für jeden Benutzer erneut alle Ereignisse durchsucht werden. Bei der Bereinigung werden Dateien mit dem Suffix `*_logs.csv` nur innerhalb der `Hawk_*`-Ordner entfernt. Wird dadurch ein älterer Ordner leer, wird auch dieser gelöscht. Der Ordner des aktuellen Laufs bleibt erhalten; gleichnamige Dateien außerhalb der Hawk-Ordner werden nicht entfernt.

Die Zusammenfassung unterscheidet zwischen einer erfolgreichen Abfrage ohne Treffer (`0 Anmeldungen gefunden`) und einer fehlgeschlagenen Graph-Abfrage (`Teilweise abgeschlossen: Entra-Anmeldedaten nicht verfügbar`). Bei einem Graph-Fehler läuft der Postfachexport weiter; der Fehler wird in Konsole und optionaler E-Mail angezeigt.

Erwartete Fälle ohne Exchange-Postfach werden als solche gezählt und nicht in Fehlerprotokolle geschrieben. Bei echten Fehlern liegen `ErrorLog.txt` und `ErrorDetails.txt` zusammen im erkannten Hawk-Laufordner; falls dieser noch nicht existiert, im Basisordner `C:\Skripte\AuditLogs`.

## E-Mail-Zusammenfassung

Der Versand ist standardmäßig ausgeschaltet (`MailSettings.SendMail: false`). Zum Aktivieren setze den Wert auf `true` und trage mindestens SMTP-Host (`Host`), Absender (`Sender`) und Empfänger (`MailTo`) ein. `Port` und `UseSSL` müssen zu deinem SMTP-Server passen. Mit `Auth: true` verwendet das Skript zusätzlich `AuthUser` und `AuthPass`; der SMTP-Server muss diese Anmeldeart erlauben. `MailCC` und `MailBCC` sind optional.

Das Skript versendet eine HTML-Zusammenfassung des Laufs. Das SMTP-Passwort wird unverschlüsselt in der Settings-Datei gespeichert. Beschränke daher den Dateizugriff auf berechtigte Personen und verwende dafür ein geeignetes Konto.

## Geolokalisierung

Öffentliche IP-Adressen werden zur Abfrage an IPinfo übermittelt. Die gelieferten Stadt- und Regionsangaben sind Näherungswerte und keine exakten physischen Standorte. Aktuelle Tarife und Kontingente findest du im [IPinfo-Tarifvergleich](https://support.ipinfo.io/hc/en-us/articles/34121895556242-Legacy-Free-API-vs-IPinfo-Lite).

