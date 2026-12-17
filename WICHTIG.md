# WICHTIG – Siles Island

Diese Datei liest jeder Claude-Account **vor jeder Arbeit** an Siles Island – und trägt danach unter „Zuletzt gemacht“ ein, was er gemacht hat.

## Regeln für BEIDE Claude-Accounts (gilt für alle Spiele von Erdal / GitHub „Silescrow“)
Erdal arbeitet gleichzeitig mit **zwei Claude-Pro-Accounts** an seinen Spielen. Ihr arbeitet zusammen – diese Datei ist euer gemeinsames Gedächtnis. Mit Erdal immer **Deutsch** reden.

**Aufbau – jedes Spiel hat genau zwei Repos:**
- **Spiel-Repo** (Name + „Github“, z. B. SilesmonGithub): Version zum Spielen über GitHub Pages `https://silescrow.github.io/[Repo-Name]/`, nur die nötigen Spieldateien, Hauptdatei immer `index.html`.
- **Backup-Repo** (nur der Name, z. B. Silesmon): alle Dateien in **denselben 10 Ordnern bei JEDEM Spiel** (leere Ordner mit LIESMICH.md „noch leer“; Besonderes in Unterordnern; Namen mit Punkt, Leerzeichen, echten Umlauten; Dateinamen mit Leerzeichen statt Unterstrichen):
  `01. Hauptmenü und App` · `02. Spielplan und Texte` · `03. 3D Modelle` · `04. Figuren` · `05. Bilder und Grafiken` · `06. Icons und Symbole` · `07. Musik` · `08. Geräusche und Stimmen` · `09. Alt und Reserve` · `10. Alle Versionen` (**nur die neueste Version** – neue hochladen, die vorige dort löschen). Dazu README.md mit Übersicht und Spielplan in `02.`
- **PC-Fassung** (nur Siles Empire): liegt seit 17.12.2026 **im Spiel-Repo SilesEmpireGithub, Ordner `PC-Fassung/`** (das Repo SilesEmpireDesktop gibt es nicht mehr). GitHub baut bei **jeder Spiel-Änderung automatisch** den Windows-Installer (`.github/workflows/pc-fassung.yml`, Releases) – **immer dieselbe Version wie das Spiel** (VER in index.html), nichts extra eintragen. Original-Modelle kommen 1:1 aus dem Backup (`PC-Fassung/hd_map.txt`). Unter Releases liegt nur das neueste. Online spielen PC und Handy zusammen, wenn die Version gleich ist.

**Spiele:** Siles Empire (SilesEmpireGithub + Siles-Empire) · Silesmon (SilesmonGithub + Silesmon) · Silescrow Cup (SilescrowCupGithub + Silescrow-Cup) · Siles Island (SilesIslandGithub + Siles-Island). **Spiele nie mischen.**

**Arbeitsweise:**
1. Vor jeder Änderung den **neuesten Stand aller Repos des Spiels holen**, diese Datei lesen und die aktuelle Version prüfen. **Nichts überschreiben, nichts löschen, kein Force-Push.** (Einzige Ausnahme: die vorige Version in „10. Alle Versionen“.)
2. Hat sich kurz vorher etwas geändert (vom anderen Account), **Erdal zuerst Bescheid geben**, was neu ist.
3. Bei jedem Update die **Version einen Schritt erhöhen** (Siles Empire und Siles Island in 0,1-Schritten, Silesmon und Silescrow Cup in 0,01-Schritten – die aktuelle Version steht unten).
4. Bei jedem Update **beide Repos** aktualisieren: Spiel im Spiel-Repo, Backup im Backup-Repo (neue Version in „10. Alle Versionen“ hochladen und die vorige dort löschen, README und Spielplan anpassen).
5. **Nach jeder Arbeit unten bei „Zuletzt gemacht“ eintragen** (Datum, Uhrzeit, Version, was geändert wurde, was als Nächstes kommt) – in BEIDEN Repos des Spiels die gleiche WICHTIG.md.
6. Ein neues Spiel bekommt von Anfang an genau diesen Aufbau.

