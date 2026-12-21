# AnyNasPy

## Universelle NAS-Verwaltung für macOS

AnyNasPy ist eine native macOS-Anwendung zur komfortablen Verwaltung von NAS-Systemen verschiedener Hersteller.

NAS aufwecken, Verbindungen herstellen, SMB-Volumes verwalten, das NAS sicher herunterfahren, zeitgesteuerte Aktionen planen und mehrere Serverprofile verwalten – alles über eine übersichtliche macOS-Oberfläche.

Seit Version 2.3.0 unterstützt AnyNasPy nicht mehr ausschließlich Synology, sondern eine Vielzahl verschiedener NAS-Plattformen. Durch die optionale Eingabe eigener ShutDown Befehle können somit alle NAS Server verwaltet werden.

⸻

✨ Funktionen im Überblick

Bereich	Funktionen

* 🖥️ NAS-Verwaltung	Wake-on-LAN, sicheres Herunterfahren, automatische Erkennung
* 🌍 Hersteller	13 NAS-Plattformen und generisches Linux/macOS/Windows Server
* 💾 Volumes	SMB-Volumes erkennen, mounten und auswerfen
* ⏰ Zeitsteuerung	Automatisches Herunterfahren, Countdown und Coffee-Modus
* ☕ Coffee-Modus	Mac wach halten, ohne NAS oder Mac herunterzufahren
* 👥 Profile	Beliebig viele NAS-Serverprofile
* 🔐 Sicherheit	SSH-Schlüssel, macOS-Schlüsselbund, lokale Kommunikation
* 🔊 Sprachausgabe	17 Sprachen mit passenden macOS-Stimmen
* 🌐 Netzwerk	Bonjour/mDNS, DNS, ARP, Netzwerksuche und manuelle IP
* 🌍 Sprache	17 vollständig unterstützte Benutzeroberflächensprachen
* 🍎 macOS	Native Benutzeroberfläche und macOS-Integration

⸻

📸 Screenshots


<table>
<tr>
<td align="center" valign="top">
<b>Server Offline</b><br>
<img src="screenshots/Server_offline.png" width="400">
</td>
<td align="center" valign="top">
<b>Server Online</b><br>
<img src="screenshots/Server_online_auto.png" width="400">
</td>
</tr>
</table>

---

<details>
<summary><b>📸 weitere Screenshots anzeigen</b></summary>

⸻

<table>
<tr>
<td align="center" valign="top">
<b>Zeitgesteuertes Herunterfahren</b><br>
<img src="screenshots/Zeitsteuerung_Mac_NAS_Kaffee.png" width="400">
</td>
<td align="center" valign="top">
<b>Countdown läuft</b><br>
<img src="screenshots/Server_online_Countdown.png" width="400">
</td>
</tr>
</table>


⸻


<table>
<tr>
<td align="center" valign="top">
<b>Zeitsteuerung: Zielauswahl</b><br>
<img src="screenshots/Zeitsteuerung_Ziel.png" width="400">
</td>
<td align="center" valign="top">
<b>Zeitsteuerung: Caffeinate Optionen</b><br>
<img src="screenshots/Zeitsteuerung_Kaffee.png" width="400">
</td>
</tr>
</table>

⸻


<table>
<tr>
<td align="center" valign="top">
<b>Allgemeine Einstellungen 1</b><br>
<img src="screenshots/Einstellungen_allgemein_1.png" width="400">
</td>
<td align="center" valign="top">
<b>Allgemeine Einstellungen 2</b><br>
<img src="screenshots/Einstellungen_allgemein_2.png" width="400">
</td>
</tr>
</table>

⸻

<table>
<tr>
<td align="center" valign="top">
<b>Laufwerke</b><br>
<img src="screenshots/Einstellungen_Volumes.png" width="400">
</td>
<td align="center" valign="top">
<b>Zeiteinstellungen</b><br>
<img src="screenshots/Einstellungen_Zeit.png" width="400">
</td>
</tr>
</table>

⸻


<table>
<tr>
<td align="center" valign="top">
<b>Serverprofil</b><br>
<img src="screenshots/Einstellungen_Server_Profile.png" width="400">
</td>
<td align="center" valign="top">
<b>Startvorgang NAS</b><br>
<img src="screenshots/Mount_Volume.png" width="400">
</td>
</tr>
</table>


