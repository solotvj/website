---
name: Solotvj website
description: Dot-grid notebook paper whose dots grow into a dark editor.
# Mirror only. The source is src/styles/site.css, plus the scoped styles of each page and component.
# If a value here disagrees with the code, the code wins; fix this file.
colors:
  paper: "#fcfdfd"
  dot: "#c5ced8"
  ink: "#1d2024"
  ink-soft: "#5d646c"
  blue: "#1f4fd0"
  blue-deep: "#173ca0"
  pale: "#f0f3f6"
  line: "#d5dce3"
  screen: "#14181e"
  screen-panel: "#1d232c"
  screen-line: "#353e4a"
  screen-text: "#d7dde5"
  screen-soft: "#8b95a3"
  screen-heading: "#f0c674"
  screen-key: "#cfa8f7"
  screen-link: "#8db4ff"
typography:
  error:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(96px, 20vw, 200px)"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.04em"
  opening:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(46px, 7vw, 100px)"
    fontWeight: 600
    lineHeight: 1.16
    letterSpacing: "-0.04em"
  opening-phone:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(36px, 11.4vw, 46px)"
    fontWeight: 600
    lineHeight: 1.16
    letterSpacing: "-0.04em"
  preview-title:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "86px"
    fontWeight: 600
    lineHeight: 1.16
    letterSpacing: "-0.04em"
  preview-name:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "34px"
    fontWeight: 700
    lineHeight: "44px"
    letterSpacing: "-0.03em"
  display:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(38px, 8vw, 64px)"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "28px"
    fontWeight: 600
    lineHeight: "36px"
    letterSpacing: "-0.02em"
  name:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "28px"
    fontWeight: 700
    lineHeight: "30px"
    letterSpacing: "-0.03em"
  editor-heading:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "26px"
    fontWeight: 600
    lineHeight: "36px"
    letterSpacing: "-0.02em"
  headline-legal:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "26px"
    fontWeight: 600
    lineHeight: "34px"
    letterSpacing: "-0.02em"
  lead:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(19px, 1.6vw, 23px)"
    fontWeight: 400
    lineHeight: 1.55
  title:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: "28px"
  body:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "19px"
    fontWeight: 400
    lineHeight: "30px"
  editor-text:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "19px"
    fontWeight: 400
    lineHeight: "36px"
  small:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "26px"
  table:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "24px"
  line-number:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "36px"
  index:
    fontFamily: "Onest, Helvetica Neue, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: "21px"
rounded:
  focus: "4px"
  radius: "6px"
spacing:
  space-1: "4px"
  space-2: "8px"
  space-3: "12px"
  space-4: "16px"
  space-6: "24px"
  space-10: "40px"
  space-16: "64px"
  space-24: "96px"
  cell: "20px"
  row: "36px"
  gutter: "clamp(20px, 7.8vw, 112px)"
components:
  halftone:
    backgroundColor: "{colors.screen}"
    height: "160px"
  editor:
    backgroundColor: "{colors.screen}"
    textColor: "{colors.screen-text}"
    typography: "{typography.editor-text}"
    padding: "40px clamp(20px, 7.8vw, 112px) 64px"
  editor-heading:
    textColor: "{colors.screen-heading}"
    typography: "{typography.editor-heading}"
  editor-step:
    textColor: "{colors.screen-key}"
  editor-link:
    textColor: "{colors.screen-link}"
  line-number:
    textColor: "{colors.screen-soft}"
    typography: "{typography.line-number}"
  button:
    textColor: "{colors.blue}"
    rounded: "{rounded.radius}"
    padding: "8px 16px"
  button-hover:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.paper}"
  button-active:
    backgroundColor: "{colors.blue-deep}"
    textColor: "{colors.paper}"
  notice:
    backgroundColor: "{colors.pale}"
    textColor: "{colors.ink}"
    rounded: "{rounded.radius}"
    padding: "16px 24px"
  footer:
    backgroundColor: "{colors.screen}"
    textColor: "{colors.screen-text}"
    typography: "{typography.small}"
    padding: "40px clamp(20px, 7.8vw, 112px)"
---


# Design System: Solotvj website

## Overview

**Creative North Star: "From notebook to screen"**

You tell us the problem on paper, and it becomes software. The homepage opens on white dot-grid paper with two large sentences and one blue pencil line. The paper's own dots grow, row by row, until they join into a dark editor with line numbers and plain sentences.

The inner pages are text on clean paper; only the 404 page keeps the dots. All of them end in the same dots and the same dark screen. The look is sober: whatever does not inform is left out.

**Key Characteristics:**
- Paper above, screen below, and one transition between them.
- One typeface, Onest.
- One blue on paper; on the screen, each colour has one job.
- One pencil line.
- One animation, once, when the page opens.

