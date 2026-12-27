# Learnings

Was getestet wurde, was herauskam und was sich dadurch geändert hat. Jeder Eintrag mit Datum, Beleg (Zahlen) und Entscheidung. Diese Datei wird bei jedem Denk-Lauf zuerst gelesen. Der Denk-Lauf (`automatik/think.mjs`) hängt seine Einträge unten an.

## 12.10.2026: Ausgangslage beim Anlegen (Baseline)

- Konto @vamela.de. Ausgangswerte (Follower, Reichweite je Beitrag) trägt der erste Mess-Lauf (`messen.yml`) ein, danach vergleicht der Denk-Lauf mit der Vorwoche und dem Vormonat.
- Gewichte: alle Säulen, Hook-Stile, Formate und Caption-Längen gleich verteilt (`plan/params.json`). Der Optimierer bewegt sie erst, wenn je Wert mindestens 3 und je Merkmal mindestens 6 Beiträge mit mindestens 30 Reichweite gemessen sind.
- Rhythmus zum Start: Karussell Mo bis Fr 19:00, Stories Di/Do/So 12:30. Reels inaktiv, bis der Scroll-Reel-Rekorder gebaut ist.
- Gestaltung noch nicht gewählt: Bis die Renderer stehen, produziert die Automatik nichts.
- Vorrat: 12 Karussells (je 4 pro Säule, alle 7 Hook-Stile vertreten), 6 Stories, 6 Scroll-Reel-Konzepte, alle gegen Formregeln und `data/fakten.json` geprüft.
- Offene Hypothesen für die ersten 30 Tage: Welche Säule bringt die meisten neuen Follower je 100 erreichte Konten? Bringen Werkzeug-Beiträge mehr Profilbesuche als Tipps? Schlagen Hook-Stile „fehler“ und „provokation“ die „frage“?

## 12.10.2026: Vier Säulen, Mehrwert-Pflicht, Fundstücke (Vorgabe von Christian)

- Neu: Säule `fundstuecke` (kostenlose GitHub-Repos, live geprüft), Startgewicht je Säule 25 %, Grenzen 10 bis 50 %. Stories und Reels kennen keine Fundstücke.
- Jeder Block trägt einen Mehrwert-Satz, ein Bildmotiv und eine Familie (nacht/tag); Cover versprechen den Nutzen konkret. Vorrat: 16 Karussells (je 4 pro Säule), 6 Stories, 6 Reels; drei Reels und eine Story ohne echten Tipp wurden umgeschrieben.
- Offene Hypothese: Bringen Fundstücke mehr Speichern und Teilen als Tipps, aber weniger Anfragen aus der Region? Erst nach mindestens 3 gemessenen Fundstücken bewerten.

## 2026-10-25: Alle 26 gemessenen Beiträge liegen weit unter der Reichweiten-Schwelle von 30 Ko
- Beobachtung: Alle 26 gemessenen Beiträge liegen weit unter der Reichweiten-Schwelle von 30 Konten (Spanne 2–8), ab der der Wachstumswert überhaupt gebildet wird. Der Optimierer hat deshalb zu Recht 0 auswertbare Beiträge gefunden. Unterschiede zwischen Säulen, Hook-Stilen, Uhrzeiten oder Cover-Vorlagen bewegen sich alle im Bereich von 2 bis 8 Reach je Beitrag – das ist Rauschen, kein Muster.
- Beleg: Reach je Beitrag durchgehend 2–8 (z. B. k01: 8, k278: 2, k276: 3). Mittelwerte je Uhrzeit-Slot aus merkmale.uhrzeit: 07:00 ø4,5 (n=4), 11:00 ø5,0 (n=5), 12:00 ø5,0 (n=2), 15:00 ø4,5 (n=2), 16:00 ø3,0 (n=2), 17:00 ø3,3 (n=3), 19:00 ø4,2 (n=5), 20:00 ø2 (n=1) – Unterschiede unter 3 Reach bei n≤5 je Gruppe, keine davon über der 30er-Schwelle. follows=0 bei allen 26 Beiträgen, profile_visits nur bei 4 Beiträgen >0 (max. 6 bei k01). Säulen-Mittel ähnlich flach (tipps, werkzeuge, design, fundstuecke je ø3–6 Reach). Keine Gruppe erreicht die geforderte Mindeststichprobe (3 je Wert, 6 je Merkmal) mit brauchbarer Reichweite.
- Entscheidung: Keine Änderung an Uhrzeiten oder Gewichten, da kein Beitrag die 30-Reach-Schwelle erreicht und alle Unterschiede im Streuungsbereich liegen. Der automatische Optimierer kam zum selben Ergebnis (keine Änderung); ich sehe keinen Verzerrungsgrund (z. B. Ausreißer oder Untertestung einer Säule), der ein Eingreifen rechtfertigt. (keine Änderung durch den Denk-Lauf; Optimierer: keine Änderung)
- Nächster Test: Weiter Reichweite und Profilbesuche je Säule, Hook-Stil und Uhrzeit sammeln, bis mindestens 3 Beiträge je Wert und 6 je Merkmal die 30-Reach-Schwelle überschreiten. Besonders beobachten: ob Werkzeuge (Säule) mehr profile_visits bringen als Tipps (bisher k01 mit 6 profile_visits bei reach 8 ist einziger Hinweis) und ob die 19:00-Uhr-Slots mit größerer Stichprobe stabil bleiben.

