# PrismaLex 1.0 Beta Build Log

*Note: Drafted on PrismaLex*

---
## Tools

- **Languages**: HTML5, CSS, JavaScript
- **IDEs**: Spck Editor, VS Code
- **LLMs**: Aisha (secondary research), Claude (JavaScript assistance)
- **Version Control**: GitHub
- **Hosting**: Cloudflare

Try the app: **[https://prismalex.kzingaj.workers.dev](https://prismalex.kzingaj.workers.dev)**

---

## January 1, 2027

- 'Help' Page needed slight tweaking with 'Back To Writing' button 

## December 31, 2026 

- Shift all noted copyright years to the accurate date (2027)

## December 21, 2026 

- Several edits to the 'about' page

## December 20, 2026

**Back up a whole project in one click**
- More › Download project saves every file, the lexicon, the project's font and a custom theme as one .zip, made right in your browser.
- Open that .zip in PrismaLex to bring the project back, on this device or another. Zips from other tools open too.
- A quiet line under the storage meter shows when you last backed up, and nudges you after a week.

**Reviewed for security before launch**
- A full security review of every way text and files come into PrismaLex, and every way anything could leave it, with a second, separate review of the code.
- Offline mode no longer depends on every single file arriving: if one extra file is ever missing, PrismaLex still saves itself for offline use.
- Very large word lists no longer slow typing down, and long stretches of Chinese with no spaces stay quick.
- The site's security rules are now built into each page as well as sent by the server.
- A theme.css you upload arrives switched off, so you can look it over before turning it on.
- Lexicon CSV exports quote every cell, so spreadsheets in any country read them safely.
- Find and replace lands exactly on the match, even next to letters like İ.
- A file can no longer take the lexicon's name in a linked folder.

**Starters**
- The starter projects are Off-Grid (it opens on its About file), Qizqkeyol, Mandarin (Traditional and Simplified), Tut and Untitled. Each language starter has a short lexicon of five to eight words.
- Qizqkeyol now has eight words, including a verb and a question particle, plus example sentences and a copyright line.
- The Off-Grid chapters carry a copyright line.

## December 19, 2026

**Interface font restored, and offline mode working again**
- One of the interface font files was missing from the live site, so button labels fell back to a different font. It's back.
- Because of that missing file, new visitors weren't getting offline mode. With the font restored, PrismaLex saves itself for offline use again.
- A leftover security setting that browsers no longer recognize was removed, so the browser console is clean.

**A new About page, and a refreshed Help page**
- The About page is rewritten: who PrismaLex is for, what it does, a plain privacy note (including what the host can and can't see), where AI stands, credits, and other tools worth knowing about.
- The Help page is brought up to date: folder saving now lists Opera alongside Chrome and Edge, the accessibility notes reflect the latest checks, and the "Saved" note describes how it works today.
- PrismaLex is now labeled 1.0 · public beta.

**Starter projects, refreshed**
- Off-Grid now opens on its introduction, then Chapter 1, then Chapter 2.
- The French starter is retired.
- The Mandarin starters are trimmed to eight everyday words each.

## December 17, 2026

**Find and replace, and a toolbar that fits**
- Find and replace, from More or with Ctrl+F (Ctrl+H jumps to Replace). Every match is highlighted with a count; Aa matches capitals; Replace all is one undo step
- More gets a thin outline, and Save dated copy gets a calendar icon
- Toolbar adapts to the space it has so it stays on one row at every desktop width

**A calmer workspace**
- The toolbar is grouped: Files | Format, Save dated copy, More | Lexicon
- Project buttons are quieter, so they no longer outweigh the toolbar
- "Saved" stays visible next to the file name and flashes after each save
- The right panel is a little narrower to give the writing more room

**Rounder file cards**

**A clearer toolbar and thin file names**
- Rename moves into More (with a new F2 shortcut); clicking the file name still renames
- Files, Format and Lexicon stand out; the rest stay quiet until needed
- File names set in a thin monospaced type so they read like real files

**Dates on older snapshots**
- Version history shows the date as well as the time for snapshots from earlier days

**A smaller logo**

**Format joins the button row; Download moves into More**

**Deeper Amethyst and an Appearance menu**
- The default Amethyst theme becomes a deeper gemstone purple
- Theme and light/dark mode share one Appearance menu
- Header puts the logo on the left, matching the About and Help pages

**Version history polish**
- History is renamed Version history and gets rounded corners to match the writing sheet
- Smaller header buttons
- A Version history scrollbar that stays visible, and a shorter note under the list

## December 16, 2026

**Stone themes, prism lines and spellcheck**
- Section labels in capitals
- Spellcheck switch for each project
- Themes are named after stones: Amethyst, Amber, Larimar, Hematite, a new Carnelian, and Onyx for high contrast
- Rounded writing sheet, prism-colored lines, strikethrough and indent
- Pages switch smoothly in chosen theme with no flash between them

**Smoother scrolling and a little shine**
- Colored text layer now scrolls exactly with your writing
- Buttons get a subtle shine; phone writing frame gets cozier

**A new Help page**
- Getting started, how saving works, installing, accessibility, keyboard shortcuts and troubleshooting all in one place. About page is trimmed to match

**An AI section on the About page**
- PrismaLex has no AI features and never uses AI on anything written/created by the user.

**A better phone layout**
- A phone top bar with Files, Lexicon, Format and More, and a writing frame on phones

**About page and a feature audit**
- A full review of every feature, a fix for undo after accepting a suggestion, and a new About page draft

**Em dash and divider buttons**

**Automatic snapshots and version history**
- PrismaLex keeps snapshots of your writing as you go, so you can look back and restore earlier versions

**Dated copies saved in a "versions" folder** (for projects linked to a folder)

**A storage meter**
- Shows how much of the browser's storage your writing uses, and warns before it fills up

**A writing box that fills the window, one Format menu, styled pickers, smooth theme switching**

## December 15, 2026

**Shifted toolbar and project tools**
- Live styling of headings and emphasis, a one-time tip for new visitors, and Delete for projects
- Project tools in one bar; "Open a folder" as a clear callout where it's supported
- Bulleted lists

**Automated accessibility check**
- The app was checked against WCAG 2.2 AA rules with an automated tool, and the issues it found were fixed. Manual checks (screen reader, keyboard only, zoom) are still to come.

**Formatting and phone polish**
- Bold, italic and underline; PrismaLex opens HTML files
- A phone toolbar for formatting and text size; the phone file name becomes a title you can tap to rename
- Lighter and darker writing boxes to suit light and dark mode

## December 14, 2026

**New hosting and bigger phone controls**
- PrismaLex moves from Netlify to its current address
- Bigger, even phone controls, centered phone text, and a text size setting
- About page explains how long browser-saved work lasts

**Save dated copy, and a simpler layout**
- Save dated copy: a manual snapshot of your file, the first step toward version history
- Files and Lexicon buttons above the writing box; text fills the box when panels close

## December 13, 2026

- Adaptive layout for phones/tablets
- Security review, with fixes
- Save as PDF
- An always-visible 'Install app' button
- 'About' page placeholder material implemented
- First public link, for internal research hub only

## December 12, 2026: First working build

- Web app is built and deployed: projects, starter samples, color themes and custom styling, Word (.docx) import, spreadsheet lexicons with meanings, and look-up by meaning with flexible pronunciation options.
- Other natural languages applied and tested (Mandarin Chinese in simplified and traditional characters, Tut (Tutnese), Spanish, French)
- Atkinson Hyperlegible font for the interface; chosen for readability
- Serialized sci-fi novella 'Off-Grid' becomes a starter project
- Qizqkeyol, personal and first real lexicon from side project, tested

---
## Before 1.0

- **December 2-9, 2026:** User research / digital ethnography through social channels (Substack, Reddit, WhatsApp) and in-person (college students, both 20, psychology and visual arts major, history teacher, 59, museum education consultant, 61)
- **November 26, 2026:** Files and 'Download' added to prototype
- **November 23, 2026:** Rough, functional web prototype and first spec created
- **October 2024 - November 2026:**
  - Idea-sketching, mental visualization, rough hand sketching, all turning to digital static mockups and over three to four varying iterations
  - Bullet points for ideas around a writing tool that assists in teaching language/syntax. Adult ESL students were an influence in decision-making. Other influences: offline-friendly workflow tech for those with low bandwidth/connections, early millennium children's digital products (example: VTech), DIY computing methods
  - Informal research across overlapping fields, including my own work teaching ESL at the time. Early feedback and opinions from writers, educators, students, case workers, and library specialists. Digital research covered various writing platforms.