</details>

---

<details>
<summary><strong>🌍 Unterstützte NAS-Systeme</strong></summary>

AnyNasPy erkennt NAS-Systeme automatisch und verwendet nach Möglichkeit herstellerspezifische Befehle.

Unterstützte Hersteller

* Synology
* QNAP
* TrueNAS / FreeNAS
* Unraid
* OpenMediaVault
* Asustor
* Western Digital
* Buffalo
* Thecus
* Generisches Linux
* macOS Server
* Windows Server
* Benutzerdefiniert

Die Herstellererkennung erfolgt über SSH und wertet unter anderem folgende Informationen aus:

* /etc/os-release
* /etc/synoinfo.conf
* /etc/config/uLinux.conf
* uname -a

Bei der Erkennung wird eine Fallback-Kette verwendet. Wenn ein herstellerspezifischer Shutdown-Befehl nicht funktioniert, werden alternative Befehle versucht.

Damit kann AnyNasPy auch mit NAS-Systemen und Servern umgehen, die nicht explizit zu einem der unterstützten Hersteller gehören.

</details>

⸻

<details>
<summary><strong>🚀 NAS-Verwaltung</strong></summary>

Wake-on-LAN

* Wake-on-LAN-Unterstützung
* Automatische Ermittlung der IP-Adresse
* MAC-Adresserkennung per ping und arp
* Mehrere WOL-Methoden als Fallback
* Konfigurierbare Wartezeit nach dem Aufwecken

Herunterfahren

AnyNasPy verwendet je nach erkanntem System geeignete Shutdown-Befehle.

Zusätzlich können eigene Befehle hinterlegt werden:

Befehl1;Befehl2;Befehl3

Die Befehle werden nacheinander als Fallback-Kette ausgeführt.

Dies ermöglicht auch die Unterstützung exotischer oder individuell konfigurierter NAS-Systeme.

Herunterfahren des Mac

Das Herunterfahren des Macs kann optional nach dem erfolgreichen Herunterfahren des NAS erfolgen.

</details>

⸻

<details>
<summary><strong>💾 Volume-Verwaltung</strong></summary>

AnyNasPy erkennt SMB-Volumes abhängig vom verwendeten NAS-System automatisch.

Herstellerspezifische Pfade

Beispiele:

System	Typische Pfade
Synology	/volume1, /volume2, …
QNAP	/share, /share/CACHEDEV1_DATA
TrueNAS	/mnt
Unraid	/mnt/user

Falls die primäre Erkennung nicht erfolgreich ist, wird als Fallback smbclient verwendet.

Funktionen

* Automatische Volume-Erkennung
* Auswahl einzelner Volumes
* SMB-Volumes mounten
* Volumes sicher auswerfen
* Automatisches Mounten nach dem NAS-Start
* Erkennung von bereits vorhandenen Volumes
* Tolerierung spezieller System-Volumes wie home und homes

Die Auswurf-Logik verwendet mehrere Stufen:

diskutil unmount
        ↓
diskutil unmount force
        ↓
umount -f

Dadurch werden auch Situationen berücksichtigt, in denen macOS oder SMB Verbindungen nicht sofort freigibt.

</details>

⸻

<details>
<summary><strong>⏰ Zeitsteuerung & Automatisierung</strong></summary>

Zeitgesteuertes Herunterfahren

Über einen eigenen Dialog kann ein zeitgesteuerter Auftrag eingerichtet werden.

Mögliche Ziele:

* Mac + NAS
* Nur NAS
* Nur Mac
* Nichts herunterfahren

Die Wartezeit kann frei gewählt werden:

1 Minute bis 720 Stunden (30 Tage)

Während des Countdowns wird die verbleibende Zeit im Hauptfenster angezeigt.

Ein laufender Countdown kann durch erneutes Klicken auf den Timer-Button abgebrochen werden.

Echte Timer-Pause

Der automatische Timer kann pausiert und anschließend fortgesetzt werden.

Beim Fortsetzen wird die zuvor verbleibende Zeit verwendet – der Timer beginnt nicht wieder bei null.

Coffee-Modus

Der Coffee-Modus hält den Mac für einen definierten Zeitraum wach, ohne anschließend NAS oder Mac herunterzufahren.

