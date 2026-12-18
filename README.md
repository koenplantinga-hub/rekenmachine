# Numera – de web-software

Alles hier is gewone HTML, CSS en JavaScript zonder build. Open `index.html` via een webserver
(bijvoorbeeld `python3 -m http.server`) en het werkt in elke browser. In de Android-app staat deze map
in `app/src/main/assets/www/` (of wordt ze van een URL geladen).

## Drie modi

| Modus | Wat |
|---|---|
| **Rekenmachine** | Echte wetenschappelijke rekenmachine op het groene LCD. |
| **AI (LCD)** | AI-chat op het LCD. Scherm gedimd. Typen met de toetsen (ALPHA = letters). |
| **AI (donker)** | De gewone donkere chat-UI (bubbels, gewoon lettertype, vet en lijstjes), ook alleen in het LCD-venster en bediend met de toetsen. Eigen helderheid. Antwoorden mogen iets langer. |

Wisselen: toets **MENU** (op het LCD). De app start in de laatst gebruikte modus. **MENU → 4 = Games** (zie hieronder).
Al het andere op het scherm buiten het venster blijft zwart: er is geen schermvullende UI meer.

## Toetsen in de twee AI-modi (LCD en donker)

* In de donkere modus krijgt alleen de eerste letter van een zin een hoofdletter.
* ALPHA staat standaard aan: de 24 toetsen met een letter erboven geven letters (volgens de gekozen letterindeling), `.` = `?`. De kop toont `ALPHA` zolang het aan staat; een tik op ALPHA zet het aan/uit.
* ALPHA uit: de toetsen geven de tekens die erop staan (`sin(`, `√`, `(`, `)`, `π` enz.) en cijfers.
* **`7`, `8` en `9` zijn met ALPHA aan samen de spatiebalk** (drie grote toetsen naast elkaar). Eén tik = spatie. **Ingedrukt houden** (ongeveer 0,4 seconde) maakt van de spatie het cijfer. Met ALPHA uit zijn het gewoon cijfers. Een spatie aan het begin of direct na een spatie wordt genegeerd. `0` geeft met ALPHA aan ook een spatie, zonder ALPHA een 0.
* **Het antwoord begint bovenaan**: na het versturen blijft het scherm op de bovenkant van het antwoord staan (het schuift niet mee naar beneden terwijl het binnenkomt). Zelf scrollen (vinger, ▲▼) zet dat vast-staan uit.
* `=` verstuurt, `DEL` wist een teken, `AC` wist de invoer (daarna een foto), `ON` begint een nieuwe chat.
* **`SHIFT` in de AI-modi**: kort tikken = meteen terug naar de gewone rekenmachine, vanaf elk scherm (verborgen thuisknop; het gesprek blijft bewaard, de AI-modus kies je weer via MENU). Ingedrukt houden (ongeveer 0,5 seconde) opent de camera: `=` neemt een foto, `AC` stopt. In de rekenmachine zelf is SHIFT gewoon de SHIFT-toets. De foto gaat mee met de volgende vraag (zonder tekst: "Beantwoord de vraag op de foto.").
* `▲▼` scrolt het antwoord. In het venster zelf scrollen kan ook gewoon met een vinger.
* Alles wat **op het LCD** staat bedien je ook door het aan te raken, zie *Aanraken in het schermpje* hieronder.

## Games (MENU → 4)

17 games die in het LCD-venster draaien: **Dino-run, Flappy vogel, Pac-Man, Pong, Snake, Blokken** (vallende blokken), **Breakout, Invaders, Asteroids, 2048, Mijnenveger, Racer, Helikopter, Stapelen, Lichtfietsen** (tron), **Mol meppen** en **Snelrekenen**.
Een deel staat standaard in rekenmachinestijl (groen LCD met pixelraster), een deel in kleur; **×10ˣ** wisselt per game tussen de twee en de app onthoudt je keuze.