## Colors

Near-white and near-black with a pencil blue, then the colours of a code editor. There is no separate dark theme: the dark part is the screen, and every visitor sees both.

### Primary
- **Pencil blue** (`blue`): links, the pencil line, button outlines, focus rings, selected text and the current section in the legal index. The pencil's SVG repeats the value because it can't read CSS variables.
- **Pressed blue** (`blue-deep`): a button while it is pressed. Nothing else.

### Secondary
The editor's colours, used only on the screen.
- **Heading yellow** (`screen-heading`): headings.
- **Step violet** (`screen-key`): the name of each step.
- **Link blue** (`screen-link`): links, focus rings and selected text. Also the line on the favicon.

### Neutral
- **Paper** (`paper`): the page.
- **Grid dot** (`dot`): the paper's dots.
- **Ink** (`ink`): text, and the email link on the homepage.
- **Soft ink** (`ink-soft`): secondary text, such as the language link, peso amounts and the legal index. 5.9:1 on paper.
- **Pale** (`pale`): legal notices, table headers and the phone index.
- **Line** (`line`): 1px rules and borders.
- **Screen** (`screen`): the growing dots, the editor, and the footer on every page but the homepage.
- **Panel** (`screen-panel`, with a 1px `screen-line` above): the homepage footer only, so it reads as separate from the editor.
- **Screen text** (`screen-text`): sentences on the screen.
- **Screen grey** (`screen-soft`): line numbers and the footer note. 5.9:1 on the screen, 5.2:1 on the panel.

### Named Rules
**The One Job Rule.** On the screen, yellow means heading, violet means step and blue means link. Don't use one of them for anything else, or add a colour without a job.

The Data Fiscal badge in the footer keeps its own colours because ARCA issues it.

## Typography

**Font:** Onest, with Helvetica Neue, Arial and sans-serif as fallbacks. One variable file (100 to 900), self-hosted in `src/fonts/`.

**Character:** Plain and friendly. Tight letter spacing makes the large sizes solid; text sizes keep the font's own spacing. The weights are 400 for text, 600 for headings and emphasis, and 700 for the name, buttons, prices and bold text.

### Hierarchy
- **Error number** (600, 96 to 200px): "404".
- **Opening** (600, 46 to 100px; 36 to 46px below 600px wide): the homepage's two sentences.
- **Preview title and name** (86px and 34px): the fixed 1200 by 630 link preview, `og/template.html`. Not for pages.
- **Display** (600, 38 to 64px): the title of an inner page.
- **Headline** (600, 28px): sections of plain pages. Legal pages and the editor use 26px.
- **Name** (700, 28px): "Solotvj" in the header.
- **Lead** (400, 19 to 23px): the homepage's paragraph and contact links. WhatsApp is 600.
- **Title** (600, 20px): subsections of legal pages.
- **Body** (400, 19px on 30px): running text, at most 640px wide. In the editor it sits on 36px rows, at most 680px wide.
- **Small** (400, 16px): the footer, legal tables and line numbers.
- **Index** (400, 15px): the legal index. The smallest text on the site.

### Named Rules
**The One Typeface Rule.** Onest sets everything, the editor included. The editor look comes from line numbers and colour, not from a monospaced font.

**The Lining Figures Rule.** `font` is set on `html` and `font-variant-numeric: lining-nums` on `body`. Don't merge them: the minifier puts `font` last, which resets the figures.

## Layout

Content sits in a centred column of 1216px plus the gutter (20 to 112px) on each side. The header, text, editor and footer share a left edge. The dots and the screen run the full width.

- **Homepage:** header, two sentences, one paragraph (at most 620px), WhatsApp and email, then the growing dots, the editor and the footer.
- **Plain pages:** one column of at most 640px, aligned left, with 64px above each section.
- **Legal pages:** from 960px wide, a 260px index stays in view beside the text. Below that, it folds under the title and date.
- **Footer:** one column, then three from 700px wide.
- **Prices:** below 520px wide, each price goes under its label.

Nothing scrolls sideways at 320px except a wide legal table, inside its own box. Header, contact and footer links are at least 44px tall; footer links drop to 32px from 700px wide.

### Named Rules
**The Shared Cell Rule.** The paper's dots and the growing dots use one 20px cell (`--cell`). The paper's grid is laid from its bottom left corner, so its last row meets the first growing row at any page height. It is one layer that runs up behind the header; don't give the header its own dots.

**The Transition In View Rule.** On phones (below 600px wide) and in short windows (up to 760px tall), the homepage's spacing tightens so the dots start growing within the first view. At 320 by 568 only the first row shows, so there is no room for more text above it. Phones are tight at any height; otherwise the page would jump when the browser's bars hide.

