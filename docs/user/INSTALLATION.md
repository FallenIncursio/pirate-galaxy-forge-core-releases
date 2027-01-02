# Installation und Updates

[Übersicht und Download](../../README.md) · [Diagnose](DIAGNOSE.md) · [Bedienung](HILFE.md)

**Pirate Galaxy Forge Core 0.2.0-alpha.53 · Spielversion 1002133**

## Installieren

Voraussetzungen: Windows 10/11 x64, .NET Framework 4.8 und Internetzugang.
Die passende Java-Laufzeit lädt der Starter selbst.

1. Den [Windows-Installer](https://github.com/FallenIncursio/pirate-galaxy-forge-core-releases/releases/download/v0.2.0-alpha.53/PirateGalaxyForgeCore-0.2.0-alpha.53-Setup.exe) herunterladen und ausführen.
2. Forge über die angelegte Verknüpfung starten. Der vorgeschlagene Installationsort genügt.
3. Der Starter lädt die geprüfte Spielbasis, Laufzeit und Forge-Dateien. Anschließend im Spiel anmelden.

D3D11 ist Standard; D3D9 bleibt in den Startereinstellungen auswählbar. Die automatische
Auswahl kann bei einem erkannten D3D11-Startfehler einmal D3D9 versuchen. Vorhandene
manuelle Einstellungen werden erhalten. Die Originalinstallation wird nicht überschrieben.

## Vorhandene Installation aktualisieren

Forge prüft beim Start den Updatekanal seiner Edition. Download, RSA-Signatur,
Edition, Produkt, Sequenz, Dateigröße und Prüfsummen werden vor der Aktivierung geprüft.
Passende vorhandene Laufzeit- und Ressourcendateien können geprüft übernommen werden.
Der Starter zeigt den aktuellen Schritt, Datenmenge und Geschwindigkeit.

Bei einer vorhandenen, vollständig geprüften und kompatiblen Installation ist
**Update später – vorhandene Version starten** möglich. Eine alte oder beschädigte
Spielbasis wird dadurch nicht freigegeben. Falls ein alter Starter nicht aktualisiert,
das aktuelle Setup über dieselbe Edition installieren.

Nach zwei Spielabbrüchen vor der Anmeldung oder beim Setup mit vorhandener
Installation öffnet sich die Versionswahl. Du kannst sie auch beim Start mit
gedrückter Umschalttaste öffnen. **Nach Updates suchen und starten** prüft
den Kanal und installiert ein verfügbares Update. **Liste aktualisieren** zeigt
das geprüfte Angebot und die Vorgänger an. Ohne neues Update nach zwei Abbrüchen
entscheidest du selbst, ob du die installierte Version einmal oder einen
freigegebenen Vorgänger startest.

## Profile und Editionen

Der bisherige Forge wird als Enhanced fortgeführt. Innerhalb der Edition bleiben
Profile, Qualität, Komfort, Rendererwahl, eigene Sounds und bewusst gespeicherte
geschützte Anmeldungen erhalten. Maßgeblich ist das zuletzt verwendete Rendererprofil.
Gelöschte Einstellungen und Anmeldungen werden nicht aus älteren Kopien zurückgeholt.

| Edition | Lokaler Datenordner | Starter |
| --- | --- | --- |
| Core | `%LOCALAPPDATA%\PirateGalaxyForgeCore` | `PirateGalaxyForgeCore.exe` |
| Enhanced | `%LOCALAPPDATA%\PirateGalaxyForge` | `PirateGalaxyForge.exe` |

Core und Enhanced können nebeneinander installiert bleiben. Core übernimmt keine
Enhanced-Profile oder Anmeldungen automatisch. Der feste Spielprozesspfad erhält
die Windows-Mixerzuordnung über Updates hinweg.

## Reparieren oder deinstallieren

**Installation reparieren** ist über Startereinstellungen, Startmenü oder Fehlerdialog
erreichbar. Die signierte aktuelle Version wird neu vorbereitet; Profile und geschützte
Anmeldungen bleiben erhalten. Für die Vorbereitung wird zusätzlicher freier Speicher benötigt.

Bei einem unterbrochenen Update zunächst **Update erneut versuchen** oder
**Diagnose öffnen** verwenden. Cachedateien und Profile müssen nicht auf Verdacht gelöscht werden.
Ein unerwartetes Spielende ist kein automatischer Versionswechsel.

Die Deinstallation entfernt Starter und Verknüpfungen. Der Datenordner mit den
lokalen Spielkopien, Profilen und Startversuchen bleibt erhalten. Deshalb kann
die Versionswahl nach einer Neuinstallation wieder erscheinen. Ein geprüfter
Rollback bewahrt den jüngsten Profilstand und die
höchste bereits gesehene Updatesequenz.

## Prüfsummen und Plattformen

[Release und Prüfsummen](https://github.com/FallenIncursio/pirate-galaxy-forge-core-releases/releases/tag/v0.2.0-alpha.53) · [Bibliotheksquellen](../sources/QUELLEN.md)

Die RSA-Signatur des Update-Manifests ist verpflichtend. Die zusätzliche
Windows-Signatur (Authenticode) hängt vom Build ab. Unter **Eigenschaften →
Digitale Signaturen** lässt sich eine vorhandene Signatur prüfen.

Bei einer Defender-Meldung den Schutz eingeschaltet lassen und den Fundnamen
notieren. Dateiname und SHA-256 mit dem zugehörigen Release abgleichen. Abweichende Dateien nicht ausführen.
Bei einem vermuteten Fehlalarm die unveränderte öffentliche Datei mit Fundname,
Release-Link und Prüfsumme über [Microsoft Security Intelligence (WDSI)](https://www.microsoft.com/en-us/wdsi/filesubmission)
zur Prüfung einreichen. Keine Profile, Protokolle oder Zugangsdaten beifügen.

Für lokale Builds ist Authenticode ohne konfigurierte Identität aus. Vor dem Build
`PGF_SIGNTOOL` (absoluter Pfad zu [SignTool](https://learn.microsoft.com/windows/win32/seccrypto/signtool))
und `PGF_SIGN_TIMESTAMP` (RFC-3161-URL) setzen. Für OV/EV im Benutzer-Zertifikatspeicher
`PGF_SIGN_CERT_SHA1` als Fingerabdruck zur Zertifikatauswahl verwenden. Für Azure
Artifact Signing stattdessen `PGF_SIGN_DLIB` und `PGF_SIGN_METADATA` als absolute
lokale Pfade setzen. Beide Signatur-Digests verwenden SHA-256. Die Konfiguration
bleibt lokal. Zeitstempel ändern die Bytes. Über `PGF_SIGN_REUSE` kann eine lokale
JSON-Datei pro unsigniertem SHA-256 den `path` und `sha256` der bereits signierten
Datei festlegen. Signatur und Dateiinhalt werden erneut geprüft.

Enhanced bietet eine Apple-Silicon-Alpha mit separatem CrossOver. [Mac-Einrichtung](https://github.com/FallenIncursio/pirate-galaxy-forge-releases/blob/main/docs/user/MAC.md).

Historische Wine-Vorschauen gehören zum [Archiv](../archive/README.md); ihre Tests
sind keine aktuelle Linux-Freigabe.