Dabei wird Apples caffeinate verwendet.

Geeignet beispielsweise für:

* Backup-Skripte
* längere Datenübertragungen
* Exporte
* Downloads
* Wartungsarbeiten

Sprachausgabe

Die verbleibende Zeit kann regelmäßig angesagt werden.

Die Sprachausgabe:

* verwendet die zur Sprache passende macOS-Stimme
* spricht Zahlen in der jeweiligen Sprache aus
* entfernt Emojis automatisch
* kann vollständig deaktiviert werden

</details>

⸻

<details>
<summary><strong>👥 Mehrere NAS-Server verwalten</strong></summary>

AnyNasPy unterstützt beliebig viele Serverprofile.

Für jedes NAS können eigene Einstellungen gespeichert werden.

Profilfunktionen

* Neues Profil erstellen
* Profil duplizieren
* Profil umbenennen
* Profil löschen
* Profil aktivieren
* Standardprofil festlegen

Dadurch können beispielsweise NAS-Systeme zu Hause, im Büro oder an verschiedenen Standorten separat verwaltet werden.

</details>

⸻

<details>
<summary><strong>🔐 Sicherheit</strong></summary>

AnyNasPy verwendet SSH zur Kommunikation mit dem NAS.

SSH-Schlüssel

Unterstützt werden:

* SSH-Key-Authentifizierung
* vorhandene SSH-Schlüssel
* Erstellung eines neuen SSH-Schlüssels
* Schlüssel mit Passphrase
* Verwendung von ssh-add

Private Schlüssel verbleiben auf dem Mac.

macOS-Schlüsselbund

Für das Herunterfahren des Macs kann das Administratorpasswort sicher im macOS-Schlüsselbund gespeichert werden.

Das Passwort:

* wird nicht im Klartext in der Konfiguration gespeichert
* verlässt den Mac nicht
* kann jederzeit über die Einstellungen gelöscht bzw. zurückgesetzt werden

Keine Cloud-Abhängigkeit

AnyNasPy benötigt keinen Cloud-Dienst für die Kommunikation mit dem NAS.

Die Kommunikation erfolgt direkt zwischen Mac und NAS.

</details>

⸻

<details>
<summary><strong>🌐 Netzwerkfunktionen</strong></summary>

Für die Erkennung und Verbindung eines NAS stehen mehrere Methoden zur Verfügung:

* Bonjour / mDNS
* DNS-Auflösung
* ARP
* Ping
* Netzwerksuche als Fallback
* manuelle IP-Adresse

Dadurch kann AnyNasPy auch dann eine Verbindung herstellen, wenn eine einzelne Erkennungsmethode nicht funktioniert.

</details>

⸻

<details>
<summary><strong>🌍 Unterstützte Sprachen</strong></summary>

AnyNasPy unterstützt derzeit 17 Sprachen:

* 🇩🇪 Deutsch
* 🇬🇧 Englisch
* 🇸🇦 Arabisch
* 🇨🇿 Tschechisch
* 🇬🇷 Griechisch
* 🇪🇸 Spanisch
* 🇫🇷 Französisch
* 🇮🇹 Italienisch
* 🇳🇱 Niederländisch
* 🇳🇴 Norwegisch
* 🇵🇱 Polnisch
* 🇵🇹 Portugiesisch
* 🇷🇺 Russisch
* 🇫🇮 Finnisch
* 🇸🇪 Schwedisch
* 🇹🇷 Türkisch
* 🇻🇳 Vietnamesisch

Auch Dialoge, Meldungen, Tooltips und Sprachausgabe berücksichtigen die ausgewählte Sprache.

Hinweis: Die Übersetzungen wurden teilweise mit Unterstützung von KI erstellt. Trotz sorgfältiger Prüfung können einzelne sprachliche Ungenauigkeiten oder ungewöhnliche Formulierungen enthalten sein.

</details>

⸻

<details>
<summary><strong>🎨 Benutzeroberfläche</strong></summary>

AnyNasPy verwendet eine native macOS-Oberfläche mit Fokus auf eine übersichtliche Bedienung.

Hauptfenster

* Statusanzeige
* Fortschrittsanzeige
* NAS-Aktionen
* Timer-Anzeige
* Profil-Auswahl
* übersichtliche Aktionsbuttons