**The Clean Reading Rule.** Only the homepage and the 404 page have dots behind text. Long reading gets clean paper. On the dots, small text sits on a patch of plain paper that reaches 8px past it; large titles sit on the dots directly.

## Elevation & Depth

Flat. Nothing floats and there are no drop shadows. Depth is the change from paper to screen; smaller areas are separated by 1px lines and pale boxes. The `box-shadow` in the code only extends the plain paper behind small text.

## Shapes

- **Dots:** plain circles on the 20px cell.
- **Boxes:** buttons, notices, tables and the phone index have gently rounded corners (6px). Buttons have a 2px blue border; the rest, a 1px line.
- **Focus ring:** 3px, set 3px away, with 4px corners. In the legal index it goes inside the link, because the scrolling list would cut it off.
- **Pencil line:** straight, with the grain and slightly uneven edge of a pencil.

The favicon is a paper-coloured "S" in Onest Bold over a light blue line, on a rounded square in the screen colour. There is no logo mark; the name is the logo, set in Onest Bold, and its "S" carries the favicon’s straight blue line underneath (`--blue` on paper).

## Components

### Halftone
Where paper becomes screen: the signature of the site. Eight rows, 160px in all, whose dots grow from a radius of 1.6px to 14.2px, enough to cover a cell's corners.
- **Overlap:** each row is drawn two cells tall and overlaps the next, so big dots are not cut flat.
- **Motion:** once, at load, each dot grows from 1px in 1.1s. The row next to the screen starts first and each row above follows 70ms later. With reduced motion the dots are already at their final size.
- **Place:** exactly one per page. The homepage puts it between the paper and the editor, and the footer is a lighter panel below the editor. Every other page gets it above the footer.

### Editor
Plain sentences on the screen, for how we work and what we have made.
- **Rows:** every line is 36px tall, headings and blank lines included, so the numbers match the text however it wraps. Space inside the text comes in whole rows.
- **Line numbers:** grey, aligned right, hidden from screen readers and not selectable.
- **Narrow screens:** below 900px wide, an empty row separates the steps.

**The No Code Rule.** The editor shows line numbers and colours, never code: no brackets, tags, commands or file names. Anyone has to be able to read it.

### Pencil line
**The One Pencil Line Rule.** The site has one pencil line, under "no cuesta nada" ("costs nothing") on the homepage. The favicon and the link previews repeat it. It doesn't underline links, headings or anything else. Its phrase never wraps.

### Links
Blue with a 1px underline set 5px below; 2px on hover. On the homepage WhatsApp is blue and semibold, and the email is ink, so WhatsApp comes first. The header name, the buttons and the legal index have no underline.

### Buttons
Outlined, for a request the visitor has to make, as on `/baja`. Equal choices get equal buttons.
- **Shape:** 50px tall with one line of text, 16px side padding, 2px blue border, 6px corners, bold blue text.
- **Hover:** filled blue with paper-coloured text, without a transition. **Pressed:** pressed blue.

### Navigation
- **Header:** the name on the left and, where the page exists in both languages, the other language on the right. There is no menu.
- **Legal index:** numbered sections in soft ink with a 1px line on the left. The section being read turns to ink, with its number and line in blue.
- **Footer:** always dark, with contact and the privacy policy under Solotvj, the assistant's terms and its two legal buttons under its own name, the Data Fiscal badge and the ownership note.

### Price list
Rows between 1px lines: label on the left, bold dollar price on the right, with the peso amount in soft ink beside it.

### Notices and tables
Legal notices sit in a pale box with a 1px line. Tables use the same border, with a pale header row.

## Do's and Don'ts

### Do:
- **Do** use the variables in `src/styles/site.css` for colour, spacing, the cell and the radius.
- **Do** keep every line in the editor 36px tall.
- **Do** put small text on a clean patch when there are dots behind it.
- **Do** check the homepage at 390 by 664 and 320 by 568 after changing its text or spacing: the growing dots must still show.
- **Do** copy any change to the dot sizes, the opening or the pencil line into `og/template.html`, then regenerate `public/og-es.png` and `public/og-en.png`.
- **Do** stop all motion under `prefers-reduced-motion`.

### Don't:
- **Don't** show code. The user rejected it: the site must be easy for anyone.
- **Don't** add doodles that mean nothing, diagrams that repeat the text, or crossed-out slogans. The user rejected all three.
- **Don't** go back to a door plate. The user found it too impersonal.
- **Don't** make it busier. "Too much going on" ruled out earlier versions.
- **Don't** add a second pencil line, a second halftone or a second typeface.
- **Don't** put dots behind long text.
- **Don't** animate anything else on the homepage, or replay the dots on scroll.
- **Don't** bring in styles from `design-system/`. It belongs to another product.