Bediening, overal hetzelfde en **zonder de kleine pijltjes**:

| Toets | In een game |
|---|---|
| `8` `2` `4` `6` | omhoog, omlaag, links, rechts (zoals een numeriek toetsenblok) |
| `5` of `=` | actie: springen, schieten, draaien, laten vallen, starten |
| `0` | tweede knop (vlag, bewaren, hyperruimte) |
| `DEL` | pauze |
| `AC` / `MENU` | pauze, nog een keer = terug naar de lijst |
| `×10ˣ` | LCD- of kleurstijl |
| `SHIFT` | verborgen thuisknop: meteen de gewone rekenmachine |

Vasthouden werkt (hoger springen in Dino, turbo in Racer, stijgen met de helikopter, batje bewegen).

**Ook op het scherm te spelen** (handig zonder hoes, of als de toetsen even niet lekker liggen); het titelscherm van elke game noemt het:
* **Vegen** = richting in Pac-Man, Snake, 2048, Lichtfietsen en Racer (omhoog/omlaag; vinger stil vasthouden = turbo). In Blokken: vegen = schuiven, tik = draaien, omlaag vegen = laten vallen, omhoog = bewaren.
* **Tikken / vasthouden** = actie in Dino (omlaag vegen = bukken), Flappy, Helikopter en Stapelen.
* **Slepen**: het batje in Breakout (tik = afschieten) en Pong, het kanon in Invaders (vinger erop = ook schieten). In Asteroids draait het schip naar je vinger, lang vasthouden = gas, tik = schieten.
* **Op de plek tikken**: een mol in Mol meppen, een vakje in Mijnenveger (lang drukken = vlag).
* Rechtsboven in de hoek tikken = pauze/terug. Snelrekenen gaat alleen met de cijfertoetsen.
Bijzonder: in **Mol meppen** zijn de 9 holen de toetsen `7 8 9 / 4 5 6 / 1 2 3`, in **Snelrekenen** typ je het antwoord met de cijfers (`.` wist), in **Pong** speelt een tweede speler mee met `9`/`3`, en in **Blokken** draait `7` andersom.
Elke game toont eerst een titelscherm met de bediening; records worden per game bewaard (Mijnenveger: snelste tijd) en staan in de lijst.
In de lijst: `8`/`2` (of ▲▼) kiezen, `5` of `=` starten, of tik op een game.

## Sneller typen: letterindeling en autocorrectie

* **Letterindeling** (MENU → 9 → 2, of Alle instellingen): de 24 letters op de functietoetsen (4×6) plus de letters op ×10ˣ en Ans.
  De indelingen staan in `js/geometry.js` (`LAYOUTS`) en in `achtergrond2.py` (stickers); houd ze gelijk.
  * **Klinkers bovenaan** (standaard): rij 1 = A E I O U Y, rij 2 = D L N R S T (de meest gebruikte medeklinkers),
    rij 3 = B C F G H J, rij 4 = K M P V W Z; ×10ˣ = X, Ans = Q.
  * **Alfabet**: A–X in rijen van zes, ×10ˣ = Y, Ans = Z (de eerste versie).
  * **QWERTY-volgorde**: de letters in toetsenbordvolgorde, in rijen van zes.
  * **QWERTY (compact)**: elke letter staat in dezelfde rij als op een echt toetsenbord, van links naar rechts in toetsenbordvolgorde. Rij 1 = E R T U I O (bovenste toetsenbordrij), rij 2 = A S D G H L (middelste), rij 3 = Z C V B N M (onderste). De minder gebruikte letters staan in rij 4 (W Y P F J K); ×10ˣ = X, Ans = Q. Volgens de woordenlijst staat zo ongeveer 91% van de aanslagen in de juiste rij (bij QWERTY-volgorde 45%).
  Dezelfde letters gelden in de rekenmachine met ALPHA.
