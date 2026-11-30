# Molecular Biology Learning Lab — DNA & RNA

Ein **interaktives, eigenständiges Lernlabor** für Molekularbiologie: DNA, RNA, Replikation, Transkription, Translation, Mutationen und Zellbiologie.

Das Projekt entstand aus einer Schul-Lernhilfe und entwickelt sich zu einem frei erkundbaren Labor für Menschen mit und ohne biologisches Vorwissen. Sein Ziel ist **Verstehen durch Anschauen, Verändern und Experimentieren** — nicht eine kommerzielle Anwendung.

## Lernstationen

| Datei | Thema |
|---|---|
| [index.html](index.html) / [en.html](en.html) | Übersicht auf Deutsch / Englisch |
| [00_glossar.html](00_glossar.html) | Durchsuchbares Fachbegriffs-Glossar |
| [01_dna_rna.html](01_dna_rna.html) | DNA/RNA und molekulare Unterschiede in 3D |
| [02_replikation.html](02_replikation.html) | DNA-Replikation |
| [03_transkription.html](03_transkription.html) | DNA → RNA |
| [04_translation.html](04_translation.html) | mRNA → Aminosäuresequenz |
| [05_mutationen.html](05_mutationen.html) | Veränderungen an Sequenzen und ihre Folgen |
| [06_zellkarte.html](06_zellkarte.html) | Molekulare Abläufe im Zellkontext |
| [07_rna_typen.html](07_rna_typen.html) | Verschiedene funktionelle RNA-Typen |

## Nutzung

`index.html` im Browser öffnen oder das Repository mit GitHub Pages als statische Website veröffentlichen. Die Übersicht ist auf Deutsch und Englisch verfügbar; die sieben Lernstationen und das Glossar sind weiterhin deutschsprachig. Englische Links kennzeichnen das mit „DE“. Jede Lernstation ist eine separate HTML-Datei und lässt sich direkt aufrufen.

Die 3D-Darstellung verwendet Three.js über ein CDN und braucht beim ersten Laden eine Internetverbindung. Andere Kapitel sind ohne Server oder Backend nutzbar. Die Molekülbilder und Ablaufmodelle sind **didaktische Vereinfachungen**, keine atomistisch vollständigen wissenschaftlichen Simulationen.

## Technik und Gestaltung

- HTML, CSS, JavaScript, SVG und Three.js.
- Keine Benutzerkonten, keine Datenbank und kein erforderlicher Build-Prozess.
- Kapitelgestaltung: [lab-theme.css](lab-theme.css) und [lab-theme.js](lab-theme.js).
- Übersicht: [overview.css](overview.css), [overview.js](overview.js) und [overview-theme.js](overview-theme.js), mit Header, Sprachwahl und Hell-/Dunkelmodus nach dem Learning-Labs-Muster.
- Eigenes Doppelhelix-Zeichen und Favicon; lokale Liberation-Schriften. Quellen und Lizenzen stehen in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Hintergrund und Ausblick

Das Labor ist ein Mitglied einer geplanten Sammlung **unabhängiger Learning Labs** für unterschiedliche Wissensgebiete. Die gelegentliche Bezeichnung „LAB 03“ meint nur einen möglichen Lernweg von der frühen Erde über die Entstehung und Entwicklung des Lebens bis zum Menschen — keine Softwareabhängigkeit.

Weitere geplante Schritte: Grundlagen für Einsteiger, miteinander verbundene Experimente und verschiedene Erklärungstiefen.

Dieses Repository ist jetzt der eigenständige Hauptstand des Labors. Der bisherige Prototyp bleibt unter [dnarna-learning-test](https://github.com/philippklinz/dnarna-learning-test) als historischer Ausgangspunkt erhalten.

## Entwicklung

Arbeitsregeln für Coding-Agenten: [AGENTS.md](AGENTS.md). Diese Datei hält Lernziel, Fachgenauigkeit, technische Leitplanken und gewünschte Tests fest.

### Übersicht bearbeiten

Gemeinsames Markup liegt in `templates/overview.html`, Texte in `locales/de.json` und `locales/en.json`. Nach Änderungen `node tools/render-overview.mjs` ausführen und beide HTML-Ausgaben einchecken. Das Werkzeug erzeugt auch das Favicon aus `assets/molecular-biology-mark.svg`. Es dient nur der Redaktion: Die veröffentlichten HTML-Seiten benötigen weder Node noch einen Build.

Sprachlinks funktionieren ohne JavaScript. Mit JavaScript bleiben Abschnitt und explizit gewählter Darstellungsmodus beim Sprachwechsel erhalten; die Übersicht nutzt dafür einen URL-Parameter, keinen Browserspeicher. Die bestehende Kapitel-Navigation und ihre Darstellung bleiben eigenständig.

Prüfungen: `node tools/render-overview.mjs --check`; mit Playwright 1.56.1 und Chromium außerdem `node tests/overview-layout.mjs` sowie `node tests/overview-presentation.mjs`. Der GitHub-Actions-Workflow führt sie aus und stellt Desktop-/Mobilansichten als Screenshot-Artefakt bereit. Die Tests prüfen die Übersicht, keine wissenschaftliche Gültigkeit der Modelle und keinen vollständigen 3D-Betrieb.

## Lizenz

Dieses Repository steht unter der [GNU General Public License v2.0](LICENSE). Für eingebundene Bibliotheken gelten deren jeweilige Lizenzbedingungen.

## Modern Objectivity – praktisches Style-Kit

Die Lernstationen binden eine **lokale, unveränderte Kopie** des [Modern Objectivity Style Kit v0.1 (Draft)](https://philippklinz.github.io/modern-objectivity-style/) ein. Die Datei [modern-objectivity.css](modern-objectivity.css) entspricht dem [Referenz-Stylesheet](https://github.com/philippklinz/modern-objectivity-style/blob/main/styles/modern-objectivity.css), Quell-Blob `c6af71a8688b9001313d19a642e8f308fa463280` (GPL-2.0-only). `lab-theme.css` bildet die semantischen `--mo-*`-Tokens auf dieses Labor ab, einschließlich seines eigenen Hell-/Dunkelmodus. Die wissenschaftlichen Schaubilder behalten ihre fachspezifische Gestaltung. Für das Designsystem wird kein CDN benötigt.

Die Übersicht verwendet separat das aktuelle Starter-Kit unter `vendor/modern-objectivity-overview/`, Stand `18a78bc5509bf8407600e87c19b5825fbc6cbf63`. Die Kapitel behalten ihre bisherigen Stylesheets und Skripte.
