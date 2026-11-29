# AGENTS.md – Regeln für Beiträge (Menschen und KI)

**klxm/navigation_array** liefert die Navigation von REDAXO 6 als Baum typisierter Einträge (Kategorien, auf Wunsch
mit Artikeln), dazu Brotkrumen, JSON-LD (`BreadcrumbList`) und zwei Komponenten – die Ausgabe bleibt beim Projekt.
Composer: `klxm/navigation_array`, verlangt nur `redaxo/core` ^6. Läuft ohne fluid; die Menüs der Kits in fluid plus
bauen darauf auf.

**Herkunft:** Dieses Repository (`KLXM/navigation_array`) ist die Neuentwicklung von KLXM für REDAXO 6. Die Fassung
für REDAXO 5 pflegt Friends Of REDAXO unter `FriendsOfREDAXO/navigation_array` (Installer) – Änderungen dafür gehören
dorthin und folgen deren Regeln; hier nichts für REDAXO 5 einbauen.

## Aufbau

- `src/` (Namespace `Klxm\NavigationArray\`): `Navigation` (`items()`, `walk()`, `find()`, `breadcrumb()`,
  `jsonLd()`), `NavigationItem`, `BreadcrumbItem`, `NavigationMeta` (`#[AsMetaSchema(MetaEntity::Category)]`,
  Feld „Nicht in der Navigation zeigen“, Spalte `meta_nav_hidden`), `NavigationArrayAddon` (leer).
- `src/ExtensionPoint/`: `NavigationItemGenerated`, `NavigationStart` (Klassen-Extension-Points des Cores).
- `src/Component/`: `NavigationMenu`, `NavigationBreadcrumb` (`Renderable` mit `.view.php` daneben, Muster des Cores).
- `lang/`, `docs/screenshots/`. Keine Tabellen, keine Einstellungen, keine Tests im Repo.

## Regeln

- Erweiterung über Klassen-Extension-Points (`Extension::register(NavigationStart::class, …)`) und Attribute des Cores;
  eigene Attribute tragen den AddOn-Namen.
- Texte nur über `lang/de_de.lang` und `lang/en_gb.lang` (beide pflegen); Besuchertexte (z. B. `aria-label`) in der
  Sprache der Seite, Konsole englisch.
- Code-Kommentare englisch, Commit-Texte englisch (`feat: …`, `docs: …`); `CHANGELOG.md` und README deutsch.
- Ausgabe der Komponenten: alles escapen (`escape()`, `HtmlAttributes`), keine Inline-Skripte außer JSON-LD
  (`application/ld+json`), keine `style`-Attribute; aktuelle Seite mit `aria-current="page"`.
- API ist für REDAXO 6 neu gebaut – keine Kompatibilitätsschichten zu 5.x („Umstieg von REDAXO 5“ im README pflegen).
- Testdateien des Cores (`tests/`, `.tools/fixtures`) nie ändern.
- Paketnamen nie umbenennen, veröffentlichte Tags nie verschieben; neue Version `1.0.0-beta.N`, Release auf GitHub
  mit Text aus `CHANGELOG.md`.
- README: Hinweis „Kompatibel mit fluid“ und Screenshots; GitHub-Beschreibung beginnt mit „REDAXO 6 AddOn :: “.
- Keine Geheimnisse oder Kundendaten in Repo, Beispielen und Commits.

## Prüfen vor dem Commit

- `php -l` auf geänderte PHP-Dateien (auch `*.view.php`).
- In einer REDAXO-6-Installation mit Seitenbaum: Beispiele aus dem README (`walk()`, Komponenten, Brotkrumen,
  versteckte Kategorie) ausgeben und HTML prüfen; nach Änderungen an `NavigationMeta` `php bin/console migrate`.
- Eintrag in `CHANGELOG.md`, README (Methoden, Beispiele, Extension Points) nachziehen.
