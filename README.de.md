# LotM - Beyonder Pathways

<!-- langbar -->
[한국어](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Español (Latinoamérica)](README.es-419.md) · [Português (Brasil)](README.pt-BR.md) · **Deutsch** · [Français](README.fr.md)
<!-- /langbar -->

**Nexus Mods**: https://www.nexusmods.com/baldursgate3/mods/27466 · **Issues**: [BG3ModProject_LOTM-Beyonder-Pathways/issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) · **Discussions**: [BG3ModProject_LOTM-Beyonder-Pathways/discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)

> **Inoffizielle Fan-Mod.** Keine Verbindung zu den Rechteinhabern von 诡秘之主 (*Lord of the Mysteries*, Autor 爱潜水的乌贼, China Literature). Kostenlos und nichtkommerziell verbreitet (eine Beschreibung der Verbreitung, keine Lizenzbedingung).

Bringt die 22 Beyonder-Pfade aus *Lord of the Mysteries* nach Baldur's Gate 3. Jede Klasse kann einen Trank brauen und trinken, ein Beyonder werden und von Sequenz 9 bis 3 aufsteigen.

- Tränke: Rezeptur + Hauptzutat (oder Beyonder-Charakteristik) + Nebenzutat → im Alchemie-Fenster brauen → trinken
- Aufstieg: den aktuellen Trank verdauen (lange Rasten, Pfadfähigkeiten einsetzen), dann den Trank der nächsten Sequenz trinken
- Spiritualität (Ressource für Fähigkeiten), geistige Gesundheit und Wahnsinn, körperliche Veränderungen je Pfad, Bücher in der ganzen Welt (die Regeln werden in der Welt erklärt)
- Beyonder unter den Vanilla-Gegnern: 15 Bosse sind feste Beyonder. In Fraktionsgruppen ist der Anführer (höchste Stufe) immer ein Beyonder, von den übrigen Mitgliedern 10 % (pro Gegner fest). Anführer ab Stufe 17 bis Sequenz 4
- Sechs Zutatenläden: Händler am Eingang des Smaragdhains und Alchemist in der Myconidenkolonie (Sequenzen 9–8), Harfner-Quartiermeisterin im Gasthaus "Zum letzten Licht" und Araj in den Türmen des Mondaufgangs (7–6), Danthelons Tanzende Axt und Zaubererzubehör (5–3) verkaufen Haupt- und Nebenzutaten (keine Rezepturen)
- Besiegte Beyonder hinterlassen ihre Beyonder-Charakteristik; wirke Mit Toten sprechen auf die Leiche, um die Rezeptur dieser Sequenz zu erfahren
- Fähigkeitswachstum: Alle Pfadfähigkeiten werden mit jeder Stufe etwas stärker (Schaden +1 alle 2 Stufen) und mit jeder neuen Sequenz deutlich (Zusatzschaden, +1 Runde Dauer, +1 SG). Ein "↑" im Tooltip bedeutet, dass der Wert vom Startwert aus steigt
- Mystische Werkstatt: Handwerker des Gelehrten-Pfads (Sequenz 6) erhalten eine Kiste der Mystischen Werkstatt (auch bei der Harfner-Quartiermeisterin in Akt 2 erhältlich). Lege Zutaten und einen Grundgegenstand hinein und nutze Werkstatt betreiben, um ein passendes Rezept herzustellen (Talisman, Ritualmaterial, Pfadausrüstung oder versiegeltes Artefakt); übrige Materialien bleiben erhalten
- **Wiki**: [Deutsch](wiki/de/Home.md) und 9 weitere Sprachen — Pfade, Sequenzen, Zutaten und Läden, Fähigkeiten, Beyonder-Gegner, Fundorte versiegelter Artefakte und Schriftstücke (**Spoiler**)

## Spoilerwarnung
Namen von Pfaden und Sequenzen, Trankzutaten, versiegelte Artefakte und Buchtexte stammen direkt aus dem Roman. Wer ihn noch liest: Die Namen der hohen Sequenzen (5–3) sowie `wiki/` enthalten späte Handlung. Einige Vanilla-Bosse tragen Beyonder-Charakteristiken, daher werden auch Teile der Handlung von Baldur's Gate 3 verraten.

## Voraussetzungen
- **Einzelspieler.** Mehrspieler ist ungetestet.

