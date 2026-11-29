@AGENTS.md

# klxm/navigation_array – Orientierung für Claude Code

- Einstieg: `src/Navigation.php` (Konstruktor-Optionen und Aufbau des Baums), `src/NavigationItem.php`
  (Felder eines Eintrags), `src/Component/*` für fertige Ausgabe.
- Doku: `README.md` – „Optionen“, „Methoden“, „Beispiele“, „Extension Points“, „Umstieg von REDAXO 5“. Neue Option
  oder Methode immer dort ergänzen.
- REDAXO-5-Fragen (Fragment, `package.yml`, `lib/`) betreffen das Repository von Friends Of REDAXO, nicht dieses.
- Lokale Testinstallation: ein REDAXO 6 mit ein paar Kategorien und Sprachen, AddOn per Composer-Pfad-Repository,
  danach `bin/console migrate` (Metafeld) und `bin/console cache:clear`.