Einstellungen

Die Einstellungen sind in verschiedene Bereiche gegliedert:

Bereich	Inhalt
Allgemein	Sprache, NAS-Daten, SSH-Schlüssel
NAS-Hersteller	Hersteller, automatische Erkennung, eigene Shutdown-Befehle
Volumes	SMB-Volumes und automatische Volume-Erkennung
Zeitsteuerung	Timer, Wartezeiten und Mount-Verhalten
Serverprofile	Erstellen, Duplizieren, Umbenennen und Löschen

Die Benutzeroberfläche passt sich auch an kleinere Bildschirme an. Dialoge mit vielen Optionen verfügen über Scrollbereiche, während wichtige Aktionsbuttons sichtbar bleiben.

</details>

⸻

<details>
<summary><strong>⌨️ Tastaturkürzel</strong></summary>

Tastenkombination	Funktion
⌘ E	Einstellungen öffnen
Enter	Bestätigen
Esc	Abbrechen

</details>

⸻

<details>
<summary><strong>⚙️ Systemanforderungen</strong></summary>

Betriebssystem

* macOS
* Apple Silicon oder Intel

NAS

AnyNasPy kann mit verschiedenen NAS-Systemen und Serverplattformen verwendet werden.

Für die vollständige Funktionalität werden je nach verwendetem System benötigt:

* SSH-Zugriff
* SMB-Dateifreigabe für Volume-Verwaltung
* Wake-on-LAN für das Aufwecken des NAS

Die tatsächlich benötigten Voraussetzungen hängen vom verwendeten NAS-Hersteller und den gewünschten Funktionen ab.

</details>

⸻

<details>
<summary><strong>📦 Installation</strong></summary>

1. Die aktuelle Version aus den GitHub Releases herunterladen.
2. Das Archiv entpacken.
3. AnyNasPy.app in den Ordner Programme verschieben.
4. Anwendung starten. (Gatekeeper Info befolgen)
5. Ein NAS-Profil konfigurieren.
6. SSH-Zugriff und gewünschte Optionen einrichten.

Weitere Informationen zur jeweiligen Version befinden sich in den Release Notes.

</details>

⸻

<details>
<summary><strong>🔒 macOS Gatekeeper</strong></summary>

AnyNasPy ist derzeit nicht mit einem Apple-Developer-Zertifikat signiert.

Beim ersten Start kann macOS deshalb die Ausführung blockieren.

App über die Systemeinstellungen freigeben

1. AnyNasPy einmal starten.
2. Die Warnmeldung schließen.
3. Systemeinstellungen → Datenschutz & Sicherheit öffnen.
4. Nach unten scrollen.
5. Die Meldung über die blockierte Anwendung suchen.
6. „Dennoch öffnen“ auswählen.
7. Die Sicherheitsabfrage bestätigen.

Alternativ: Quarantäne-Attribut entfernen

Über das Terminal:

xattr -d com.apple.quarantine '/Users/username/Downloads/AnyNasPy.app'

Den Pfad gegebenenfalls an den tatsächlichen Speicherort der Anwendung anpassen.

</details>

⸻

<details>
<summary><strong>🛠️ Fehlerbehebung</strong></summary>


## NAS wird nicht gefunden

* IP-Adresse über die Suchfunktion ermitteln.
* Prüfen, ob das NAS eingeschaltet ist.
* Netzwerkverbindung überprüfen.
* DNS-/Bonjour-Erkennung prüfen.
* IP-Adresse gegebenenfalls manuell eintragen.

---

## Wake-on-LAN funktioniert nicht

* MAC-Adresse überprüfen.
* Wake-on-LAN am NAS aktivieren.
* Prüfen, ob das NAS Wake-on-LAN unterstützt.
* Netzwerkverbindung überprüfen.

AnyNasPy verwendet mehrere Methoden für Wake-on-LAN und kann dadurch unterschiedliche Netzwerkkonfigurationen berücksichtigen.

---

## Volume kann nicht gemountet werden

* Prüfen, ob das NAS erreichbar ist.
* SMB-Dienst überprüfen.
* Namen des Volumes kontrollieren.
* Mount-Wiederholungen in den Einstellungen erhöhen.
* Prüfen, ob das Volume bereits gemountet ist.

