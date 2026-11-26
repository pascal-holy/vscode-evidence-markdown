# Changelog

## 1.0.0

- Erste Fassung: Injektion in das eingebaute Markdown von VS Code.
- SQL in ```sql-Bloecken wird ueber `source.sql` eingebettet, der Abfragename
  hinter der Sprache wird als Name hervorgehoben.
- Evidence-Komponenten (`{% ... %}`) mit Attributnamen, Attributwerten,
  Objekt- und Array-Attributen; unbekannte Komponenten bekommen einen
  eigenen Scope.
- Ausdruecke `{{ ... }}` werden in Fliesstext und in SQL als Expression
  hervorgehoben, nicht als SQL.
