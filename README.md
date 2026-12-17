# site/ — Website liara-manifestation.com

Die öffentliche Website. **Nicht zu verwechseln mit `web/`** — das ist das
Flutter-Web-Scaffold und wird von `flutter build web` überschrieben. Dieser
Ordner hier wird von Flutter nicht angefasst.

## Inhalt

| Datei | Zweck | Pflicht wegen |
|---|---|---|
| `index.html` | Startseite | Marketing-URL (optional), Ziel der Footer-Links |
| `impressum.html` | Anbieterkennzeichnung | § 5 DDG |
| `datenschutz.html` | Datenschutzerklärung | App Store Connect (Pflichtfeld), Art. 13 DSGVO |
| `nutzungsbedingungen.html` | EULA + Abobedingungen + Gesundheitshinweis | Apple Schedule 2 |
| `support.html` | Kontakt + FAQ | App Store Connect (Pflichtfeld) |
| `en/` | englische Fassung derselben fünf Seiten: `index`, `privacy`, `terms`, `imprint`, `support` — Ziel der App für **jede** Nicht-Deutsch-Sprache | — |
| `style.css` | gemeinsames Stylesheet; Farben/Radien/Schatten 1:1 aus `lib/theme/app_theme.dart` (Burgund/Blush) | — |
| `assets/wordmark.png` | Wortmarke im Seitenkopf — **lokale Kopie** von `assets/images/wordmark.png` | — |
| `assets/favicon.png` | Tab-Icon und Apple-Touch-Icon (180 px, aus dem App-Icon) | — |
| `assets/og-image.png` | Vorschaubild beim Teilen (1200 × 630, Wortmarke + Tagline auf Blush) | — |
| `assets/screen-*.jpg`, `assets/en/screen-*.jpg` | je drei Produkt-Screenshots auf der Startseite (deutsche bzw. englische App) — siehe „Screenshots erneuern" | — |

## Die eine Regel

**Keine externen Ressourcen, kein JavaScript, keine Cookies.** Keine Google
Fonts, kein CDN, kein Analytics. Das ist kein Stilentscheid, sondern die
Grundlage dafür, dass die Zusagen in `datenschutz.html` (Abschnitt 3 und 8)
wahr sind — und dass die Seite ohne Consent-Banner auskommt.

Prüfung vor jedem Upload:

```bash
grep -rnE '(src|<link[^>]*href)="https?:' --include='*.html' . | grep -v 'rel="alternate"'   # muss leer sein
grep -rn '<script' --include='*.html' .                                                    # muss leer sein
```

Erlaubte Ausnahmen sind genau drei, und keine lädt im Browser des Besuchers
etwas nach:

1. `<a href="https://…">`-Textlinks (derzeit zwei, beide in den
   Nutzungsbedingungen: Apples Erstattungsformular in Abschnitt 6 und Apples
   Standard-EULA in Abschnitt 11). Ein Link überträgt nichts, solange niemand
   ihn anklickt.
2. `<meta property="og:image" content="https://liara-manifestation.com/…">` — eine
   absolute URL ist hier Pflicht, damit Messenger und soziale Netze das
   Vorschaubild auflösen können. Sie wird **serverseitig vom Crawler** geholt,
   nie von der Seite selbst. **Achtung:** diese URL ist die einzige Stelle, an
   der die Domain fest verdrahtet ist — bei einem Domainwechsel mit anpassen.
3. `<link rel="alternate" hreflang="…" href="https://liara-manifestation.com/…">`
   — sagt Suchmaschinen, welche Seite die andere Sprache ist. Google verlangt
   dafür absolute URLs; ein Browser lädt diese Links nicht. Auch sie hängen an
   der Domain.

Die Prüf-Greps oben schlagen auf alle drei bewusst nicht an.

## Die eingetragenen Angaben

Alle Platzhalter sind gefüllt. Die Regel bleibt: offene Angaben werden in
doppelte eckige Klammern gesetzt, und der Upload ist erst erlaubt, wenn das hier
nichts mehr findet (diese Datei schreibt die Klammern deshalb bewusst nirgends
wörtlich — sonst schlägt der Check auf sich selbst an):

```bash
grep -rn '\[\[' --include='*.html' .
```

| Angabe | Wert | Steht in |
|---|---|---|
| Anbieter | Julian Schäfer, Einzelunternehmer | Impressum, Datenschutz § 1, Nutzungsbedingungen § 1 |
| Anschrift | c/o Impressumservice Dein-Impressum, Stettiner Str. 41, 35410 Hungen | Impressum, Datenschutz § 1 |
| Kontakt | `support@liara-manifestation.com` | Impressum, Datenschutz § 1 + § 2, Support |
| Umsatzsteuer | Kleinunternehmer nach § 19 UStG (keine USt-IdNr.) | Impressum |
| Hosting | GitHub Pages (GitHub, Inc., USA) | Datenschutz § 3 |
| Supabase-Region | Frankfurt am Main, Deutschland (EU) | Datenschutz § 7 |
| Testphase | keine (seit November 2026 entfallen) — § 5 nennt deshalb keine | Nutzungsbedingungen § 5 |