---

## SSH-Verbindung funktioniert nicht

Prüfen:

ssh-add ~/.ssh/id_rsa

Alternativ kann über den SSH-Schlüssel-Assistenten ein eigener Schlüssel erstellt werden.

Der öffentliche Schlüssel muss auf dem NAS hinterlegt sein.

Shutdown funktioniert nicht

Je nach NAS-System kann ein entsprechender Benutzer bzw. eine entsprechende Berechtigung erforderlich sein.

Bei Synology kann beispielsweise eine NOPASSWD-Regel für die entsprechenden Shutdown-Befehle notwendig sein.

</details>

⸻

<details>
<summary><strong>📁 Konfigurations- und Logdateien</strong></summary>

Die Konfigurationsdateien befinden sich unter:

~/Library/Application Support/AnyNasPy/

Typische Dateien

AnyNasPy/

├── synaspy_config.json

├── server_profiles.json

└── Logs/

    ├── AnyNasPy.log
    
    ├── AnyNasPy.log.1
    
    ├── AnyNasPy.log.2
    
    └── ...

Die Logdateien werden automatisch rotiert.

Die Anwendung verwendet sowohl zeit- als auch größenbasierte Mechanismen, um die Anzahl und Größe der Logdateien zu begrenzen.

</details>

⸻

<details>
<summary><strong>🏗️ Projektstruktur</strong></summary>

Die Anwendung basiert auf Python und PyQt.

Beispielhafte Projektstruktur

AnyNasPy/

├── AnyNasPy.py             # Hauptanwendung

├── requirements.txt        # Python-Abhängigkeiten

├── README.md               # Projektdokumentation

├── LICENSE                 # MIT-Lizenz

├── BinhDiez.png            # Anwendungslogo

├── AnyNasPy.png            # Anwendungssymbol

└── .gitignore              # Git-Ausschlüsse

Zentrale Komponenten

* LanguageManager – Verwaltung der 17 unterstützten Sprachen
* ServerProfile – Daten eines NAS-Serverprofils
* ServerProfileManager – Verwaltung und Speicherung der Serverprofile
* Config – Zentrale Konfiguration
* AnyNasPy – Hauptfenster und Kernlogik
* ConfigDialog – Einstellungsdialog
* InfoDialog – Informationen, Lizenz und Update-Prüfung
* AppLogger – Protokollierung und Log-Rotation

</details>

---

🔄 Versionsverlauf

Version 2.4.1
* Lizenzen anzeigen Button im Infodialog


Version 2.4.0 
* PyQt5 --> PySide6


<details>
<summary><strong>AnyNasPy 2.3.0 – Universelle NAS-Unterstützung</strong></summary>

🌍 Universelle NAS-Unterstützung

Version 2.3.0 erweitert AnyNasPy von einer primär auf Synology ausgerichteten Anwendung zu einer universellen NAS-Verwaltungslösung.

Unterstützt werden jetzt:

* Synology
* QNAP
* TrueNAS / FreeNAS
* Unraid
* OpenMediaVault
* Asustor
* Western Digital
* Buffalo
* Thecus
* generisches Linux
* macOS Server
* Windows Server
* Benutzerdefinierte Systeme

🔧 Automatische Herstellererkennung

* Neuer Button „Auto-erkennen“
* SSH-basierte Erkennung
* Auswertung verschiedener Systemdateien
* Erkennung über uname -a
* Mustervergleich zur Herstellerbestimmung
* Rückfrage bei abweichender erkannter Konfiguration

📴 Herstellerabhängige Shutdown-Befehle

* Herstellerabhängige Befehle
* Automatische Fallback-Kette
* Benutzerdefinierte Befehle
* Mehrere eigene Befehle mit Semikolon möglich
* Hilfedialog mit typischen Befehlen

💾 Verbesserte Volume-Erkennung

Herstellerspezifische Pfade werden bevorzugt verwendet.

Zusätzlicher Fallback über smbclient.

Während der Erkennung werden verständliche Statusinformationen angezeigt:

* „Suche Volumes …“
* „X Volumes gefunden“
* „Keine Volumes gefunden“

🔍 MAC-Adresserkennung

Über einen neuen Button kann die MAC-Adresse automatisch über ping und arp ermittelt werden.