## 2026-11-02: Alle 49 gemessenen Beiträge liegen weiterhin weit unter der Reichweiten-Schwelle
- Beobachtung: Alle 49 gemessenen Beiträge liegen weiterhin weit unter der Reichweiten-Schwelle von 30 Konten (Spanne 1–8), ab der der Wachstumswert gebildet wird. Die Follower-Zahl ist seit 25.10. bei 30 eingefroren (follower_neu=0 an praktisch allen Tagen), follows=0 bei jedem einzelnen Beitrag. Unterschiede zwischen Säulen, Hook-Stilen, Uhrzeiten und Cover-Vorlagen bewegen sich alle innerhalb von 1–3 Reach bei sehr kleinen Gruppengrößen – das ist Streuung, kein belastbares Muster.
- Beleg: reach je Beitrag durchgehend 1–8 (z. B. k01:8, k13:7, k09:1, k48:1, k241:1, k12:1). profile_visits >0 nur bei 9 von 49 Beiträgen (k01:6, k269:5, k18:3, k26:2, k278/k267/k02/k52/k48:je 1), alle anderen 0; follows bei allen 49 Beiträgen = 0. Uhrzeit-Mittel ohne klaren Trend: 07:00 ø4,75 (n=4: 7,5,4,3), 11:00 ø4,6 (n=5: 6,5,5,4,5), 18:00 ø2,6 (n=5: 3,2,2,1,1), 19:00 ø4,1 (n=7: 5,4,4,3,4,3,2), 12:00 ø4,0 (n=4: 3,4,3,1) – Differenzen unter 2 Reach bei n≤7, keine Gruppe nahe der 30er-Schwelle. Säulen ähnlich flach: tipps ø3,5 (n=24), werkzeuge ø3,2 (n=13), design ø3,3 (n=8), fundstuecke ø4,5 (n=4) – bei n=4 für fundstuecke und Spannweite 2–7 ist das kein belastbarer Vorteil. Hook-Stile ebenso ohne Trennschärfe (z. B. provokation ø4,1 n=6, frage ø3,7 n=12, fehler ø3,1 n=9) – alle Mittelwerte innerhalb von 1 Reach Abstand.
- Entscheidung: Keine Änderung an Uhrzeiten oder Gewichten. Kein Wert und kein Merkmal erreicht die Mindeststichprobe mit ausreichender Reichweite (3 je Wert, 6 je Merkmal, ab 30 Reach), und die beobachteten Unterschiede liegen durchgehend im Streuungsbereich von 1–3 Reach. Ein Eingriff wäre nicht durch Zahlen belegt, sondern Rätselraten. Das deckt sich mit dem automatischen Optimierer (keine Änderung). (keine Änderung durch den Denk-Lauf; Optimierer: keine Änderung)
- Nächster Test: Weiter Reichweite, profile_visits und follows je Säule, Hook-Stil und Uhrzeit sammeln, bis mindestens 3 Beiträge je Wert und 6 je Merkmal die 30-Reach-Schwelle überschreiten. Besonders beobachten: ob profile_visits-Ausreißer wie k01 (6) und k269 (5) mit bestimmten Säulen oder Hook-Stilen zusammenhängen, sobald mehr Fälle mit profile_visits>0 vorliegen, und ob die grundsätzlich niedrige Reichweite (max. 8) strukturelle Ursachen außerhalb der erlaubten Stellgrößen hat (z. B. Konto-Reichweite bei 30 Followern).

