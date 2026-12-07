# Instruktioner för Copilot

Det här är webbplatsen för Coaster UF, ett UF-företag som drivs av tre gymnasieelever. Eleverna är nybörjare och ska kunna förstå och ändra koden själva. Sidan ligger på GitHub Pages.

## Ramar som alltid gäller

- **Bara HTML och CSS.** Inga ramverk (React, Vue, Tailwind, Bootstrap och liknande), inget byggsteg, ingen Node/npm och inga Jekyll-teman. JavaScript bara om det är absolut nödvändigt, och då högst några rader i en egen fil.
- **Behåll strukturen:** en sida (`index.html`), en stilmall (`style.css`) och bilder i `bilder/`. Skapa inte nya filer om det inte behövs.
- **Behåll kommentarerna** i `index.html` och `style.css`, till exempel `<!-- ===== OM OSS ===== -->`. Nya sektioner får en liknande kommentar på svenska.
- **Färger och typsnitt** ändras via CSS-variablerna högst upp i `style.css`. Skriv inte in färger direkt i andra regler.
- **All text på sidan är på svenska.** Tonen ska vara ungdomlig men saklig, utan överdrivna säljfraser.
- **Hitta inte på fakta** om företaget, till exempel priser, material, mått eller leveransvillkor. Saknas en uppgift, skriv en platshållare inom hakparenteser, till exempel `[Skriv priset här]`.
- **Filnamn:** bara små bokstäver, inga mellanslag och inga å, ä eller ö. Använd bindestreck, till exempel `bilder/glasunderlagg-lund.jpg`.
- **Inga externa resurser:** ingen Google Analytics eller annan spårning, inga cookies, inga externa skript, inga typsnitt från Google Fonts eller liknande och inga inbäddade tredjepartstjänster.
- **Ingen e-handel.** GitHub Pages tillåter inte webbutik. Lägg inte till varukorg, betalning eller köpknappar. Köp sker via Instagram eller mejl.
- **Inget formulär** som skickar data. Kontakt sker via `mailto:` och länkar till sociala medier.
- **Tillgänglighet:** semantisk HTML, en `alt`-text på varje bild, tillräcklig kontrast och synlig fokusmarkering. Beige (`--beige`) får inte ligga bakom text.
- **Mobilen först:** sidan ska fungera i mobilen och i Chrome på Chromebook.
- **Gömda filer och mappar:** ändra inte `.gitignore` så att `affärsplan/` eller `design-underlag/` laddas upp.

## Så gör du ändringar

- Gör **små och fokuserade ändringar**. Ändra bara det som issuet ber om.
- Skriv koden tydligt och indenterat, så att en nybörjare kan läsa den.
- Skriv i varje pull request **en kort förklaring på svenska** om vad som har ändrats och var på sidan det syns. Skriv så att en gymnasieelev utan programmeringsvana förstår.