🛠️ Diagnose und Logging

Verbesserte Fehlermeldungen und detailliertere Logs, unter anderem für:

* nicht erreichbare NAS-Systeme
* nicht akzeptierte SSH-Schlüssel
* fehlende SSH-Schlüssel
* Probleme mit SSH-Schlüsseln mit Passphrase

💿 Verbesserte Auswurf-Logik

Der Auswurf erfolgt jetzt in mehreren Stufen:

diskutil unmount
        ↓
diskutil unmount force
        ↓
umount -f

Zusätzlich werden automatisch gemountete System-Volumes wie home und homes berücksichtigt.

🐛 Behobene Fehler

* ~ in SSH-Key-Pfaden wurde nicht korrekt expandiert.
* Bestimmte Zeichen in SSH-Befehlen konnten als Shell-Kommentare interpretiert werden.
* Fehlende NAS-Volumes konnten die Erkennung blockieren.
* Beim Duplizieren von Profilen gingen einzelne NAS-Einstellungen verloren.
* Persönliche Standard-Volume-Namen wurden entfernt.
* Der bisherige Hilfe-Button wurde durch die automatische Herstellererkennung ersetzt.

</details>

⸻

<details>
<summary><strong>SyNasPy 2.2.0 – Zeitsteuerung & Coffee-Modus</strong></summary>

⏰ Zeitgesteuertes Herunterfahren

* Neuer Timer für geplante Aktionen
* Zielauswahl:
    * Mac + NAS
    * Nur NAS
    * Nur Mac
    * Nichts herunterfahren
* Wartezeit von 1 Minute bis 720 Stunden
* Countdown im Hauptfenster
* Timer kann abgebrochen werden
* Stündliche Sprachausgabe der verbleibenden Zeit

☕ Coffee-Modus

Der Mac kann für eine definierte Zeit wach gehalten werden.

Dafür wird caffeinate verwendet.

⏸ Auto-Timer pausieren

Der automatische Timer kann pausiert und später exakt an der gespeicherten Position fortgesetzt werden.

🔐 Mac-Shutdown ohne Terminal-Konfiguration

Zwei Möglichkeiten stehen zur Verfügung:

1. NOPASSWD-sudoers-Regel
2. macOS-Schlüsselbund

Das Administratorpasswort wird verschlüsselt im Schlüsselbund gespeichert.

🌍 Verbesserte Sprachausgabe

* 17 Sprachen
* passende macOS-Stimmen
* lokalisierte Aussprache von Zahlen
* automatische Entfernung von Emojis
* abschaltbare Sprachausgabe

🛡️ Schutz vor versehentlichem Herunterfahren

Bei einem aktiven Timer wird vor manuellen Shutdown-Aktionen gewarnt.

🛠️ Verbesserte Stabilität

* Robusterer Exception-Handler
* Stacktrace im Terminal
* Crash-Datei als Fallback
* atexit-Handler
* SIGTERM-Behandlung
* sauberes Beenden von caffeinate
* keine zurückbleibenden Zombie-Prozesse

🎨 Verbesserte Benutzeroberfläche

* Dynamische Fensterhöhe
* zweizeilige Statusanzeige
* einheitliche Button-Größen
* Scrollbereich für kleine Bildschirme
* fixierte Dialogbuttons
* verbesserte Icons
* Vorschau für geplante Aktionen
* übersichtlichere Einstellungen

🌐 Übersetzungen

17 vollständig gepflegte Sprachen mit:

* lokalisierten Dialogen
* lokalisierten Ja/Nein-Schaltflächen
* verbessertem Fallback auf Englisch
* dynamischer Aktualisierung von Tooltips

🐛 Behobene Fehler

Unter anderem:

* Kollision zwischen Auto-Timer und aktivem Zeitgeber
* falsche Anzeige bei Coffee-Timern
* falsche Sprachausgabe
* fehlerhafte Pause-/Play-Funktion
* fehlerhafte Eject-Warnungen
* lokalisierte Startup-Dialoge
* unterschiedliche Zielwerte für den Coffee-Modus

</details>

⸻

<details>
<summary><strong>SyNasPy 2.0.0</strong></summary>

