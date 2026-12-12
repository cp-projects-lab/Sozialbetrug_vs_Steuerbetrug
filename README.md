# Sozial vs. Steuer

Wie groß ist Sozialbetrug wirklich? Und wie groß ist er im Vergleich zu Steuerlücke und Staatshaushalt?
Eine kleine Web-Seite mit Zahlen und Quellen. Läuft auf GitHub Pages, ohne Bibliotheken.

**Stand:** 12.12.2026 · v1.3 · by C.P.

## Was drin ist

1. **Fokusland** (Deutschland, Frankreich, Österreich): aufgedeckter und geschätzter Betrug, Sozial und Steuer nebeneinander.
2. **Alle 27 EU-Staaten:** Mehrwertsteuer-Lücke 2023, umschaltbar in Mrd. €, % der fälligen MwSt und % der Staatsausgaben.
3. **Was zählt als was?** Sozialbetrug, Steuerhinterziehung, Schwarzarbeit erklärt.
4. **Vorsicht beim Vergleichen:** wo Zahlen fehlen oder nicht vergleichbar sind.
5. **Talking Points** mit Quellen.
6. **Quellen und Datenqualität:** jede Quelle mit Art (primär/sekundär), Hellfeld oder Schätzung, Qualitätsstufe, FAIR-Einschätzung und Urteil.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Alles in einer Datei: Seite, Diagramme, Zahlen und Quellen |


## Online stellen (GitHub Pages)

1. Neues Repo `sozial-vs-steuer` anlegen (öffentlich).
2. `index.html` und `README.md` hochladen (Add file → Upload files).
3. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
4. Nach ca. 1 Minute: `https://cp-projects-lab.github.io/sozial-vs-steuer/`

Lokal testen: `index.html` doppelklicken. Geht ohne Server.

## Neues Land hinzufügen

In `index.html` im Abschnitt `DATEN` unter `FOKUS` einen Block kopieren, Werte in Mrd. € eintragen, jede Zahl mit Quelle (`q`) in `QUELLEN`.
Wichtig: `art` ehrlich setzen (`entdeckt` oder `geschätzt`) und jede Quelle bewerten (`typ`, `misst`, `stufe` 1–3, `fair`, `urteil`). Primärquellen bevorzugen.

## Fahrplan

- **v1 (jetzt):** DE im Detail, FR + AT als Vergleich, MwSt-Lücke für alle 27.
- **v2:** Italien, Polen, Niederlande, Dänemark dazu (alle haben eigene Debatten zu Sozialbetrug).
- **v3:** Python-Skript, das Eurostat-Daten automatisch lädt (`eurostat`-Paket), statt Zahlen von Hand.
- **v4:** Zeitreihe (2019–2025): Wird Betrug wirklich mehr oder nur besser entdeckt?

## Lizenz

Code: MIT. Zahlen: siehe Quellen auf der Seite.
