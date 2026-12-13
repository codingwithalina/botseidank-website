# botseidank.com – Website

Statische Website ohne Build-Schritt beim Veröffentlichen. Header, Footer und der Angebotsblock liegen einmal in `tools/partials/` und werden mit `python3 tools/layout.py` in die Seiten eingesetzt (nach Änderungen an den Bausteinen einmal ausführen).

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite im Aurora-Look, erklärt wie die BNI-Präsentation: Einstieg, „Was ist eine Automatisierung?“ mit Umschalter von Hand/automatisch und den drei Stufen (`#so`), „Wann lohnt sich das?“ mit sechs Sätzen zum Antippen (`#check`), Beispielwoche (`#woche`), sechs Vorteile (`#gewinn`), Arbeitsweise in fünf Schritten (`#ablauf`), zwei Wege mit Ideenliste (`#angebot`), Garantie und Zahlungszeitpunkte (`#garantie`), Über mich (`#ueber-mich`), häufige Fragen, Terminbuchung (`#erstgespraech`). Alte Adressen leiten weiter. |
| `angebot.html` | Angebotsseite: beide Wege ausführlich (Baustein `tools/partials/angebot.html`), dazu „Was immer dabei ist“, Zahlungszeitpunkte, Vergleich mit den Alternativen und häufige Fragen. |
| `use-cases.html` | Use Cases: 30 Beispiele, sortiert nach Aufgabe (fünf Bereiche, Daten im Skript als `GROUPS` und `REP`), ohne Preise und ohne Produktnamen. Ein Beispiel hat eine Detailseite (`#anfragen-in-minuten-beantworten`). Bereiche direkt anwählbar, z. B. `use-cases.html#buchhaltung`. `#start`, `#angebot`, `#erstgespraech` und `#ueber-mich` leiten auf die Startseite. |
| `bewertung/index.html` | Bewertungsseite `/bewertung/` mit Links zu den Bewertungsportalen. |
| `ablauf-sprint.html` | 8-Wochen-Programm „Zeitfresser finden und abschaffen“ (6.000 €, zwei Raten nach Ergebnis) |
| `lead-revenue-system.html` | Paket aus drei Systemen (9.900 € + 1.790 €/Monat, live in 12 Wochen) |
| `leadblitz-60.html` | System: KI-Rückruf in 60 Sekunden (4.900 € + 790 €/Monat) |
| `anrufwaechter.html` | System: KI-Telefonassistent (3.900 € + 590 €/Monat) |
| `reaktivierung.html` | System: ReaktivierungsBlitz (2.900 € + optional 490 €/Monat) |
| `followup.html` | System: FollowUpHero (3.900 € + 690 €/Monat) |
| `befund-brief.html` | System: Befund-Brief, Warteliste (4.900 € + 990 €/Monat) |

## Angebotslogik
Die beiden Wege stehen ausführlich im Baustein `tools/partials/angebot.html` (Angebotsseite) und kompakt direkt in `index.html` (Abschnitt `#angebot`, Garantie in `#garantie`). Nach Änderungen `python3 tools/layout.py` ausführen und die übrigen Seiten prüfen (use-cases.html, ablauf-sprint.html, häufige Fragen).

- **Weg 1, noch keine Idee:** 8-Wochen-Programm, 6.000 € in zwei Raten à 3.000 €, fällig erst bei Ergebnis. Zeitgarantie: mindestens 30 % weniger Zeitaufwand im vereinbarten Ablauf.
- **Weg 2, schon eine Idee:** Preis individuell, steht nach dem Erstgespräch fest, vor dem Start. Keine Paketpreise mehr auf der Website (Entscheidung vom 13.12.2026). Zur Orientierung nur Laufzeiten: einzelner Handgriff 4 Wochen, ganzer Ablauf 6 Wochen, ganzer Bereich 8 bis 12 Wochen.
- **Fertige Systeme:** je 2.900 bis 4.900 € Setup plus Betreuung, Preise in der Tabelle oben. Systeme für 2.900 und 3.900 € laufen nach 4 Wochen, Systeme für 4.900 € nach 6 Wochen.
- **Danach:** Betreuung 490–990 €/Monat, monatlich kündbar.
- **Versprechen (überall gleich):** 0 € vorab, erste Hälfte bei Go-Live, zweite Hälfte nach bestandenem Test mit echten Fällen, bei verfehlter Kennzahl Nacharbeit ohne Mehrkosten.

## Farben
Palette „Pastell“: Text `#241E4E`, Akzent `#3B5CC0`, Zeitfresser `#C93A70`, Hervorhebung auf dunklen Flächen `#F6C8DC` (`--hi`), Verlauf `#FBF6FB #BFDCFE #F2AEC8 #C3B0D8 #F6C8DC`. Die Farben stehen an vier Stellen und müssen zusammen geändert werden: `assets/aurora.css` (`:root` und `html`-Hintergrund), `assets/aurora-gl.js` (`COL`), Kalender-Design `AWA_CAL_UI` in `index.html` und `angebot.html`, `bewertung/index.html`. Danach die Versionsangabe `?v=` der Stildateien erhöhen.

## Schriften
Überschriften in Alumni Sans (schmal, Stärke 400 für H1 und große Zahlen, sonst 500, Laufweite 0), Text in Albert Sans, Etiketten in IBM Plex Mono. Alle Dateien liegen lokal in `assets/fonts/` (SIL Open Font License), eingebunden in `assets/fonts.css`; die Zuordnung steht in `assets/aurora.css` (`--f-d`, `--f-t`, `--f-m`) und noch einmal in `bewertung/index.html`. `size-adjust:107%` in `fonts.css` gleicht aus, dass Alumni Sans kleiner läuft. Das Logo ist eine eigene Zeichnung (`assets/logo.svg`) und hängt nicht an den Schriften.

## Startseite
- Porträt: `assets/alina-frei.webp` (freigestellt) und `assets/alina-kontur.webp` (Maske für die Kontur, Farbe kommt aus dem CSS). `assets/alina.webp` ist das Original für das kleine Bild bei der Terminbuchung.
- Die Beispielwoche ist ausgedacht und als Beispiel gekennzeichnet.
- Kalender-Look: Startseite und Angebotsseite setzen `window.AWA_CAL_UI` (helles Design), `assets/site.js` liest das. Ohne diese Angabe bleibt der Kalender dunkel.

## Einstellungen
- `assets/site.js` ganz oben (`AWA_CONFIG`): `GA_ID` (GA4, Format `G-…`), `ADS_ID` und `ADS_CONVERSION` (Google Ads), `CONVERSION_ON` (`click` oder `booking`), `CAL_LINK`.
- In jeder Landingpage oben im `<script>`: `WEBHOOK_URL` (n8n) für den Eignungscheck.
- Rechtstexte: in `impressum.html`, `datenschutz.html`, `agb.html` den Bereich zwischen `eRecht24-START` und `eRecht24-ENDE` durch den HTML-Text aus eRecht24 ersetzen.

## Datenschutz-Technik
- Google Analytics und Google Ads laden erst nach Zustimmung im Cookie-Banner (Consent Mode v2).
- Schriften, GSAP und Lenis liegen lokal in `assets/` – keine Verbindung zu Google Fonts oder CDNs.
- Der Cal.com-Kalender ist direkt eingebettet und gehört in die Datenschutzerklärung.

## Gemessene Ereignisse
GA4: `page_view`, `cta_click`, `booking_click`, `generate_lead`, `join_waitlist`, `booking_complete`.
Google Ads: `conversion` (AW-18114466869/1fF4CN_c7accELWo071D) beim Klick auf Termin-Buttons.