Zwei Punkte hängen an Entscheidungen, die noch nicht gefallen sind:

- **Abo-Preis.** Nutzungsbedingungen § 5 ist bewusst **preisneutral** formuliert
  („Laufzeit, Preis und Abrechnungszeitraum werden dir vor dem Kauf im App Store
  angezeigt“). Das ist zulässig, weil Apple den Preis unmittelbar vor dem Kauf
  verbindlich ausweist — der Absatz darunter sagt genau das. Sobald das Produkt
  in App Store Connect steht, kann der konkrete Preis dort ergänzt werden; er
  muss dann **wortgleich** zu App Store Connect sein.
- **Das Postfach muss existieren.** `support@liara-manifestation.com` ist
  Pflichtkontakt nach § 5 DDG und Support-URL-Kontakt für App Store Connect —
  eine Weiterleitung auf ein gelesenes Postfach genügt, eine tote Adresse ist
  abmahnfähig.

**Zur c/o-Anschrift:** § 5 DDG verlangt eine ladungsfähige Anschrift. Genau dafür
ist ein Impressumsservice gemacht — Voraussetzung ist, dass der Dienst zur
Entgegennahme von Post und Zustellungen beauftragt ist und der Vertrag läuft.
Endet er, fällt die Grundlage der Angabe weg und die Adresse muss ersetzt werden.

## Lokal ansehen

```bash
python3 tools/site_preview.py   # aus dem Flutter-Projekt-Root, dann http://localhost:8080
```

`python3 -m http.server` reicht nicht mehr: die Links sind endungslos
(`/datenschutz`), und das löst nur GitHub Pages auf — `tools/site_preview.py`
macht genau diese eine Auflösung nach. Im Netzwerk-Tab darf ausschließlich
`localhost` auftauchen.

## Saubere URLs und Sprachen

Alle Links sind **Root-Pfade ohne Endung**: `/datenschutz`, `/en/privacy`,
`/assets/…`. GitHub Pages liefert für `/datenschutz` die Datei
`datenschutz.html` aus, und `/en/` die Datei `en/index.html`. Die Dateien
behalten deshalb ihre Endung — und die **alten `.html`-Adressen** funktionieren
weiter. Das ist Pflicht: ausgelieferte App-Versionen und App Store Connect
verlinken sie.

**DON'T** die Seiten nicht in Ordner umziehen (`datenschutz/index.html`): dann
wäre `/datenschutz.html` ein 404.

| Deutsch | Englisch |
|---|---|
| `/` | `/en/` |
| `/datenschutz` | `/en/privacy` |
| `/nutzungsbedingungen` | `/en/terms` |
| `/impressum` | `/en/imprint` |
| `/support` | `/en/support` |

Jede Seite verlinkt ihr Gegenstück im Kopf (`.lang`) und in den
`hreflang`-Angaben; `x-default` ist Englisch, weil alle Nicht-Deutsch-Sprachen
dort landen. Die englischen Rechtstexte sind **Lesefassungen** und sagen das
oben selbst — verbindlich ist die deutsche Fassung. Eine inhaltliche Änderung
an einem Rechtstext gehört deshalb immer in **beide** Dateien, samt
Stand-Datum. Saisonale Aktionen gibt es in der App nur auf Deutsch; die
englische Startseite zeigt statt dieser Karte die eigenen Affirmationen.

## Veröffentlichen

Ziel ist **GitHub Pages** (so steht es auch in der Datenschutzerklärung,
Abschnitt 3 — ein Hosterwechsel muss dort nachgezogen werden). Es gibt keinen
Build-Schritt, die Dateien werden 1:1 veröffentlicht.

Die **Custom Domain `liara-manifestation.com`** ist Pflicht, nicht Kosmetik: die
`og:image`-URL in jedem `<head>` ist absolut auf diese Domain verdrahtet und
zeigt unter einer `*.github.io`-Adresse ins Leere. Einzurichten über
Repository → Settings → Pages → Custom domain (legt die `CNAME`-Datei selbst an),
dazu der DNS-Eintrag beim Domain-Anbieter und „Enforce HTTPS“.

