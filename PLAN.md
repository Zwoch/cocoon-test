# Plan: Übersichtsseite „Software Pioniere“

## Ausgangslage

- `index.html` existiert bereits und ist zur Übergabe vorbereitet (staged, 212 Zeilen, reines HTML + eingebettetes CSS).
- Inhalt vorhanden: Hero-Bereich, Abschnitt „Was wir machen“, 8 Bereich-Karten („Unsere Bereiche“), Abschnitt „Wie wir arbeiten“, Footer.
- `README.md` enthält nur `# cocoon-test`; `cocoon.md` enthält keinen fachlichen Inhalt zur Software-Pioniere-Seite.
- Kein Build-System, keine Abhängigkeiten – eine einzelne statische Datei.

Die Seite deckt den Kernauftrag („beschreiben, was die Software Pioniere machen und in welchen Bereichen sie arbeiten“) bereits ab. Der Plan zielt daher auf Abrundung und Verifikation statt auf einen Neubau.

## Schritte

1. **Inhalt prüfen und schärfen**
   - Abschnitt „Was wir machen“ (index.html:142–156): bleibt inhaltlich, ggf. einen Satz zum Leistungsversprechen ergänzen.
   - „Unsere Bereiche“ (index.html:158–194): 8 Karten sind inhaltlich stimmig; Kartenüberschriften als klare Bereichsliste belassen.
   - „Wie wir arbeiten“ (index.html:196–205): unverändert übernehmen.
   - Keine erfundenen Fakten (Gründungsjahr, Teamgröße, Kunden, Preise) ergänzen – dafür liegt keine Quelle vor.

2. **Struktur/HTML-Abgleich**
   - Semantik prüfen: `<main>`, `<section>`, `<h1>`–`<h3>`-Hierarchie ist schlüssig; ggf. jedem `<section>` ein `aria-labelledby` zuordnen.
   - `<html lang="de">` und `<meta name="viewport">` sind vorhanden – beibehalten.
   - `<title>` ist gesetzt („Software Pioniere – Übersicht“).

3. **Gestaltung (bestehendes CSS beibehalten)**
   - Farbvariablen, Karten-Grid (`auto-fit, minmax(260px, 1fr)`) und Hover-Effekt unverändert lassen.
   - Responsives Verhalten kurz gegen kleine Viewports prüfen (Grid bricht korrekt um).
   - Optional: `prefers-reduced-motion` für den Hover-Transform ergänzen.

4. **Verifikation**
   - Datei lokal im Browser öffnen (`python -m http.server 8000 --bind 0.0.0.0`) und Desktop-/Mobile-Ansicht prüfen.
   - HTML-Struktur auf offene Tags / Tippfehler prüfen (z. B. `&amp;` in Kartenüberschriften ist korrekt).
   - Link-/Textkonsistenz: Footer-Jahr 2026, keine Platzhaltertexte.

5. **Abschluss**
   - Ergebnis als `index.html` im Projektwurzelverzeichnis belassen; keine weiteren Dateien nötig.
   - Optional `README.md` um einen Satz ergänzen, dass `index.html` die Übersichtsseite ist.

## Offene Punkte

- Falls echte Unternehmensangaben (Leistungen, Branchen, Referenzen) gewünscht sind, müssen diese vom Auftraggeber geliefert werden; aktuell ist der Inhalt eine plausible, generische Beschreibung.