* **Autocorrectie** (`js/autocorrect.js` + `js/words.js`, uit te zetten onder MENU → 9 → 3): als je een spatie of leesteken typt, verbetert hij het woord ervoor, maar alleen als hij het zeker weet.
  Hij kijkt naar: een naburige toets geraakt (volgens de gekozen letterindeling), twee letters omgewisseld, bij langere woorden een toets overgeslagen, te veel of dubbel ingedrukt.
  Woorden die bestaan (lijst van 72.000 woorden in een Bloom-filter, plus alles wat jij zelf gebruikt), woorden korter dan 4 letters en woorden met cijfers laat hij met rust.
  **DEL** direct na een verbetering zet het oorspronkelijke woord terug en onthoudt dat het goed was. Op de tests van `build_words.py`/`js/autocorrect.js`:
  ongeveer 96% van de buurtoetsfouten wordt hersteld; ongeveer 4-5% van echt zeldzame woorden (namen) wordt ten onrechte aangepast.
  Wat je verstuurt wordt onthouden (`numera.words`) en daarna met rust gelaten; wissen kan via Alle instellingen → Geleerde woorden wissen.
  Er is geen suggestiebalk meer. De woordenlijst maak je opnieuw met `python3 build_words.py` (nodig: `pip install wordfreq`).
* Tijdens het typen wordt alleen de invoerregel bijgewerkt, niet het hele scherm.

## Aanraken in het schermpje

Aanrakingen binnen het LCD-venster worden **niet** aan een toets gekoppeld, maar gaan gewoon naar de pagina. Daardoor kun je alles wat je op het LCD ziet aantikken:

* **Menu**: tik op een rij om hem uit te voeren (of aan/uit te zetten). Het menu scrolt met een vinger. Rijen met een waarde (helderheid, lettergrootte, venster, letters) hebben **-** en **+**: één tik is één stap, ingedrukt houden herhaalt en gaat steeds sneller. **X** (of **TERUG** in het submenu) rechtsboven sluit.
* **Camera**: tik op het beeld of op **FOTO** om te fotograferen, **STOP** om te stoppen.
* **Kalibreren / toetstest**: **STOP** rechtsboven stopt; tik in het venster = toets overslaan.
* **▲ ▼** rechtsboven in de kop scrollen het antwoord of de berekeningen.

De toetsen (▲▼◀▶, `=`, cijfers) werken in het menu nog net als vroeger, maar zijn niet meer nodig.

## Hoe aanraking naar toetsen gaat

Het telefoonscherm voelt de aluminiumtape onder elke toets. Aanrakingen **buiten** het LCD-venster worden aan de
dichtstbijzijnde van de 52 toetsen gekoppeld; aanrakingen **in** het venster gaan gewoon door (scrollen).


* Standaardposities komen uit het ontwerp (`js/geometry.js`, alles in mm).
* **Kalibreren** (MENU → 7): elke toets 2 keer indrukken, de app onthoudt de echte plek. Doe dit één keer met de telefoon in de hoes. Tik op het LCD-venster om een toets over te slaan.
* **Toetstest** (MENU → 8): toont welke toets herkend wordt en hoe ver de aanraking ernaast zat.
* **Weergave en typen** (MENU → 9): **Letters** (de letterindeling, - en +), **Autocorrectie** aan/uit, **Toetsen op scherm** (tekent alle toetsen op de telefoon, om zonder hoes te gebruiken; dan staat de helderheid op normaal), lettergrootte, het venster verschuiven of vergroten in stapjes van 0,1 mm (- en +), rood kader om het venster en toetszones zichtbaar maken. Helderheid staat in MENU → 6 (per modus apart).
* **Alle instellingen** (laatste rij van het menu): een schermvullende pagina met sliders, systeemprompts en (in de browser) API-sleutel. Die pagina is alleen aan te raken met de telefoon **uit** de hoes.

## Bestanden

