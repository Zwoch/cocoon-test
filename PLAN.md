# Plan: Light-/Dark-Mode-Toggle

## Ausgangslage

- `index.html` ist eine einzelne statische Seite mit eingebettetem CSS.
- Farben laufen bereits über CSS-Variablen in `:root` (index.html:8–16): `--primary`, `--accent`, `--bg`, `--surface`, `--text`, `--muted`, `--border`.
- Kein Build-System, kein JavaScript bisher, keine externen Abhängigkeiten.

## Ziel

Ein Toggle-Schalter oben rechts auf der Seite, der zwischen Light- und Dark-Mode umschaltet. Die Wahl soll beim erneuten Laden erhalten bleiben und – falls noch keine Wahl getroffen wurde – der Systemeinstellung (`prefers-color-scheme`) folgen.

## Schritte

1. **Dark-Mode-Farbvariablen definieren**
   - Neuen Block `:root[data-theme="dark"]` (bzw. `html[data-theme="dark"]`) mit überschriebenen Werten für `--primary`, `--accent`, `--bg`, `--surface`, `--text`, `--muted`, `--border` anlegen.
   - Kontrast prüfen (Text auf Hintergrund, Karten, Hero, Footer) und Akzentfarbe ggf. für Dark-Mode heller wählen (WCAG AA).

2. **Globale Farbübergänge**
   - `body` (und ggf. `.card`, `footer`, `header.hero`) um `transition: background-color 0.2s ease, color 0.2s ease` ergänzen.
   - `@media (prefers-reduced-motion: reduce)` respektieren (Transition deaktivieren).

3. **Toggle-Markup oben rechts**
   - Innerhalb von `header.hero` einen Button positionieren: `position: absolute` in einem `position: relative` Hero, `top`/`right` mit Abstand; auf Mobile gut erreichbar.
   - Button als `<button type="button" class="theme-toggle" aria-label="Dunkles Design umschalten" aria-pressed="false">` mit sichtbarem Icon/Text (z. B. ☀︎/☾ oder „Light/Dark“).
   - Fokus-Style für Tastaturbedienung sicherstellen.

4. **Toggle-Styling**
   - Schalter-Optik (Pill-Form, Kreis/Icon) mit vorhandenen Variablen gestalten, sodass er in beiden Themes lesbar bleibt.
   - `cursor: pointer`, Mindest-Touchgröße ca. 44×44 px.

5. **JavaScript (inline am Ende von `<body>`)**
   - Beim Laden: gespeichertes Theme aus `localStorage` (`theme`) lesen; wenn keins vorhanden, `window.matchMedia('(prefers-color-scheme: dark)')` auswerten; `data-theme` auf `<html>` setzen.
   - Klick auf den Button: Theme umschalten, `data-theme` setzen, `localStorage` aktualisieren, `aria-pressed` und `aria-label` anpassen.
   - Kein Flash beim Laden: Theme-Zuweisung möglichst früh (kleines Script im `<head>` oder `data-theme` vor dem ersten Paint setzen).

6. **Verifikation**
   - Seite lokal ausliefern (`python -m http.server 8000 --bind 0.0.0.0`) und in Browser prüfen.
   - Testen: Toggle schaltet beide Richtungen, Wahl bleibt nach Reload erhalten, Systemeinstellung wird initial berücksichtigt.
   - Beide Themes auf Desktop und Mobile prüfen; Kontrast und Fokus-Ring kontrollieren.
   - HTML auf gültige Struktur und funktionierende ARIA-Attribute prüfen.

## Offene Punkte

- Icon- vs. Text-Darstellung des Toggles ist nicht vorgegeben; Vorschlag: Icon mit zugänglichem Label.
- Ob die Systemeinstellung nur als Initialwert dient oder dauerhaft Vorrang hat, ist nicht spezifiziert; Vorschlag: gespeicherte Nutzerwahl hat Vorrang.