Die Links setzen voraus, dass der Hoster endungslose URLs auflöst (siehe
„Saubere URLs und Sprachen"). Bei einem Hosterwechsel ist das die erste Frage.

## Screenshots erneuern

Die drei Bilder der Startseite sind eine **Auswahl aus den Rohaufnahmen der
App-Store-Screenshots** — ohne Headline und Karte, weil die Seite den nackten
Screenshot mit eigenem Rahmen zeigt (`style.css`, `.shot`). Aufgenommen werden
sie ausschließlich über `tools/store_shots/capture.sh` (iPhone 17 Pro Max,
1320 × 2868, Rohaufnahmen in `build/store_shots/raw/`). Wie das Skript hinter
das Router-Gate kommt und warum es dafür temporär in `lib/` schreibt, steht in
`tools/store_shots/README.md`. **DON'T** dafür kein zweites Handverfahren
pflegen — die beiden Beschreibungen liefen sonst auseinander.

```bash
tools/store_shots/capture.sh              # alle Motive, oder z. B. `capture.sh categories`
node tools/store_shots/render.mjs         # Store-Bilder gleich mit nachziehen
```

Für die Website reichen drei Motive: `capture.sh streak categories category`.
Danach auf 580 px Breite skalieren (ergibt 580 × 1260 — so steht es in den
`width`/`height`-Attributen von `index.html`), alle drei als JPEG
(`sips --resampleWidth 580 -s format jpeg -s formatOptions 80 <quelle> --out <ziel>`).
Auch Home ist seit der Foto-Collage JPEG — als PNG war es über 500 KB.

| Rohaufnahme | Website-Datei |
|---|---|
| `02-streak.png` | `assets/screen-home.jpg` |
| `03-categories.png` | `assets/screen-categories.jpg` |
| `04-category.png` | `assets/screen-category.jpg` |

**Englische Bilder** (`assets/en/`): Die App folgt der Gerätesprache, also wird
der Simulator umgestellt, aufgenommen und wieder zurückgestellt:

```bash
UDID=BFD88FDB-7599-45C1-B8B4-3EBF046BCB38      # aus tools/store_shots/shots.json
xcrun simctl spawn $UDID defaults write -g AppleLanguages -array en-US de-DE
xcrun simctl spawn $UDID defaults write -g AppleLocale -string en_US
xcrun simctl shutdown $UDID                     # capture.sh bootet ihn neu
tools/store_shots/capture.sh streak categories category
# … skalieren wie oben, Ziel assets/en/ — danach zurück:
xcrun simctl spawn $UDID defaults write -g AppleLanguages -array de-DE en-DE
xcrun simctl spawn $UDID defaults write -g AppleLocale -string de_DE
xcrun simctl shutdown $UDID
```

Achtung: `capture.sh` schreibt in `build/store_shots/raw/` — die deutschen
Rohaufnahmen für die Store-Bilder vorher sichern. Aufgenommen wird mit einem
Debug-Build, der auch **unveröffentlichte** saisonale Aktionen zeigt; vor dem
Upload prüfen, dass das Home-Bild keine Aktion verrät, die noch nicht live
ist. Bei neuem Bildinhalt die `alt`-Texte in beiden `index.html` mitziehen:
sie beschreiben, was tatsächlich zu sehen ist.

## Verdrahtung in der App

Die Rechtstext-URLs liegen an **einer** Stelle: `lib/config/legal_config.dart`
(`LegalConfig.privacyPolicy` / `.terms` / `.imprint` und die `…En`-Fassungen,
alle unter `baseUrl`, ohne `.html`). Die Screens fragen
`privacyPolicyFor(sprache)` usw.: `de` bekommt Deutsch, jede andere
App-Sprache Englisch. `test/legal_links_test.dart` prüft Schema, Domain und
**dass zu jeder URL eine Datei in `site/` liegt** — wer hier eine Seite
umbenennt, bricht den Test.

Erledigt:

- `backup_prompt_screen.dart` nutzt `LegalConfig.privacyPolicy`. Der frühere
  Platzhalter zeigte auf `https://google.com` — ausgerechnet auf dem Screen, der
  die DSGVO-Einwilligung einholt. **DON'T** den Link dort nie wieder hinter eine
  `isEmpty`-Bedingung legen: ohne einsehbare Erklärung ist die Einwilligung
  nicht informiert.
- Profil → Abschnitt „Rechtliches" mit allen drei Links
  (`profile_screen.dart`, `_buildLegalCard`).

Noch offen (außerhalb des Repos):

- RevenueCat-Dashboard → Paywall-Footer: Datenschutz- und Terms-Link, je
  Sprache die passende Fassung.
- App Store Connect → in der **englischen** Lokalisierung Privacy-Policy-URL
  `https://liara-manifestation.com/en/privacy` und Support-URL
  `https://liara-manifestation.com/en/support`.
