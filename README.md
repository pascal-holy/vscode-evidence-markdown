# Evidence Markdown Highlighter

[![CI](https://github.com/pascal-holy/vscode-evidence-markdown/actions/workflows/ci.yml/badge.svg)](https://github.com/pascal-holy/vscode-evidence-markdown/actions/workflows/ci.yml)

Syntax-Highlighting fuer Evidence-Seiten (Markdoc) in VS Code. Die Erweiterung
*injiziert* sich in das eingebaute Markdown - es wird **kein** eigener
Sprachmodus gebraucht, die Dateien bleiben normale `.md`-Dateien.

## Was gehighlightet wird

| Syntax | Beispiel | Scope |
|---|---|---|
| Evidence-Komponente | `{% bar_chart %}` | `support.function.evidence` |
| Unbekannte Komponente | `{% bar_chrat %}` | `support.function.evidence.unknown` |
| Attributname | `data="..."` | `entity.other.attribute-name.evidence` |
| Attributwert (Text) | `title="Preise"` | `string.quoted.double.evidence` |
| Attributwert (Zahl) | `page_size=25` | `constant.numeric.evidence` |
| Attributwert (Bool) | `search=true` | `constant.language.evidence` |
| Objekt/Array | `x_axis_options={ ... }` | `meta.object.evidence` / `meta.array.evidence` |
| Schliessendes Tag | `{% /row %}` | `punctuation.definition.tag.close.evidence` |
| Selbstschliessend | `... /%}` | `punctuation.definition.tag.selfclosing.evidence` |
| Ausdruck | `{{ jahr.filter }}` | `meta.embedded.expression.evidence` |
| SQL-Block | ```` ```sql median_je_anbieter ```` | `meta.embedded.block.sql` + `source.sql` |
| Abfragename | `median_je_anbieter` | `entity.name.function.evidence.query` |

Der SQL-Block wird ueber `source.sql` (eingebautes SQL-Geramm von VS Code)
eingebettet. `{{ ... }}` wird dabei als Evidence-Ausdruck und **nicht** als SQL
gehighlightet - ohne die Erweiterung interpretiert das SQL-Geramm
`{{ jahr.filter }}` als Tabellen- und Spaltennamen.

## Installation

### Aus den Releases

Das fertige VSIX haengt an jedem Release:
[Releases](https://github.com/pascal-holy/vscode-evidence-markdown/releases)

```bash
gh release download v1.0.0 --repo pascal-holy/vscode-evidence-markdown
code --install-extension evidence-markdown-highlighter-1.0.0.vsix
```

Danach VS Code neu laden (`Developer: Reload Window`).

### Selbst bauen

```bash
git clone https://github.com/pascal-holy/vscode-evidence-markdown.git
cd vscode-evidence-markdown
npx @vscode/vsce package
code --install-extension evidence-markdown-highlighter-1.0.0.vsix
```

### Ohne Build

Den Ordner `vscode-evidence-markdown` nach
`~/.vscode/extensions/pascal-holy.evidence-markdown-highlighter-1.0.0/` kopieren
und VS Code neu starten. VS Code erkennt die Erweiterung dann als entpackte
Erweiterung.

### Zum Entwickeln

Ordner in VS Code oeffnen und `F5` druecken - es startet ein Extension
Development Host mit der Erweiterung.

## Farben anpassen

Die Grammatik benutzt eigene Scopes. Wer sie im eigenen Theme hervorheben
will, traegt in den Benutzereinstellungen (`settings.json`) unter
`editor.tokenColorCustomizations`:

```json
{
  "editor.tokenColorCustomizations": {
    "text.html.evidence.markdown": {
      "support.function.evidence": "#4EC9B0",
      "support.function.evidence.unknown": "#F44747",
      "entity.other.attribute-name.evidence": "#9CDCFE",
      "string.quoted.double.evidence": "#CE9178",
      "constant.numeric.evidence": "#B5CEA8",
      "constant.language.evidence": "#569CD6",
      "punctuation.definition.tag.begin.evidence": "#808080",
      "punctuation.definition.tag.end.evidence": "#808080",
      "punctuation.definition.expression.begin.evidence": "#C586C0",
      "punctuation.definition.expression.end.evidence": "#C586C0",
      "variable.other.expression.evidence": "#DCDCAA",
      "entity.name.function.evidence.query": "#4FC1FF"
    }
  }
}
```

Ohne diese Eintraege uebernehmen die Komponenten die Farben, die das Theme
bereits fuer `support.function`, `entity.other.attribute-name`, `string` und
`constant.numeric` vorsieht - in den Standardthemen sieht das also bereits
brauchbar aus.

## Komponentenliste

`support.function.evidence` gilt fuer die 97 Evidence-Komponenten aus dem
Katalog (Diagramme, Tabellen, Eingaben, Karten, UI). Eine eigene Komponente
oder ein Tippfehler bekommt `support.function.evidence.unknown` und ist damit
im Theme farblich abgrenzbar.

Die Liste steht in `syntaxes/evidence-markdown.tmLanguage.json` in der Regel
`evidence-tag-known` (alphabetisch, laengere Namen zuerst). Eine neue
Komponente aufnehmen: Namen in die Alternation zwischen `(?i:(` und `)`
eintragen.

## Grenzen

- Das Frontmatter (`---` ... `---`) wird nicht angefasst - dort gilt das
  Verhalten von VS Codes eingebautem Markdown.
- Die SQL-Dialekte von Evidence (ClickHouse) und dieses Projekts (DuckDB)
  werden von `source.sql` nur grob unterschieden; Funktionen wie
  `try_cast` oder `median` sind keine Schluesselwoerter.
- `{% ... %}` muss am Zeilenanfang stehen, so wie es Markdoc verlangt.