* Unterstützung mehrerer NAS-Serverprofile
* 17 Sprachen
* Profilverwaltung
* SSH-Schlüssel-Assistent
* konfigurierbare Shutdown-Verzögerung
* integrierte Update-Prüfung
* verbesserte Shutdown-Logik
* Entfernung der alten boQuitNASapp.txt-Lösung
* verbesserte Fortschrittsanzeige

</details>

⸻

<details>
<summary><strong>SyNasPy 1.0.0 – Legacy</strong></summary>

* Verwaltung eines einzelnen NAS
* Wake-on-LAN
* NAS-Herunterfahren
* SMB-Volume-Verwaltung
* grundlegender Einstellungsdialog

</details>

⸻

🔄 Namensänderung: SyNasPy → AnyNasPy

Ab Version 2.3.0 wurde der Funktionsumfang von SyNasPy grundlegend erweitert.

Die Anwendung ist nicht mehr ausschließlich auf Synology NAS-Systeme ausgerichtet.

Aus diesem Grund wird das Projekt unter dem neuen Namen AnyNasPy weitergeführt.

Die bisherige Versionshistorie bleibt Bestandteil des Projekts.

⸻

🤝 Mitwirken

Beiträge, Fehlerberichte, Verbesserungsvorschläge und Pull Requests sind willkommen.

Wenn du einen Fehler findest oder eine Idee für eine neue Funktion hast, erstelle bitte ein Issue im GitHub-Repository.

⸻

## Lizenz

Dieses Projekt steht unter der **MIT-Lizenz** — siehe [LICENSE](LICENSE).

Es verwendet Drittanbieter-Bibliotheken, insbesondere **PySide6 / Qt 6**
unter der **LGPLv3**. Vollständige Quellenangaben und Lizenzhinweise
finden sich in [THIRD_PARTY.md](THIRD_PARTY.md).

| Komponente | Lizenz |
|------------|--------|
| AnyNasPy (eigener Code) | MIT |
| PySide6 / Qt 6 / shiboken6 | LGPLv3 |
| Python | PSF-2.0 |

⸻


<details>
<summary>🙏 Danksagung</summary>

## 🙏 Danksagungen

AnyNasPy wäre nicht möglich ohne die großartige Arbeit vieler Menschen und
Projekte. Ein herzliches Dankeschön an alle, die — bewusst oder unbewusst —
dazu beigetragen haben.

### 🧩 Open-Source-Projekte

Ohne diese Projekte gäbe es AnyNasPy nicht:

- **Qt / PySide6** — Die Qt-Bibliotheken bilden das Rückgrat der gesamten
  Oberfläche. Besonderer Dank an **The Qt Company** und die
  **Qt for Python**-Community, die PySide6 unter LGPLv3 verfügbar machen
  und damit eine MIT-kompatible Lizenzierung ermöglichen.
- **PyInstaller** — Macht aus einem Python-Skript eine echte macOS-App.
  Danke an das PyInstaller-Team für jahrelange Arbeit an diesem
  unverzichtbaren Werkzeug — und für die *PyInstaller Exception*, die
  die MIT-Lizenzierung gefrorener Anwendungen überhaupt erst möglich macht.
- **Python** — Die Sprache, in der AnyNasPy geschrieben ist. Danke an
  **Guido van Rossum**, die **Python Software Foundation** und die
  gesamte Python-Community.
- **pyinstaller-hooks-contrib** — Die Hooks, ohne die PySide6-Projekte
  nicht reibungslos bauen würden.

### 🌐 NAS-Communities

Die hersteller-spezifischen Befehle in AnyNasPy sind **kollektives Wissen**:

- **Synology-Community** — Foren, Wikis und Blog-Beiträge, die
  dokumentieren, wie man DSM-Systeme per SSH steuert, herunterfährt und
  Volumes verwaltet. Ohne diese Schwarmintelligenz wäre die
  Auto-Erkennung nicht möglich gewesen.
- **QNAP-, TrueNAS-, Unraid-Community** — Jede dieser Communities hat in
  unzähligen Beiträgen dokumentiert, wie ihre Systeme herunterzufahren
  sind. Die Shutdown-Befehlsketten in AnyNasPy basieren auf diesem
  kollektiven Wissen.
- **OpenMediaVault, Asustor, Thecus, Buffalo, Western Digital** — Für
  Informationen zu Volume-Pfaden und Systembefehlen, die sonst nirgends
  dokumentiert wären.