| Art | Name | Grund |
|---|---|---|
| Erforderlich | [BG3 Script Extender](https://github.com/Norbyte/bg3se) v20+ | Kernregeln: Trankwirkungen (Fähigkeiten verleihen), Wahnsinn, Fähigkeiten mit TP oder geistiger Gesundheit bezahlen |
| Erforderlich | [ImprovedUI](https://www.nexusmods.com/baldursgate3/mods/366) (für Patch 8 eine unterstützende Version oder ein Fork) | Mod-Symbole wie die Hintergrundsymbole bei der Charaktererstellung. Ohne sie bleiben sie leer |
| Kompatibel (optional) | UnlockLevelCurve - Level 13-20 | Erreicht die empfohlenen Stufen (14/17/20) der hohen Sequenzen (5/4/3) |

- UnlockLevelCurve ist keine Abhängigkeit. Ohne die Mod kann jede Sequenz getrunken werden, aber unter der empfohlenen Stufe steigt das Risiko des Kontrollverlusts. Ladereihenfolge zusammen: UnlockLevelCurve → diese Mod.

### Ohne Script Extender
Das Spiel startet, aber der Großteil der Mod funktioniert nicht.
- Ein Trank verleiht keine Fähigkeiten (man wird kein Beyonder)
- Die Untermenüs der Hintergründe (Glaubensbekenntnis, Erwachen, Beitritt zu einer Versammlung usw.) erscheinen nicht
- Bei zu wenig Spiritualität kann nicht mit TP oder geistiger Gesundheit bezahlt werden — die Kosten werden nur angezeigt und abgezogen, ohne genug kann nicht gewirkt werden
- Beschwörungen belegen keine Spiritualität
- Die Kiste der Mystischen Werkstatt läuft nicht (keine Herstellung)
- Langfristiger Wahnsinn fügt nur eine feste Stufe hinzu; keine Verschlimmerung, kein dauerhafter Wahnsinn
- Bücher erscheinen nicht in der Welt (nur bei Händlern)
- Vanilla-Gegner werden keine Beyonder, und Mit Toten sprechen verrät keine Rezepturen

## Installation
- **Mod-Manager (empfohlen)**: über den Mod-Manager im Spiel (mod.io) oder den BG3 Mod Manager herunterladen und aktivieren.
- **Manuell**: `LotM_BeyonderPathways.pak` nach `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods` legen und in einem Mod-Manager aktivieren.
- Ein neues Spiel wird empfohlen.

## Deinstallation · Spielstandkompatibilität
- Wird die Mod mitten im Durchgang entfernt, können Spielstände mit ihren Fähigkeiten, Zuständen oder Gegenständen beschädigt werden oder beim Laden hängen. Nur für neue Spiele entfernen.
- Ändert sich der Mod-Ordnername (`MOD_FOLDER`), ändert sich die Mod-UUID und **ältere Spielstände funktionieren nicht mehr.** In dieser Version wurde er von `SeerPathway` zu `LotM_BeyonderPathways` geändert, daher sind Spielstände alter Testversionen nicht nutzbar.
- Beende das Spiel über Spiel beenden im Menü. Erzwungenes Schließen kann beim nächsten Start das Hauptmenü hängen lassen oder Mods deaktivieren.

## Sprachen
- Text im Spiel: Koreanisch (Original), Englisch, Chinesisch (vereinfacht), Chinesisch (traditionell), Russisch, Spanisch, lateinamerikanisches Spanisch, brasilianisches Portugiesisch, Deutsch, Französisch. Die Übersetzungen entstanden mit KI und wurden mit der offiziellen BG3-Terminologie abgeglichen, aber nicht von Muttersprachlern geprüft.
- Andere BG3-Sprachen (Italienisch, Polnisch, Japanisch, Türkisch, Ukrainisch) zeigen Englisch. Fehlt eine Zeile, wird in dieser Reihenfolge ausgewichen: die Sprache → eine nahe Sprache (lateinamerikanisches Spanisch → Spanisch, traditionell → vereinfacht) → Englisch → Koreanisch.
- Meldungen des Script Extender nutzen dieselben Textdateien und folgen neuen Übersetzungen.

## UI-Überschreibungen · Konflikte mit anderen Mods
Um die Kategorie "Beyonder-Tränke" im Alchemie-Fenster einzufügen, überschreibt die Mod 2 Vanilla-UI-Dateien vollständig:
- `Public/Game/GUI/Library/CharacterSheetTemplates_k.xaml`
- `Mods/MainUI/GUI/Pages/AlchemyPanel_c.xaml`

Mit UI-Mods, die dieselben Dateien ändern (Überarbeitungen von Charakterbogen oder Alchemie), gilt nur die Datei der Mod, die in der Ladereihenfolge später steht. Steht diese Mod später, verschwinden die Änderungen der anderen Mod an diesen Fenstern; steht sie früher, ist die Kategorie "Beyonder-Tränke" unsichtbar (Tränke lassen sich weiter über die Liste "Tränke" brauen). Die UI-Dateien werden aus der beim Bauen extrahierten Spielversion erzeugt; ändert ein Spielupdate diese Fenster, muss eventuell neu extrahiert und gebaut werden.

## Bekannte Probleme
- Mehrere gleichzeitige Meldungen erscheinen nacheinander im Abstand von 4,5 Sekunden (verhindert, dass das Meldungsfenster des Spiels einfriert).
- Ohne Script Extender gibt es keine Materialien für versiegelte Artefakte (Charakteristiken der Sequenz 5). Weitere Quellen für Kuriositäten und versiegelte Artefakte sind geplant.
- Es gibt keine Einführung im Spiel (Startgegenstände, Tutorial). Dieses README und die Bücher in der Welt dienen als Anleitung.
- Nach einem Absturz bitte `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Script Extender\LotM_trace_prev.txt` (das Mod-Protokoll direkt vor dem Absturz, beim nächsten Start geschrieben) an den Fehlerbericht anhängen. Die Datei gibt es nur mit Script Extender.

## Feedback · Fehler melden
- Fehlerberichte, Vorschläge, Übersetzungskorrekturen: [GitHub Issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) — Formular wählen, es fragt das Nötige ab
- Fragen und freies Feedback: [GitHub Discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)
- Nach einem Absturz bitte `LotM_trace_prev.txt` anhängen (siehe Bekannte Probleme).
- Kommentare auf der Nexus-Seite sind ebenfalls willkommen.

Jede Sprache ist willkommen. Alles wird bei der Vorbereitung der nächsten Version gelesen; Entscheidung und Ergebnis werden im Issue vermerkt.
