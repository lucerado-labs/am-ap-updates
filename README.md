# AM Oberflächentechnik – Updates

Dieses Repository enthält **nur die fertigen, signierten Versionen** des AM-Clients
(Auftragsplanung & Kalkulation) und der Datenbank-Schemata. Der Quellcode liegt in
einem privaten Repository.

**Download:** unter [Releases](../../releases/latest) – `AM-Client-<Version>.exe`.

Installierte AM-Clients und der Datenbank-Dienst `aktualisierung` holen sich neue
Versionen automatisch. Jede Version enthält:

| Datei | Inhalt |
|---|---|
| `version.json` | Versionsnummer, Prüfsummen (SHA-256) und Adressen aller Dateien |
| `version.json.sig` | Ed25519-Signatur von `version.json` |
| `AM-Client-<Version>.exe` | Windows-Programm |
| `am-schema-<Nr>.sql` | Datenbank-Schema (wird nur mit gültiger Signatur eingespielt) |

Eingespielt wird nur, was mit dem passenden Schlüssel signiert ist und dessen Prüfsumme stimmt.
Releases werden ausschließlich automatisch von GitHub Actions angelegt – bitte hier nichts von Hand ändern.