### TikTok-Karussells, Wochenauswertung 2026-11-08
- Beobachtung: 15 gemessene Posts, Wachstumswert im Schnitt 0.76 je 100 Aufrufe; Follower 1608.
- Entscheidung: format tools: 0.40 → 0.50 (6 Posts, Wert 1.52); format schritte: 0.35 → 0.25 (4 Posts, Wert 0.00); hook_stil fehler: 0.20 → 0.16 (2 Posts, Wert 0.00); hook_stil provokation: 0.15 → 0.12 (0 Posts, Wert –); hook_stil kontrast: 0.15 → 0.34 (3 Posts, Wert 2.33); hook_stil mythos: 0.15 → 0.12 (1 Posts, Wert 0.62); hook_stil frage: 0.15 → 0.12 (2 Posts, Wert 0.71); hook_stil liste: 0.10 → 0.08 (0 Posts, Wert –); hook_stil vorher-nachher: 0.10 → 0.08 (0 Posts, Wert –); hashtag_gruppe nische_de: 0.40 → 0.33 (6 Posts, Wert 0.41); hashtag_gruppe nische_en: 0.30 → 0.39 (4 Posts, Wert 1.58); hashtag_gruppe lernen: 0.30 → 0.29 (4 Posts, Wert 0.68); Slot abend (19:45) aus: Wert 0.28 gegen Schnitt 0.76, nachmittag (15:45) wird getestet.
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.

### TikTok-Karussells, Wochenauswertung 2026-11-15
- Beobachtung: 38 gemessene Posts, Wachstumswert im Schnitt 0.63 je 100 Aufrufe; Follower 1611.
- Entscheidung: format tools: 0.50 → 0.48 (15 Posts, Wert 0.76); format schritte: 0.25 → 0.19 (11 Posts, Wert 0.07); format fehler: 0.24 → 0.33 (12 Posts, Wert 0.97); hook_stil fehler: 0.15 → 0.11 (4 Posts, Wert 0.00); hook_stil provokation: 0.12 → 0.09 (2 Posts, Wert 4.72); hook_stil kontrast: 0.34 → 0.37 (8 Posts, Wert 0.86); hook_stil mythos: 0.12 → 0.10 (4 Posts, Wert 0.12); hook_stil liste: 0.08 → 0.15 (5 Posts, Wert 0.65); hook_stil vorher-nachher: 0.08 → 0.06 (2 Posts, Wert 0.00); hashtag_gruppe nische_de: 0.33 → 0.35 (16 Posts, Wert 0.74); hashtag_gruppe nische_en: 0.39 → 0.40 (11 Posts, Wert 0.79); hashtag_gruppe lernen: 0.29 → 0.25 (10 Posts, Wert 0.33).
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.

### TikTok-Karussells, Wochenauswertung 2026-11-22
- Beobachtung: 58 gemessene Posts, Wachstumswert im Schnitt 0.43 je 100 Aufrufe; Follower 1611.
- Entscheidung: format tools: 0.48 → 0.50 (20 Posts, Wert 0.66); format schritte: 0.19 → 0.14 (18 Posts, Wert 0.04); format fehler: 0.33 → 0.36 (20 Posts, Wert 0.53); hook_stil fehler: 0.11 → 0.08 (6 Posts, Wert 0.00); hook_stil provokation: 0.09 → 0.23 (4 Posts, Wert 1.94); hook_stil kontrast: 0.37 → 0.30 (13 Posts, Wert 0.53); hook_stil mythos: 0.10 → 0.09 (7 Posts, Wert 0.26); hook_stil frage: 0.12 → 0.10 (10 Posts, Wert 0.19); hook_stil liste: 0.15 → 0.14 (7 Posts, Wert 0.46); hashtag_gruppe nische_de: 0.35 → 0.36 (24 Posts, Wert 0.50); hashtag_gruppe nische_en: 0.40 → 0.41 (17 Posts, Wert 0.55); hashtag_gruppe lernen: 0.25 → 0.23 (16 Posts, Wert 0.21).
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.

### TikTok-Karussells, Wochenauswertung 2026-11-29
- Beobachtung: 75 gemessene Posts, Wachstumswert im Schnitt 0.44 je 100 Aufrufe; Follower 1611.
- Entscheidung: format tools: 0.50 → 0.53 (27 Posts, Wert 0.77); format schritte: 0.14 → 0.11 (23 Posts, Wert 0.03); hook_stil fehler: 0.08 → 0.06 (6 Posts, Wert 0.00); hook_stil provokation: 0.23 → 0.26 (9 Posts, Wert 0.99); hook_stil kontrast: 0.30 → 0.28 (17 Posts, Wert 0.69); hook_stil mythos: 0.09 → 0.10 (8 Posts, Wert 0.36); hook_stil frage: 0.10 → 0.09 (11 Posts, Wert 0.22); hook_stil liste: 0.14 → 0.13 (11 Posts, Wert 0.29); hook_stil vorher-nachher: 0.06 → 0.07 (6 Posts, Wert 0.25); hashtag_gruppe nische_de: 0.36 → 0.35 (29 Posts, Wert 0.43); hashtag_gruppe nische_en: 0.41 → 0.40 (22 Posts, Wert 0.52); hashtag_gruppe lernen: 0.23 → 0.25 (23 Posts, Wert 0.40).
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.

