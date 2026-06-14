# JSXLIBS

Sammlung von Adobe **ExtendScript-Bibliotheken** (`.inc.jsx`), die als Include-Dateien
in Skripten und Panels für Adobe-Anwendungen (After Effects, Photoshop u. a.)
verwendet werden. Die Bibliotheken stammen größtenteils von
Meinolf Amekudzi / Dongleware Verlags GmbH (2005–2014) sowie von externen Autoren
und werden hier nach **Lizenztyp** gruppiert abgelegt.

> Hinweis: Dieses Repository wurde aus einem lokalen NAS-Backup wiederhergestellt,
> nachdem der ursprüngliche Remote-Stand verloren gegangen war.

## Projektstruktur

Die fertig gebauten Include-Dateien liegen unter `builds/`, sortiert nach Lizenz.
Jede Bibliothek hat einen eigenen Ordner und optional einen `i18x/`-Ordner mit
Übersetzungsdateien (z. B. `de.json`).

```text
builds/
├─ bsd-apache/
│  └─ md5/            MD5-Hash (RFC 1321) – BSD-Style-Lizenz
├─ gpl/               (reserviert für GPL-lizenzierte Libs)
├─ lgpl-mpl/          (reserviert für LGPL/MPL-lizenzierte Libs)
└─ mit/
   ├─ bitpack/        Binär-Baum-Bin-Packing (für µCSS)
   ├─ ftp/            FTP-Client (Datei-/Ordner-Operationen)
   ├─ json/           json2.js (Crockford) – Public Domain
   ├─ s3d/            Stereoscopic-3D-Panel (After Effects)
   └─ system/         System-/String-/Datums-/Datei-/Settings-Helfer
```

## Bibliotheken

| Lib       | Beschreibung                                                        | Quelle / Autor                         | Lizenz        |
| --------- | ------------------------------------------------------------------ | -------------------------------------- | ------------- |
| `system`  | Basis-Helfer: String-/Datums-Funktionen, Datei-IO, Settings, i18n  | Dongleware Verlags GmbH                | MIT           |
| `s3d`     | Panel & Werkzeuge für stereoskopisches 3D in After Effects         | Dongleware Verlags GmbH                | MIT           |
| `ftp`     | FTP-Anbindung mit Datei- und Ordner-Objekten                       | Dongleware Verlags GmbH                | MIT           |
| `bitpack` | Bin-Packing-Algorithmus (Binärbaum), angepasst für µCSS            | Jake Gordon, angepasst von M. Amekudzi | MIT           |
| `json`    | JSON-Parser/-Serializer (`json2.js`)                               | Douglas Crockford                      | Public Domain |
| `md5`     | MD5-Message-Digest-Implementierung                                 | Paul Johnston & Mitwirkende            | BSD-Style     |

## Verwendung

Die Bibliotheken sind als ExtendScript-Includes gedacht. In einem Skript bindet
man sie z. B. so ein:

```javascript
//@include "builds/mit/system/system.inc.jsx"
//@include "builds/mit/json/json.inc.jsx"
```

Alternativ kann der Inhalt der jeweiligen `*.inc.jsx`-Datei direkt in das eigene
Skript eingefügt werden. Die `system`-Lib wird von einigen anderen Libs (z. B.
`s3d`) als Basis vorausgesetzt.

## Internationalisierung (`i18x`)

Übersetzungstabellen liegen je Bibliothek im Unterordner `i18x/` als
Schlüssel-/Wert-Listen (z. B. `de.json`). Bislang ist nur Deutsch hinterlegt;
weitere Sprachen können nach demselben Schema ergänzt werden.

## Lizenzen

Dieses Repository enthält Code unter **verschiedenen Lizenzen**. Maßgeblich ist
jeweils der Lizenzhinweis im Kopf der einzelnen Datei sowie der übergeordnete
Lizenzordner unter `builds/`:

- **MIT** – `builds/mit/`
- **BSD-Style** – `builds/bsd-apache/`
- **Public Domain** – `builds/mit/json/` (`json2.js`)
- **GPL** bzw. **LGPL/MPL** – reservierte Ordner, derzeit ohne Inhalt

Bitte vor der Weiterverwendung den jeweiligen Lizenztext in der Datei beachten.
