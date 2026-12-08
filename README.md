# Kodkompassen

**En ledtråd i taget. Du skriver koden.** Kodkompassen är en AI-handledare för Glimåkras webbutvecklarutbildning. Den hjälper dig att förstå begrepp, felsöka ditt eget försök och hitta rätt avsnitt i [kursboken](https://glimakra-webbutvecklare.github.io/kursbok/), utan att göra uppgiften åt dig.

## Så använder du den

1. Kolla att läraren tillåter AI för uppgiften. Om AI inte är tillåten, använd inte Kodkompassen för uppgiften.
2. Berätta vilken kursdel du jobbar med, vad du försöker få att hända och var du fastnar. Visa den minsta relevanta delen av din egen kod om du vill ha hjälp med den. Dela inga nycklar, lösenord eller personuppgifter.
3. Testa ledtråden själv och berätta vad som hände. Om du använder ett föreslaget kodutdrag, behåll kommentaren **AI-genererad kod (Kodkompassen)** och se till att du kan förklara vad koden gör. Om filformatet inte stöder kommentarer, märk i exempelvis en AI-logg eller PR-beskrivning i stället, enligt lärarens instruktioner.

> Använd Kodkompassen. Jag läser JavaScript och har skrivit en klickhanterare. Jag förväntar mig att texten ändras, men inget händer. Här är mitt försök: [min kod]. Ge mig en sak att testa, inte facit.

## Installera skillen i ett kodverktyg

Ladda ner repot och packa upp det. Kopiera hela [skill-mappen `kodkompassen/`](kodkompassen/) till en av mapparna nedan **i ditt studentprojekt**, inte i den nedladdade kopian. Skapa mapparna om de saknas. Öppna projektet på nytt eller starta en ny session om skillen inte syns.

| Verktyg | Så ska filen ligga i projektet | Så startar du |
| --- | --- | --- |
| [Pi](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent) | `.agents/skills/kodkompassen/SKILL.md` | `/skill:kodkompassen` |
| [GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) i VS Code, agentläge | `.github/skills/kodkompassen/SKILL.md` | Skriv ”Använd skillen kodkompassen” i Copilot Chat. |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/kodkompassen/SKILL.md` | `/kodkompassen` |
| [Codex](https://developers.openai.com/codex/skills), [Cursor](https://cursor.com/docs/context/skills) och [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/kodkompassen/SKILL.md` | Skriv ”Använd skillen kodkompassen”; i Codex kan du också välja `$kodkompassen`. |

Använd chatten för handledning. Skillen styr inte automatiska kodkompletteringar i editorn. Stäng av dem om uppgiften kräver det.

## Använd i webbläsaren

Öppna [`SKILL.md`](kodkompassen/SKILL.md) och kopiera allt från rubriken `# Kodkompassen` och nedåt (inte YAML-delen mellan `---`).

- **[ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt):** Skapa ett projekt, öppna **Projektinställningar** och klistra in texten under projektinstruktioner. Starta sedan en chatt i projektet.
- **[Claude](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects):** Skapa ett projekt, välj **Set project instructions** och klistra in texten. Om ditt konto stöder [egna skills i Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) kan du i stället zippa hela skill-mappen (zip-filen ska innehålla `kodkompassen/SKILL.md`) och ladda upp den under **Customize → Skills**.
- **[Gemini](https://support.google.com/gemini/answer/15235603):** Om ditt konto visar **Gems**, skapa en egen Gem och klistra in texten i instruktionerna. Om det visar [**Skills**](https://support.google.com/gemini/answer/18977944), kan du ladda upp `SKILL.md` direkt.
- **Andra chattar, eller om projekt och skills saknas:** Klistra in instruktionstexten som första meddelande i en ny chatt. Skicka sedan din fråga i samma chatt.

## För lärare

[Prova de manuella testfallen](TESTFALL.md) i de verktyg studenterna använder. Instruktionerna och kommentarerna stödjer lärandet och gör AI-bidrag lättare att redovisa. De är inte en spärr mot facit och inte ett tillförlitligt sätt att avgöra vem som skrev omärkt kod. Uppgiftens regler gäller alltid.