```
index.html        structuur
css/style.css     LCD- en donker thema, simulator
js/geometry.js    maten van hoes, venster en alle toetsen (mm) + omrekenen naar pixels
js/calc.js        rekenmachine-engine (testbaar in node: UMD)
js/ai.js          verbinding met Google Gemini (brug, directe API of demo)
js/autocorrect.js autocorrectie (woordcontrole, verbeteren, leren van wat je verstuurt)
js/games.js       de games: speler (canvas in het LCD, LCD- of kleurstijl, pauze, records) en 17 games
js/words.js       woordenlijst + Bloom-filter voor de autocorrectie (gegenereerd)
js/app.js         modi, menu, kalibratie, camera, instellingenpagina, simulator
fonts/VT323-Regular.ttf   LCD-lettertype (SIL OFL)
```

## Contract met de Android-app (`window.NumeraNative`)

De AI is **Google Gemini**. Als `window.NumeraNative` bestaat, gebruikt de web-code de app voor alles waar een sleutel of het systeem bij komt kijken.
De sleutel verlaat de app nooit.

| Aanroep (web → app) | Betekenis |
|---|---|
| `hasApiKey(): boolean` | Is er een Gemini API-sleutel ingesteld? |
| `getModel(): string` | Het ingestelde model (standaard `gemini-3.8-flash`). De web-code gebruikt dit om te bepalen of `thinkingConfig` meegestuurd mag worden. Mag ontbreken. |
| `version(): string` | Versie van de app. |
| `openSettings()` | Opent het instellingenscherm van de app (sleutel, model, code, URL). |
| `setBrightness(level: float)` | 0.0–1.0 = vensterhelderheid, `< 0` = terug naar systeemhelderheid. |
| `askAI(requestId: string, requestJson: string)` | `requestJson` is `{"model": "...", "body": {...}}`. De app doet een `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:streamGenerateContent?alt=sse` met header `x-goog-api-key: <sleutel>`, `content-type: application/json` en `body` als JSON-body. Is `model` leeg, dan gebruikt de app het ingestelde model. |

Antwoorden (app → web) via `window.numeraOnAI(requestId, kind, payload)` (`numeraOnClaude` bestaat nog als alias):

* `kind = "chunk"`: `payload` is één SSE-regel (`data: {...}`) uit de stream, ongewijzigd doorgegeven.
* `kind = "done"`: stream is klaar (HTTP-verbinding gesloten).
* `kind = "error"`: `payload` is een korte tekst, bij een HTTP-fout `HTTP <code>: <foutbericht uit de body>`, anders bijvoorbeeld `Unable to resolve host`. De web-code maakt er een korte Nederlandse melding van.

Oude apps die alleen `askClaude` hebben geven op het LCD de melding `APP MOET BIJGEWERKT`, tenzij je in Alle instellingen (laatste rij van het menu) zelf een Gemini-sleutel invult: dan roept de pagina Gemini zelf aan (sleutel blijft in de pagina op de telefoon).

Camerabeelden maakt de web-code zelf (`getUserMedia`, achtercamera) en stuurt ze als base64-JPEG in `bodyJson`.
Dus: de WebView moet `CAMERA` mogen gebruiken en `onPermissionRequest` goedkeuren.

## Testen in een gewone browser

Op een breed scherm verschijnt een simulator: links de telefoon, rechts de toetsen zoals op de sticker.
Het computertoetsenbord werkt ook: cijfers, `Enter` (=), `Backspace` (DEL), `Esc` (AC), `Tab` (ALPHA), pijlen, letters A–X in de AI-modus.
Zonder sleutel geeft de AI een demo-antwoord. Een Gemini-sleutel (uit Google AI Studio) voor testen zet je onder Alle instellingen (laatste rij van het menu)
(wordt alleen in deze browser opgeslagen, gebruik hem dus nooit op een gedeelde computer).

`?mode=calc`, `?mode=ai` of `?mode=normal` aan de URL kiest de startmodus.