### 🍎 macOS-Entwickler-Community

- **Apple Developer Documentation** — Für die umfassende Dokumentation
  zu AppleScript, `diskutil`, `osascript`, `say`, `caffeinate` und
  anderen macOS-Werkzeugen.
- **Stack Overflow** — Für unzählige Fragen und Antworten zu
  AppleScript-Fallstricken, `security`-Keychain-Zugriff, SMB-Mounts
  und den Tücken von `mount volume`.
- **macOS-Scripting-Community** — Blog-Beiträge und Foren-Antworten, die
  geholfen haben, die Eigenheiten von `osascript` und dem Finder zu
  verstehen.

### 🎨 Design & Oberfläche

- **Die dunkle-Theme-Community** — Das UI-Design orientiert sich an
  modernen dunklen Oberflächen. Danke an alle Designer:innen, die
  öffentlich Farbpaletten, Layouts und Kontraste teilen.
- **Unicode-Emoji-Konsortium** — Die Emojis sind essenzieller Bestandteil
  der intuitiven Benutzerführung.

### 🌍 Übersetzungs-Community

AnyNasPy unterstützt **17 Sprachen**. Jede einzelne davon wurde sorgfältig
gepflegt. Danke an alle, die durch Korrekturen, Vorschläge oder eigene
Übersetzungen dazu beigetragen haben.

### 🧪 Beta-Tester und Feedback-Geber

Falls du zu den ersten Nutzern gehörst, die AnyNasPy getestet und Feedback
gegeben haben: **Danke!** Jeder Bug-Report, jede Rückmeldung zu
Fehlermeldungen, Übersetzungen oder Bedienung hat die App besser gemacht.

### 🤖 KI-Assistenz

Die Migration von **PyQt5 (GPL)** zu **PySide6 (LGPL, MIT-kompatibel)**
sowie diverse Refactorings wurden mit Unterstützung von
KI-Assistenten durchgeführt. 
Die Übersetzung der Wörterbücher in 17 Sprachen wurde vollständig von einer KI übernommen.

*Offenheit über den Entstehungskontext ist uns wichtig — KI-Assistenz
ist ein Werkzeug wie jeder Compiler, und sie hilft, qualitativ bessere
Software schneller zu entwickeln.*

### 👨‍👩‍👧 Persönlich

- **Meine Frau** — Für Geduld und Unterstützung, wenn mal wieder
  stundenlang am Schreibtisch gesessen wurde.


---

## 💝 Wie du helfen kannst

AnyNasPy ist ein Hobby-Projekt, das davon lebt, dass Menschen es nutzen
und verbessern. Wenn du danken möchtest, gibt es viele Wege — und jeder
davon hilft wirklich:

| Weg | Wirkung |
|-----|---------|
| ⭐ **Stern auf GitHub** | Motivation — mehr als du denkst |
| 🐛 **Fehler melden** (Issue) | Jede Meldung macht die App besser |
| 💡 **Feature vorschlagen** | Auch wenn nicht jedes umgesetzt werden kann |
| 🌍 **Übersetzungen verbessern** | 17 Sprachen brauchen ständige Pflege |
| 📝 **Projekt teilen** | In Foren, Blogs oder an Freunde |
| 🤝 **Pull Request** | Code, Doku — oder einfach Tippfehler-Korrekturen |

**Danke, dass du AnyNasPy benutzt. 🙏**


</details>


⸻

❤️ AnyNasPy

AnyNasPy macht die Verwaltung von NAS-Systemen unter macOS einfach, sicher und komfortabel.

Von Synology bis QNAP, TrueNAS, Unraid und weiteren Systemen – mit automatischer Erkennung, SMB-Management, Zeitsteuerung und mehreren Serverprofilen.

---

<details>
<summary>🖥️ Download-Informationen</summary>

Download-Versionen

Suffix	Betriebssystem
_macOS_arm64	Apple Silicon (M1–M4)
_macOS_x86_64	Intel-Macs

7z-Archive entpacken

Betriebssystem	Empfohlene App
macOS	Keka – https://www.keka.io/
Windows	7-Zip – https://www.7-zip.org/

</details>

---

<details>
<summary>🔑 7z Password</summary>

**BinhDiez**

</details>