### TikTok-Karussells, Wochenauswertung 2026-12-06
- Beobachtung: 96 gemessene Posts, Wachstumswert im Schnitt 0.44 je 100 Aufrufe; Follower 1611.
- Entscheidung: format schritte: 0.11 → 0.12 (30 Posts, Wert 0.20); format fehler: 0.36 → 0.35 (33 Posts, Wert 0.41); hook_stil fehler: 0.06 → 0.04 (6 Posts, Wert 0.00); hook_stil kontrast: 0.28 → 0.26 (21 Posts, Wert 0.54); hook_stil mythos: 0.10 → 0.15 (11 Posts, Wert 0.74); hook_stil liste: 0.13 → 0.12 (15 Posts, Wert 0.28); hook_stil vorher-nachher: 0.07 → 0.07 (6 Posts, Wert 0.24); hashtag_gruppe nische_de: 0.35 → 0.33 (37 Posts, Wert 0.36); hashtag_gruppe nische_en: 0.40 → 0.38 (30 Posts, Wert 0.44); hashtag_gruppe lernen: 0.25 → 0.29 (28 Posts, Wert 0.54).
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.

### TikTok-Karussells, Wochenauswertung 2026-12-13
- Beobachtung: 101 gemessene Posts, Wachstumswert im Schnitt 0.47 je 100 Aufrufe; Follower 1613.
- Entscheidung: format tools: 0.53 → 0.54 (36 Posts, Wert 0.79); format schritte: 0.12 → 0.13 (31 Posts, Wert 0.19); format fehler: 0.35 → 0.33 (34 Posts, Wert 0.39); hook_stil fehler: 0.05 → 0.04 (6 Posts, Wert 0.00); hook_stil provokation: 0.26 → 0.25 (14 Posts, Wert 0.70); hook_stil kontrast: 0.26 → 0.23 (23 Posts, Wert 0.49); hook_stil mythos: 0.15 → 0.18 (11 Posts, Wert 0.74); hook_stil liste: 0.12 → 0.15 (17 Posts, Wert 0.61); hashtag_gruppe nische_de: 0.33 → 0.30 (39 Posts, Wert 0.35); hashtag_gruppe nische_en: 0.38 → 0.36 (32 Posts, Wert 0.47); hashtag_gruppe lernen: 0.29 → 0.34 (29 Posts, Wert 0.67).
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.

### TikTok-Karussells, Wochenauswertung 2026-12-20
- Beobachtung: 101 gemessene Posts, Wachstumswert im Schnitt 0.47 je 100 Aufrufe; Follower 1612.
- Entscheidung: format tools: 0.54 → 0.55 (36 Posts, Wert 0.79); format fehler: 0.33 → 0.32 (34 Posts, Wert 0.39); hook_stil fehler: 0.05 → 0.04 (6 Posts, Wert 0.00); hook_stil provokation: 0.25 → 0.24 (14 Posts, Wert 0.70); hook_stil kontrast: 0.23 → 0.21 (23 Posts, Wert 0.49); hook_stil mythos: 0.18 → 0.20 (11 Posts, Wert 0.73); hook_stil liste: 0.15 → 0.16 (17 Posts, Wert 0.61); hashtag_gruppe nische_de: 0.30 → 0.28 (39 Posts, Wert 0.35); hashtag_gruppe nische_en: 0.36 → 0.35 (32 Posts, Wert 0.47); hashtag_gruppe lernen: 0.34 → 0.37 (29 Posts, Wert 0.67).
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.

### TikTok-Karussells, Wochenauswertung 2026-12-27
- Beobachtung: 101 gemessene Posts, Wachstumswert im Schnitt 0.47 je 100 Aufrufe; Follower 1612.
- Entscheidung: format tools: 0.55 → 0.56 (36 Posts, Wert 0.79); format fehler: 0.32 → 0.31 (34 Posts, Wert 0.39); hook_stil fehler: 0.05 → 0.04 (6 Posts, Wert 0.00); hook_stil kontrast: 0.21 → 0.19 (23 Posts, Wert 0.49); hook_stil mythos: 0.20 → 0.21 (11 Posts, Wert 0.73); hook_stil liste: 0.16 → 0.17 (17 Posts, Wert 0.61); hashtag_gruppe nische_de: 0.28 → 0.27 (39 Posts, Wert 0.35); hashtag_gruppe nische_en: 0.35 → 0.34 (32 Posts, Wert 0.47); hashtag_gruppe lernen: 0.37 → 0.40 (29 Posts, Wert 0.66).
- Nächster Test: aktive Slots 07:30, 12:15, 15:45.
