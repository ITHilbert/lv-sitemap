# Changelog

Alle nennenswerten Änderungen an `ithilbert/sitemap`. Versionen nach [SemVer](https://semver.org/lang/de/), ohne `v`.

## 1.0.1 – 2026-12-04

Neuer Tag für den Stand, auf den Tag `1.0.0` auf GitHub nachträglich verschoben wurde (64ad8e8). Packagist übernimmt verschobene Tags nicht und liefert für `1.0.0` weiter 1663d12; mit `^1.0` bekommt man ab dieser Version den aktuellen Stand.

- Laravel 12 und 13 (`illuminate/*`), PHP ^8.5, `ext-xmlwriter`.
- Eigene Testumgebung auf Orchestra Testbench (geprüft gegen Laravel 12 und 13).
- Param-Routen (z. B. `/blog/{slug}`) erscheinen nicht mehr in der statischen Sitemap.
- Mehrfacher `->sitemap()`-Aufruf auf derselben Route führt die Angaben zusammen statt sie zu überschreiben.
- `priority` wird streng auf 0.0–1.0 geprüft, `changefreq` als Enum `Changefreq`, `lastmod` nimmt `string|bool|CarbonInterface|DateTimeInterface`.
- XML wird per `XMLWriter` erzeugt (sauberes Escaping).
- Command: Option `--path`, Warnung bei leerer Sitemap, Zielordner wird angelegt.

## 1.0.0 – 2026-03-17

Erste Version (Packagist-Stand 1663d12).
