# Spec: Webbplats för UF-företaget [FÖRETAGSNAMN]

## Bakgrund

Tre gymnasieelever driver ett UF-företag (Ung Företagsamhet) och behöver en enkel webbplats. Eleverna har låg teknisk mognad och arbetar på Chromebooks. Sidan ska hostas gratis på GitHub Pages. Efter uppsättningen ska eleverna själva kunna underhålla innehållet, antingen genom att redigera i webbläsaren (github.dev) eller genom att skriva issues som GitHub Copilots molnagent gör om till pull requests.

Ditt jobb är att sätta upp repot och en färdig första version av sidan, så att eleverna har en bra grund att bygga vidare på.

## Fakta om företaget (fylls i innan start)

- Företagsnamn: Coaster UF
- Vad företaget gör/säljer: Glasunderlägg med olika motiv samt grytunderlägg med olika motiv, främst text
- Produkter/tjänster med ev. priser: Glasunderlägg med olika motiv samt grytunderlägg med olika motiv, främst text. allt är gjort i kork. 
- Prislista (från säljbordets prislista, gäller före affärsplanens 49 kr):
  - Glasunderlägg: 1 st 39 kr, 2 st 69 kr, 3 st 100 kr, 4 st 120 kr
  - Grytunderlägg: 55 kr
  - Pappersunderlägg (nämns i affärsplanen) finns inte ännu och ska inte vara med på sidan.
- Text om företaget (använd i Om oss): "Coaster UF är ett svenskt UF-företag som skapar stilrena och minimalistiska underlägg i kork. Vårt mål är att erbjuda praktiska och vackra produkter som passar in i alla hem. Vi fokuserar på skandinavisk design, enkelhet och hållbarhet."
- Teammedlemmar och roller: Stella Liedberg, VD; Theo Strandberg, Ekonomiansvarig; Alexander Nilsson, Produktansvarig (bekräftat, inte "Produktutvecklare" som i affärsplanen)
- Kontakt: coasteruf55@gmail.com, Instagram: uf_coaster26 (bekräftat, affärsplanens uf_coasters är fel), TikTok: coaster_uf
- Skola och ort: Hedda Anderssongymnasiet, Lund
- Bilder (i `bilder/`): tillfälliga och med låg upplösning (cirka 600×450 px). Stella tar närbilder på produkterna, och de ska ersätta produktbilderna senare. Bygg så att det räcker att byta fil med samma namn, och beskriv i README hur man gör.
  - `grytunderlagg-malmo.jpg` – runda grytunderlägg i kork med Malmö-silhuett och texten "MALMÖ" (produktbild)
  - `glasunderlagg-motiv.jpg` – glasunderlägg i kork med olika motiv: Skanör, God Jul, slott, tomte, snöflinga, julgran (produktbild)
  - `forsaljningsbord.jpg` – företagets säljbord med produkter, skylt och prislista
  - `teamet-vid-bordet.jpg` – teamet vid säljbordet (kan användas i Teamet eller Om oss; alla på bilden har godkänt att den publiceras)
- Färger/logga om det finns: moderna, scandinaviska varma färger. Ta färgerna från affärsplanen: beige `#B5A48C` (huvudfärg), ljus kräm `#EDE5D8` (bakgrund), mörkbrun `#7A5640` (rubriker), olivgrön `#6B703F` och mörk grågrön `#4B5347` (accenter). Serif-typsnitt i rubrikerna, men bara systemtypsnitt (se Tekniska ramar). Ingen logga finns, så använd texten "Coaster UF" som logga.
- Affärsplan: `affärsplan/` (PDF). Används som källa till texter i Om oss och Produkter: bakgrund, vision, motiv inspirerade av skånska platser (Lund, Malmö, Lomma) och målgrupp. Använd inte planens pris (49 kr), utan prislistan ovan. Budget, lärare och rådgivare ska inte stå på sidan.
- GitHub-användarnamn eller organisation som ska äga repot: stellaliedberg. Repot finns redan: https://github.com/stellaliedberg/coasteruf26-web (remote `origin`). Sidans adress blir https://stellaliedberg.github.io/coasteruf26-web/

Saknas uppgifter: använd tydliga platshållare i texten (t.ex. `[Skriv om er produkt här]`) och lista dem i din slutrapport. Hitta inte på fakta om företaget.

## Tekniska ramar (måste följas)

- **Endast ren HTML och CSS.** Inget byggsteg, ingen Node/npm, inga ramverk (ingen React, Tailwind-build, Jekyll-teman eller liknande). JavaScript bara om det är absolut nödvändigt, och då max några rader i en egen fil.
- **Få filer och platt struktur:**
  ```
  index.html
  style.css
  bilder/
  README.md
  .github/copilot-instructions.md
  .github/ISSUE_TEMPLATE/andring.md
  .nojekyll
  .gitignore        (finns redan, utesluter affärsplan/ – ta inte bort)
  ```
  En enda sida (`index.html`) med sektioner och ankarlänkar räcker. Lägg till fler sidor bara om innehållet kräver det.
