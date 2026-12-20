
# Drittanbieter-Komponenten und Quellenangaben

**AnyNasPy** — Universal NAS Management Tool

Dieses Dokument listet alle Drittanbieter-Bibliotheken, Werkzeuge und
Ressourcen auf, die in AnyNasPy verwendet werden, sowie deren Lizenzen
und Quellenangaben.

Stand: **Version 2.4.0 (PySide6-Edition)**

---

## Inhaltsverzeichnis

1. [Laufzeit-Abhängigkeiten (in der App enthalten)](#1-laufzeit-abhängigkeiten-in-der-app-enthalten)
2. [Build-Time-Abhängigkeiten (nur zum Bauen)](#2-build-time-abhängigkeiten-nur-zum-bauen)
3. [Vom Betriebssystem bereitgestellte Werkzeuge](#3-vom-betriebssystem-bereitgestellte-werkzeuge)
4. [Ressourcen und Grafiken](#4-ressourcen-und-grafiken)
5. [Lizenz-Kompatibilität](#5-lizenz-kompatibilität)
6. [LGPLv3-Konformität (PySide6 / Qt6)](#6-lgplv3-konformität-pyside6--qt6)

---

## 1. Laufzeit-Abhängigkeiten (in der App enthalten)

Diese Bibliotheken sind **direkt in der gebauten `.app`** enthalten und
werden zur Laufzeit benötigt.

### 1.1 PySide6

- **Version:** ≥ 6.5 (empfohlen: aktuellste stabile Version)
- **Zweck:** Qt-6-Bindings für Python — stellt die gesamte GUI (Fenster,
  Dialoge, Widgets) bereit.
- **Lizenz:** GNU Lesser General Public License v3 (LGPLv3)
- **Copyright:** © The Qt Company Ltd.
- **Quelle:** https://pypi.org/project/PySide6/
- **Projektseite:** https://doc.qt.io/qtforpython/
- **Lizenztext:** https://www.gnu.org/licenses/lgpl-3.0.html

### 1.2 Qt 6 (Qt-Bibliotheken)

- **Version:** ≥ 6.5
- **Zweck:** C++-Framework, auf dem PySide6 aufsetzt (Gui, Widgets, Core).
- **Lizenz:** GNU Lesser General Public License v3 (LGPLv3)
- **Copyright:** © The Qt Company Ltd.
- **Quelle:** https://www.qt.io/
- **Lizenztext:** https://www.gnu.org/licenses/lgpl-3.0.html

### 1.3 shiboken6

- **Version:** ≥ 6.5 (muss zur PySide6-Version passen)
- **Zweck:** Binding-Generator zwischen Python und Qt-C++ — wird von
  PySide6 intern genutzt.
- **Lizenz:** GNU Lesser General Public License v3 (LGPLv3)
- **Copyright:** © The Qt Company Ltd.
- **Quelle:** https://pypi.org/project/shiboken6/
- **Lizenztext:** https://www.gnu.org/licenses/lgpl-3.0.html

### 1.4 Python-Interpreter (eingebettet)

- **Version:** ≥ 3.8 (getestet mit 3.12)
- **Zweck:** Laufzeitumgebung für die App.
- **Lizenz:** Python Software Foundation License (PSF-2.0)
- **Copyright:** © Python Software Foundation
- **Quelle:** https://www.python.org/
- **Lizenztext:** https://docs.python.org/3/license.html

**Verwendete Module aus der Python-Standardbibliothek** (alle unter PSF-Lizenz):

`atexit`, `datetime`, `getpass`, `json`, `os`, `pathlib`, `platform`,
`re`, `shutil`, `signal`, `socket`, `struct`, `subprocess`, `sys`,
`textwrap`, `threading`, `time`, `traceback`, `urllib.request`, `uuid`

---

## 2. Build-Time-Abhängigkeiten (nur zum Bauen)

Diese Werkzeuge werden **nur zum Erstellen** der `.app` verwendet. Sie
sind **nicht direkt als Python-Pakete in der `.app`** enthalten, aber
ihre Bootloader-Komponenten sind Bestandteil der App.

### 2.1 PyInstaller

- **Version:** ≥ 6.0
- **Zweck:** Erzeugt aus dem Python-Skript eine eigenständige macOS-App.
- **Lizenz:** GNU General Public License v2 **mit einer Sonderausnahme**
  („PyInstaller Exception"), die es erlaubt, gefrorene Anwendungen unter
  einer beliebigen Lizenz zu verbreiten.
- **Copyright:** © 2010–2026 PyInstaller Development Team
- **Quelle:** https://pypi.org/project/pyinstaller/
- **Projektseite:** https://pyinstaller.org/
- **Lizenztext:** https://github.com/pyinstaller/pyinstaller/blob/develop/COPYING.txt

> **Wichtig:** Der PyInstaller-Bootloader ist in der `.app` enthalten,
> unterliegt aber der **PyInstaller Exception**. Diese stellt klar, dass
> die resultierende gefrorene Anwendung **nicht** unter die GPL fällt.
> AnyNasPy bleibt daher unter der MIT-Lizenz verbreitbar.

### 2.2 pyinstaller-hooks-contrib

- **Version:** ≥ 2024.0
- **Zweck:** Offizielle Sammlung von PyInstaller-Hooks (u. a. für
  PySide6).
- **Lizenz:** Apache License 2.0
- **Copyright:** © PyInstaller Development Team
- **Quelle:** https://pypi.org/project/pyinstaller-hooks-contrib/
- **Lizenztext:** https://www.apache.org/licenses/LICENSE-2.0

---

## 3. Vom Betriebssystem bereitgestellte Werkzeuge

AnyNasPy nutzt verschiedene **macOS-Systemwerkzeuge**, die vom
Betriebssystem bereitgestellt werden. Sie sind **nicht Teil** der
AnyNasPy-Distribution und unterliegen der macOS-Software-Lizenz
(Apple EULA).

Diese Werkzeuge werden zur Laufzeit aufgerufen, aber **nicht
weitergegeben**:

| Werkzeug | Verwendung |
|----------|------------|
| `say` | Sprachausgabe (Text-to-Speech) |
| `osascript` | AppleScript für Finder-Auswurf und SMB-Mount |
| `diskutil` | Auswerfen von Volumes (Stufe 1 & 2) |
| `umount` | Auswerfen von Volumes (Stufe 3, Fallback) |
| `mount` | Prüfen, welche Volumes gemountet sind |
| `ping` | Prüfen, ob NAS erreichbar ist |
| `nc` (netcat) | Prüfen, ob SMB-Port 445 offen ist |
| `arp` | MAC-Adresse des NAS ermitteln |
| `dig`, `dns-sd`, `host` | DNS- und Bonjour-Auflösung |
| `ssh`, `ssh-add`, `ssh-keygen` | SSH-Verbindung zum NAS, Key-Verwaltung |
| `security` | Zugriff auf den macOS-Schlüsselbund |
| `caffeinate` | System wach halten |
| `sudo` | Privilegierte Befehle (Shutdown) |
| `pkill` | Beenden hängender `say`/`osascript`-Prozesse |
| `sips`, `iconutil` | Icon-Erzeugung (nur beim Build) |
| `open` | Öffnen von Ordnern im Finder |
| `defaults` | Lesen der Info.plist (nur Build-Verifikation) |

**Hinweis:** Diese Werkzeuge sind integraler Bestandteil von macOS
und für den bestimmungsgemäßen Gebrauch der App erforderlich. Sie
werden von AnyNasPy **nicht modifiziert, weitergegeben oder
weiterlizenziert**.

---

## 4. Ressourcen und Grafiken

### 4.1 Logos und Icons

| Datei | Beschreibung | Lizenz / Quelle |
|-------|--------------|-----------------|
| `BinhDiez.png` | Entwickler-Logo | © 2026 BinhDiez — MIT (siehe LICENSE) |
| `AnyNasPy.png` | App-Icon (Quelle für `.icns`) | © 2026 BinhDiez — MIT (siehe LICENSE) |
| `AnyNasPy.icns` | macOS-Bundle-Icon | generiert aus `AnyNasPy.png` |

Alle Grafiken wurden vom Projekt-Autor erstellt oder stehen unter der
MIT-Lizenz dieses Projekts.

### 4.2 Sprachausgabe-Stimmen

Die von AnyNasPy verwendeten TTS-Stimmen (z. B. „Anna", „Samantha",
„Monica") sind **Bestandteil von macOS** und werden nicht mit der App
ausgeliefert. Ihre Nutzung unterliegt der Apple-EULA.

### 4.3 Emoji-Zeichen

Die in der GUI verwendeten Emojis sind Teil des **Unicode-Zeichensatzes**
und werden je nach System-Schriftart (auf macOS: „Apple Color Emoji")
gerendert. Unicode-Daten stehen unter der
[Unicode License](https://www.unicode.org/license.txt).

---

## 5. Lizenz-Kompatibilität

AnyNasPy wird unter der **MIT-Lizenz** verbreitet (siehe `LICENSE`).

Die Kombination mit den oben genannten Drittanbieter-Bibliotheken ist
**lizenzrechtlich zulässig**:

| Komponente | Lizenz | MIT-kompatibel? |
|------------|--------|-----------------|
| PySide6 | LGPLv3 | ✅ Ja (dynamisches Linking) |
| Qt 6 | LGPLv3 | ✅ Ja (dynamisches Linking) |
| shiboken6 | LGPLv3 | ✅ Ja (dynamisches Linking) |
| Python | PSF-2.0 | ✅ Ja (permissiv) |
| PyInstaller | GPLv2 + Exception | ✅ Ja (Exception erlaubt beliebige Lizenz) |
| pyinstaller-hooks-contrib | Apache-2.0 | ✅ Ja (permissiv) |

> **Hinweis zu LGPLv3:** PySide6, Qt6 und shiboken6 werden als
> **dynamisch gelinkte Bibliotheken** eingebunden. Bei Python-Anwendungen
> ist das immer der Fall — auch in der gefrorenen `.app` liegen die
> Bibliotheken als separate `.dylib`/`.so`-Dateien vor und werden zur
> Laufzeit geladen. Damit sind die LGPLv3-Anforderungen erfüllt, und
> die übergeordnete MIT-Lizenz bleibt gültig.

---

## 6. LGPLv3-Konformität (PySide6 / Qt6)

Da PySide6, Qt6 und shiboken6 unter der **LGPLv3** stehen, gelten
folgende Verpflichtungen, die AnyNasPy erfüllt:

### 6.1 Dynamisches Linking

Die LGPL-Bibliotheken werden **nicht statisch** in AnyNasPy einkompiliert,
sondern als separate dynamische Bibliotheken (`*.dylib` auf macOS)
innerhalb der `.app` mitgeliefert und zur Laufzeit geladen. Dies ist die
Voraussetzung für die MIT-Kompatibilität.

### 6.2 Möglichkeit zum Austausch der LGPL-Bibliotheken

Da es sich um dynamisch gelinkte Bibliotheken handelt, kann ein Nutzer
die mitgelieferten PySide6- / Qt6-Bibliotheken durch eigene (ggf.
modifizierte) Versionen ersetzen. Die `.app` ist nicht gegen eine
bestimmte Version „versiegelt".

**Pfad in der `.app`:**
```

AnyNasPy.app/Contents/Frameworks/PySide6/Qt/lib/*.dylib
AnyNasPy.app/Contents/Frameworks/PySide6/Qt/plugins/

```

### 6.3 Quellcode-Verfügbarkeit

Der Quellcode von PySide6, Qt6 und shiboken6 ist öffentlich verfügbar
und kann bei Bedarf heruntergeladen werden:

- PySide6: https://code.qt.io/cgit/pyside/pyside-setup.git/
- Qt 6: https://code.qt.io/cgit/qt/
- shiboken6: https://code.qt.io/cgit/pyside/shiboken.git/

### 6.4 Änderungen an den LGPL-Bibliotheken

AnyNasPy hat an den genannten LGPL-Bibliotheken **keine Änderungen**
vorgenommen. Sie werden unverändert in der von PyPI ausgelieferten
Form verwendet.

### 6.5 Copyright-Hinweise

Die Copyright-Hinweise der LGPL-Bibliotheken (© The Qt Company Ltd.)
sind in den jeweiligen Bibliotheks-Metadaten enthalten und werden
durch dieses Dokument zusätzlich öffentlich bekannt gemacht.

---

## Kontakt

Bei Fragen zu Lizenzen, Quellenangaben oder zur Compliance wenden Sie
sich bitte an:

- **GitHub:** https://github.com/BinhDiez
- **Projekt:** https://github.com/BinhDiez/AnyNasPy----Synology-NAS-Management-Tool

---

*Dieses Dokument wurde zuletzt aktualisiert: 2026*
