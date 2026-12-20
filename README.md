# Dart-Coach

Eine Trainings-App für Steeldarts – eine einzige HTML-Datei, läuft in jedem Browser und offline als installierbare Web-App.

## Trainingsplan
Zeit wählen (10, 20, 30, 45 oder 60 Minuten) und Schwerpunkt (Für dich, Ausgewogen, Scoring, Doppel & Finish, Treffsicherheit, Match-Praxis) – die App stellt die Übungen zusammen und startet sie nacheinander. Unter „Wissen“ gibt es einen Wochenplan mit wechselnden Schwerpunkten.

## Übungen
- **X01 solo** (301/501, Double oder Single Out): Average, First 9, Doppelquote, Finish-Vorschläge
- **Around the Clock** (ganzes Segment, nur Doppel oder nur Triple): 1–20 + Bull, gezählt werden die Darts
- **Bob's 27**: Doppeltraining D1 bis Bull
- **Checkout-Training**: 10 zufällige Finishes im gewählten Bereich, je 3 Aufnahmen
- **Scoring**: 10 Aufnahmen auf T20, T19, T18 oder Bull – Punkte pro Aufnahme und Trefferquoten
- **Shanghai** (1–7 oder 1–20), **Halve-It**, **Cricket-Triples** (Marks pro Runde), **Highscore** (8 oder 16 Aufnahmen)
- **Doppel-Drill**: 10 Runden auf deine schwächsten Doppel (aus der Statistik), Profi-Doppel oder zufällige
- **Finish-Leiter (121)**: geschafft → +1, nicht geschafft → −1, zehn Versuche
- **Ton-Jagd**: nur hohe Aufnahmen zählen (60+ / 100+ / 140+ / 180)
- **Zielwechsel**: T20 → T19 → T18 (oder bis T15), nur das Zielsegment zählt
- **501-Sprint**: 501 Punkte ohne Doppel sammeln, gezählt werden die Darts
- **Rest stellen**: mit 1 oder 2 Darts ein gutes Doppel stellen (Setup-Shots)
- **Lieblingsdoppel**: 30 Darts auf D16, D20, D8, D10, D18 oder Bull
- **Catch 40**: Finishes 61–100 in zwei Aufnahmen, Punkte nach Dartanzahl
- **Cricket solo**: 20–15 und Bull schließen, möglichst wenige Darts
- **JDC-Challenge** (vereinfacht): Shanghai 10–15, D1–Bull, Shanghai 15–20
- **Around the Clock mit Sprüngen**: Double +2, Triple +3

Die Trainingspläne mischen die Übungen pro Schwerpunkt jeden Tag neu (Taste „Neu mischen“) und wiederholen nichts, solange es andere Übungen gibt.

## Darts-Vergleich
Setups anlegen (z. B. gleiche Darts mit 30 mm und 40 mm Spitze), auswählen, womit du wirfst, und im A/B-Test (Reihenfolge A-B-B-A) vergleichen. Die Statistik zeigt pro Setup Ø T20, Doppelquote, Streuung und Tendenz in mm sowie Abpraller und sagt, ob der Unterschied größer als die normale Schwankung ist.

## Foto-Eingabe
Im Spiel „Foto der Aufnahme“: Claude erkennt die Darts auf dem Foto, du prüfst und übernimmst sie. Die Position fließt in Streubild und Tendenz (in echten Millimetern) ein. Am besten gerade von vorn fotografieren und die Darts nach jeder Aufnahme ziehen. Funktioniert nur, wenn die App in Claude läuft.

## Coaching & Analyse
- **Lupe** beim Antippen: gedrückt halten, zum genauen Punkt ziehen, loslassen
- **Coach-Feedback** nach jeder Einheit (Tendenz, Schwachstellen, Vergleich mit deinem Schnitt)
- **Doppel-Analyse** über alle Spiele und **Streubild** relativ zum Ziel
- **Level & Ziel-Average**, **Trainingskalender** (12 Wochen)
- **Finish-Quiz** zum Auswendiglernen, falsche Antworten kommen öfter
- **Ansager** (Sprachausgabe) und Bildschirm bleibt im Spiel an
- **Datensicherung** per Kopieren/Einfügen für den Gerätewechsel
- **Geführte 30-Minuten-Einheit**: vier Übungen nacheinander mit Zusammenfassung

## Bedienung
Würfe auf der Scheibe antippen oder auf das Tastenfeld umschalten. „Zurück“ nimmt den letzten Dart zurück.
Statistik und Einstellungen werden im Claude-Konto gespeichert (in der Claude-App, über die Speicher-Funktion für Artifacts), sonst lokal im Browser. Eine unfertige Übung lässt sich beim nächsten Öffnen fortsetzen, abgebrochene Übungen können gespeichert werden.
Im Bereich „Wissen“ gibt es einen Finish-Rechner (2–170), Technik-Tipps und einen 30-Minuten-Trainingsplan.

## Starten
`index.html` im Browser öffnen – oder das Repo per GitHub Pages hosten und auf dem Handy „Zum Startbildschirm hinzufügen“.