- **Läsbar kod för nybörjare:** tydlig indentering, svenska HTML-kommentarer som markerar varje sektion (`<!-- ===== OM OSS ===== -->`) och var texten ska ändras. CSS-variabler högst upp i `style.css` för färger och typsnitt, med svenska kommentarer.
- **Filnamn:** bara små bokstäver, inga mellanslag, inga å/ä/ö (t.ex. `bilder/produkt-1.jpg`).
- **Ingen spårning och inga cookies:** ingen Google Analytics, inga externa skript och inga inbäddade tredjepartstjänster. Använd systemtypsnitt eller ett typsnitt som ligger lokalt i repot, inte Google Fonts.
- **Inget formulär med backend.** Kontakt sker via `mailto:`-länk och länkar till sociala medier.
- **Responsiv** (mobil först), fungerar i Chrome på Chromebook och i mobil.
- **Tillgänglighet:** semantisk HTML (`header`, `nav`, `main`, `section`, `footer`), alt-texter på alla bilder, tillräcklig kontrast och `lang="sv"`.
- Grundläggande metataggar: title, description, viewport och Open Graph (titel, beskrivning, bild), samt favicon.

## Innehåll och sektioner

1. **Hero:** företagsnamn, en mening om vad ni gör och en knapp till kontakt eller produkter.
2. **Om oss:** kort om idén och varför företaget finns.
3. **Produkter/tjänster:** kort per produkt med bild, namn, kort text och ev. pris.
4. **Teamet:** de tre medlemmarna med namn och roll (bild valfri, platshållare ok).
5. **Kontakt:** e-post (mailto) och sociala medier.
6. **Sidfot:** "[FÖRETAGSNAMN] – ett UF-företag inom Ung Företagsamhet", skola och ort, år.

All text på svenska. Tonen ska vara ungdomlig men saklig, utan överdrivna säljfraser.

Notera: GitHub Pages villkor tillåter inte e-handel. Sidan ska därför vara en presentationssida, utan varukorg eller betalning. Köp sker via kontakt.

## Stöd för eleverna att underhålla sidan

### README.md (på svenska, skriven för nybörjare)
- Hur man ändrar text: öppna repot, tryck `.` för github.dev, redigera, och gör "Commit & Push" via källkontroll-ikonen.
- Hur man lägger till en bild (filnamnsreglerna ovan).
- Hur man ber Copilot göra en ändring: skapa ett issue med mallen och tilldela det till Copilot. Granska pull requesten via "Files changed" och klicka på Merge.
- Att sidan uppdateras inom några minuter, och var den finns (URL).
- Regel: redigera inte samma fil samtidigt; säg till i gruppen.
- Vad man gör om något går sönder: titta i historiken eller be om hjälp.

### .github/copilot-instructions.md
Instruktioner till Copilot-agenten som speglar de tekniska ramarna ovan: endast HTML/CSS, inga ramverk eller byggsteg, svenska texter, behåll strukturen och kommentarerna, filnamnsregler, ingen spårning, ingen e-handel, små och fokuserade ändringar samt en kort förklaring på svenska i varje pull request om vad som ändrats.

### .github/ISSUE_TEMPLATE/andring.md
En enkel mall på svenska: *Vad vill ni ändra?*, *Var på sidan?*, *Exempeltext eller bild (om ni har)*.

## GitHub-uppsättning

- Skapa repot som public (om `gh` finns och är inloggad, annars ge exakta instruktioner). Namn: `[ANVÄNDARNAMN].github.io` om det är ett eget konto för företaget, annars ett valfritt namn som `[foretagsnamn]-uf`.
- Aktivera GitHub Pages från grenen `main`, roten.
- Egen domän ingår **inte** nu. Lägg in en kort sektion i README om hur det görs senare (CNAME-fil + DNS).

## Klart när

- [ ] Sidan är publicerad och nåbar via GitHub Pages-URL:en.
- [ ] Alla sektioner finns; saknade uppgifter är tydliga platshållare.
- [ ] Sidan ser bra ut i mobil- och datorbredd (kontrollera med skärmbilder).
- [ ] HTML validerar utan fel (W3C-validatorn eller motsvarande) och alla bilder har alt-text.
- [ ] Inga externa skript, typsnitt eller spårning.
- [ ] README, copilot-instructions och issue-mall finns och är på svenska.
- [ ] Slutrapport till mig: URL, lista över platshållare som eleverna ska fylla i och eventuella steg jag måste göra manuellt (t.ex. bjuda in eleverna som collaborators, studentverifiering för Copilot).
