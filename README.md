# Coaster UF – webbplats

Det här är Coaster UF:s webbplats. Den finns på:

**https://stellaliedberg.github.io/coasteruf26-web/**

Sidan består av två filer som ni ändrar i:

- `index.html` – all text, alla bilder och länkar
- `style.css` – färger, typsnitt och utseende

Bilderna ligger i mappen `bilder/`.

---

## Ändra text

1. Öppna repot på github.com.
2. Tryck på tangenten **`.`** (punkt). Då öppnas en redigerare i webbläsaren (github.dev).
3. Klicka på `index.html` i listan till vänster.
4. Leta upp texten. Varje del av sidan är markerad med en kommentar, till exempel `<!-- ===== OM OSS ===== -->`.
5. Ändra bara texten mellan taggarna, inte själva taggarna. Exempel:
   `<p>Det här är texten som syns.</p>`
6. Klicka på ikonen för **källkontroll** till vänster (tre prickar som är ihopkopplade med streck).
7. Skriv kort vad ni har ändrat, till exempel "Nytt pris på grytunderlägg".
8. Klicka på **Commit & Push**.

Efter några minuter syns ändringen på sidan. Ladda om sidan om den inte har uppdaterats.

## Byta en bild

**Enklast:** ladda upp den nya bilden med **exakt samma filnamn** som den gamla. Då behöver ni inte ändra något i koden.

1. I github.dev: högerklicka på mappen `bilder` och välj **Upload…**, eller dra in bilden i mappen.
2. Har bilden samma namn som en gammal bild ersätts den gamla.
3. Gör **Commit & Push** som ovan.

Bilderna som används just nu:

| Fil | Var på sidan | Bästa format | Minsta storlek |
|---|---|---|---|
| `hero-grytunderlagg.jpg` | Överst på sidan | Stående 4:5 | 1000 × 1250 px |
| `glasunderlagg-motiv.jpg` | Kortet för glasunderlägg | Kvadrat 1:1 | 1200 × 1200 px |
| `grytunderlagg-malmo.jpg` | Kortet för grytunderlägg | Kvadrat 1:1 | 1200 × 1200 px |
| `teamet-vid-bordet.jpg` | Teamet | Stående 4:5 | 900 × 1125 px |

Sidan beskär bilderna själv, så andra mått fungerar också. Motivet ska då ligga i mitten av bilden. Ta gärna bilderna rakt uppifrån i dagsljus, mot en ljus och lugn bakgrund som linne, ljust trä eller en krämfärgad duk. Spara som JPG under 300 kB.

## Lägga till en ny bild

1. Döp bilden med **bara små bokstäver, inga mellanslag och inga å, ä eller ö**. Använd bindestreck mellan orden.
   Bra: `glasunderlagg-lund.jpg` – Dåligt: `Glasunderlägg Lund.JPG`
2. Ladda upp den i mappen `bilder/`.
3. Lägg in den i `index.html`, till exempel:
   `<img src="bilder/glasunderlagg-lund.jpg" alt="Glasunderlägg i kork med Lunds domkyrka.">`
4. Skriv alltid en `alt`-text som beskriver bilden. Den läses upp för personer som inte ser bilden.

## Lägga till en ny produkt

I `index.html` finns en kommentar `PRODUKTKORT` vid varje produkt. Kopiera allt från `<article class="produkt">` till `</article>`, klistra in det efter den sista produkten och ändra bild, namn, text och pris.

## Motivsidan (motiv.html)

Sidan `motiv.html` visar alla motiv, en kort berättelse och hur man beställer ett eget motiv.

**Lägga till ett motiv:** kopiera ett helt `<li class="motiv"> … </li>` i `motiv.html` och ändra namn, pris och alt-text. Lägg en kvadratisk bild av motivet i mappen `bilder/motiv/`.

**Ändra priser:** priserna står både på startsidan (`index.html`) och på motivsidan (`motiv.html`). Ändra på båda ställena.

**Eget motiv:** byt platshållarna `[ANTAL]`, `[PRIS]` och `[TID]` i `motiv.html`. Ta sedan bort `class="platshallare"` runt dem, så försvinner den streckade ramen.

## Be Copilot göra en ändring

Om ni inte vill ändra själva kan GitHub Copilot göra det åt er.

1. Gå till fliken **Issues** i repot och klicka på **New issue**.
2. Välj mallen **Ändring på sidan**.
3. Beskriv vad ni vill ändra och var på sidan. Ju tydligare, desto bättre.
4. Klicka på **Assignees** till höger och välj **Copilot**.
5. Efter en stund skapar Copilot en **pull request** med ändringen.
6. Öppna pull requesten och klicka på fliken **Files changed**. Där ser ni vad som har ändrats: rött är borttaget och grönt är nytt.
7. Ser det bra ut? Klicka på **Merge pull request** och sedan **Confirm merge**. Annars kan ni skriva en kommentar till Copilot om vad som ska ändras.

## Regler i gruppen

- **Ändra inte i samma fil samtidigt.** Säg till i gruppen innan ni börjar, och när ni är klara.
- Gör små ändringar åt gången och skriv vad ni har ändrat.

## Om något går sönder

Ingen fara, allt sparas i historiken.

1. Gå till repot på github.com och klicka på **Commits** (klockikonen ovanför fillistan).
2. Där ser ni alla ändringar och vem som gjorde dem. Klicka på en ändring för att se exakt vad som ändrades.
3. Det går att kopiera tillbaka den gamla texten från en tidigare version.
4. Kommer ni inte vidare? Be om hjälp, eller skapa ett issue och be Copilot att rätta felet.

## Egen domän (senare)

Vill ni ha en egen adress, till exempel `coasteruf.se`, gör ni så här:

1. Köp domänen hos en domänleverantör.
2. Skapa en fil i repot som heter `CNAME` med bara domännamnet i, till exempel `coasteruf.se`.
3. Hos domänleverantören ställer ni in DNS enligt GitHubs guide: sök efter "GitHub Pages custom domain".
4. I repot: **Settings → Pages → Custom domain**. Fyll i domänen och kryssa i **Enforce HTTPS**.

## Bra att veta

- Sidan är byggd med bara HTML och CSS. Den har inga program som måste installeras.
- Sidan är en presentationssida. GitHub Pages tillåter inte webbutik, så köp sker via Instagram eller mejl.
- Mappen `affärsplan/` finns bara på datorn där den lades in och laddas aldrig upp, eftersom den finns i `.gitignore`.