---

## Entwicklungsstand Siles Island (Stand 17.12.2026)
**Aktuelle Version: V 2.9 · nächste: V 3.0** (Schritte +0.1, Dateiname „Siles Island vX.Y.html“, Version im Ladebildschirm und Hauptmenü) · Spiel: https://silescrow.github.io/SilesIslandGithub/

3D-Survival-Spiel fürs Handy im Browser (eine HTML-Datei, ca. 48 MB), Vorbild ARK Survival Ascended (Name ohne „Ark“ wegen der Marke). Siles wacht auf einer Insel auf und trifft Dinos. Community: meist 12–14-jährige Jungs, Infos per WhatsApp.

**Schon im Spiel:** Insel in 3D mit Siles, Grundsachen zum Überleben (Natur, Essen, Waffen/Werkzeuge, Bauteile, Einrichtung – passend zu den Backup-Ordnern), Musik, Hauptmenü; Admin-Menü mit Passwort.

**Langfristiger Plan:** 30 verschiedene Dinos zähmen, Basen bauen und geschützt überleben, aufsteigen, eigener Clan, Kämpfe gegen andere Clans; später Google Play Store.

⚠️ Das Spiel-Repo wurde am 24./25.10. nach v2.9 noch zweimal geändert („Update index.html“, ohne Beschreibung; Titel zeigt weiter „V 2.9“). Beim nächsten Update prüfen, ob die Datei in „10. Alle Versionen“ diesen Stand hat.

## Zuletzt gemacht (neueste oben)
- **17.12.2026, 19:20 – Regel angepasst:** Jedes Spiel hat genau 2 Repos. Die PC-Fassung von Siles Empire liegt jetzt im Spiel-Repo SilesEmpireGithub (Ordner PC-Fassung/), SilesEmpireDesktop gibt es nicht mehr. An diesem Spiel nichts geändert.
- **17.12.2026, 12:45 – Aufgeräumt (Wunsch von Erdal: nichts Unnötiges, nur Doppeltes und Ersetztes gelöscht, nichts für spätere Epochen):** doppelte Bilder in „01. Hauptmenü und App“ gelöscht: „Hauptmenü Hochformat Variante 2“, „Hauptmenü Querformat Variante 2“ (identisch mit dem Original) und „Cover Siles Island Hochformat“ (= Ladebildschirm.png).
- **17.12.2026, 12:35 – „10. Alle Versionen“: nur noch die neueste Version** (Wunsch von Erdal: weniger Dateien, die letzte Version ist die wichtigste). Regel bei allen Spielen angepasst: neue Version hochladen, die vorige dort löschen.
- **17.12.2026, 12:30 – Backup auf die einheitlichen 10 Ordner umgestellt** (bei allen Spielen gleich: 01. Hauptmenü und App · 02. Spielplan und Texte · 03. 3D Modelle · 04. Figuren · 05. Bilder und Grafiken · 06. Icons und Symbole · 07. Musik · 08. Geräusche und Stimmen · 09. Alt und Reserve · 10. Alle Versionen). Dateien nur verschoben (und einige Namen mit echten Umlauten), nichts gelöscht; README-Ordnertabelle neu. Am Spiel nichts geändert.
- **17.12.2026** – WICHTIG.md angelegt (gemeinsame Regeln für beide Accounts). Am Spiel nichts geändert.
- **15.12.2026** – Backup neu sortiert: 10 Ordner mit Punkt, Leerzeichen, Umlauten (z. B. „03. Waffen Werkzeuge“, „10. Alle Versionen“ – vorher „Spielversionen“), Dateinamen mit Leerzeichen; in „10. Alle Versionen“ nur Siles Island v2.9; alter Verlauf zusammengefasst.
- **24./25.10.2026** – index.html im Spiel-Repo noch zweimal geändert (ohne Beschreibung).
- **22.10.2026 – V 2.9:** Siles Island v2.9 online.
