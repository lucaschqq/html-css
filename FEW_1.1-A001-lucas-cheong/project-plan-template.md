# Project plan

## My Portfolio

| Decision | Your plan |
| --- | --- |
| Site purpose | Present my personal background, education, work experience, school leadership, skills, hobbies, and contact links in a responsive single-page portfolio |
| Audience | Instructors, assessors, potential employers, and collaborators reviewing my front-end web development work |
| Five pages or five sections | 1. Home (`#home` — Intro & Hero Photo), 2. Education (`#education`), 3. Work Experience (`#workexperience`), 4. School Clubs & Skills (`#schoolclubs`), 5. Hobbies (`#hobbies`) & Contact Me (`#contactme` footer) |
| Colors and fonts | Colors: White (`#ffffff`) text, Black (`#000000`) borders and skill card text, Grey (`grey`) footer background, Blue (`blue`) link hover state, Bootstrap `bg-light` navbar, over a custom background image (`assets/images/background.png`). Fonts: `Georgia, 'Times New Roman', Times, serif` for body copy and `'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif` for skill badges |
| Layout method | HTML5 semantic sections (`header`, `nav`, `main`, `section`, `article`, `footer`), Bootstrap 5.3.9 grid (`.container`, `.row`, `.col-12`, `.col-md-4`, `.col-md-6`, `.col-md-8`) and collapsible navbar, plus custom CSS Flexbox (`.schools-info`, `.hobby-info`) and CSS Grid (`.skill-box`) |
| Main responsive change | Collapsing the top navigation bar into a hamburger menu below `lg` (`navbar-expand-lg`), stacking two-column rows (`col-12 col-md-6` / `col-md-8` + `col-md-4`) into single columns on mobile, wrapping flex galleries (`flex-wrap: wrap`), and switching `.skill-box` from 1 column to 3 equal columns at `min-width: 768px` |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1 (`#home`) | Headline ("Hi, I am Lucas Cheong"), Software Engineering intro paragraph at Forward College, and portrait photo | `assets/images/me.png` (portrait photo), `assets/images/background.png` (page background) |
| 2 (`#education`) | Three school cards (Primary: SK St. Xavier Cawangan 2015–2020; Secondary: SMK St. Xavier 2021–2025; College: Forward College 2026–Now) | `assets/images/sxc.png`, `assets/images/sxi.png`, `assets/images/forward.png` |
| 3 (`#workexperience`) | Alternating two-column rows detailing roles as Sales Assistant at Colegacy Concept Store (1st Avenue) and Casual Worker at Inside Scoop | `assets/images/colegacy.png`, `assets/images/insidescoop.png` |
| 4 (`#schoolclubs`) | Editorial Board (2024/2025 Section Head of Diary Section) feature and 6-item Skills grid (Adobe Illustrator, Photoshop, Premiere Pro, InDesign, Microsoft Word, CapCut) | `assets/images/edboard.png` |
| 5 (`#hobbies` & `#contactme`) | Three hobby cards (Playing Games, Watching Football, Watching Movies) plus footer with email, phone number, Instagram, and Facebook links | `assets/images/valo.png`, `assets/images/mu.png`, `assets/images/movie.png` |

---

## Website of Interest

| Decision | Your plan |
| --- | --- |
| Topic | Inside Scoop (Malaysian artisanal ice cream parlour website — multi-page site with `index.html` and `newflavours.html`) |
| Site purpose | Showcase Inside Scoop's brand identity, newest Little Scoopers flavours, signature menu flavours, founder backstory, store location, customer reviews, and contact/social channels |
| Audience | Ice cream fans, local visitors in Penang/Malaysia looking for store directions, and customers browsing classic or seasonal flavours |
| Five pages or five sections | 1. Home (`#home` — Brand Title & Staff Hero), 2. Store & New Flavours Promo Cards (`.info` linking to Google Maps & `newflavours.html`), 3. Signature Flavours (`#signatureflavours`), 4. About Us (`#aboutus` — The Inside Scoop Couple), 5. Cool Feedback (`.feedback-section`) & Contact Us (`#contactus` footer) — plus dedicated `newflavours.html` page |
| Colors and fonts | Colors: Warm Cream (`#fffbc4`) for navbar, cards, About Us, and New Flavours sections; Golden Yellow (`#ffce3b`) for hero, promo section, and buttons; Light Sky Blue (`rgb(218, 238, 255)`) for Signature Flavours; Alice Blue (`aliceblue`) for Feedback; Dark Charcoal (`rgb(55, 55, 55)`) for body/footer; Orange (`#fb6a03`), Royal Blue (`rgb(1, 47, 251)`), and Cyan (`rgb(1, 226, 251)`) hover accents. Fonts: `'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif` for headings, nav, buttons, and cards; `Arial, Helvetica, sans-serif` for base body |
| Layout method | HTML5 semantic structure across two linked HTML pages (`index.html` and `newflavours.html`), Bootstrap 5.3.9 grid (`.container`, `.row`, `.col-12`, `.col-md-4`, `.col-md-6`, `.col-md-8`), custom CSS Grid (`.ice-container` 3-column desktop grid), and Flexbox (`.menu-links`, `.feedback-box`) |
| Main responsive change | Stacking promo cards (`col-12 col-md-6`), About Us columns (`col-12 col-md-6`), and New Flavours cards (`col-12 col-md-4`) vertically on mobile; switching `.ice-container` from 1 column on mobile to 3 equal columns (`repeat(3, minmax(0, 1fr))`) at `min-width: 768px`; and wrapping customer feedback cards with `flex: 1 1 280px` |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1 (`#home`) | Brand mark logo, "Inside Scoop" header title, and rounded staff group hero banner | `assets/images/ice-cream-logo-transparent.png`, `assets/images/staff.png` |
| 2 (`.info` & `newflavours.html`) | Paired cards for "Find The Nearest Store" (Google Maps link to Inside Scoop Noordin One) and "View Our Newest Flavours" (links to `newflavours.html` featuring Frozen Hot Chocolate, Cookie Nomster, and Berry Fruity) | `assets/images/noordin.png`, `assets/images/littlescoopers.png`, `assets/images/trio.png`, `assets/images/frozen.png`, `assets/images/cookie.png`, `assets/images/berry.png` |
| 3 (`#signatureflavours`) | 6 signature flavour cards (Rocher, Cookies & Cream, Blueberry Yoghurt, Unicorn, Raspberry Sorbet, Mint Chocolate Chip) with descriptions | `assets/images/rocher.png`, `assets/images/cnk.png`, `assets/images/by.png`, `assets/images/uni.png`, `assets/images/rs.png`, `assets/images/mcc.png` |
| 4 (`#aboutus`) | Founder photo and story of Edmund and Shiew Li (Gelato University, Italy) | `assets/images/owners.png` |
| 5 (`.feedback-section` & `#contactus`) | Three customer review cards plus footer with email (`aiskrim@insidescoop.com.my`), WhatsApp customer service link, Facebook, Instagram, and TikTok | Text content & external links (no extra image assets needed) |

---

## Asset list

| Site | File name or asset | Where it came from | Permission or license note | How it is used |
| --- | --- | --- | --- | --- |
| My Portfolio | `me.png`, `background.png` | Personal portrait photo and background graphic | Own personal assets cleared for coursework use | `me.png` used in `#home` hero; `background.png` used as full-page CSS `background-image` |
| My Portfolio | `sxc.png`, `sxi.png`, `forward.png`, `colegacy.png`, `insidescoop.png`, `edboard.png` | Personal / school / workplace photos (enhanced for clarity with AI assistant) | Personal and educational project photos cleared for coursework | Used in `#education`, `#workexperience`, and `#schoolclubs` cards |
| My Portfolio | `valo.png`, `mu.png`, `movie.png` | Game, football, and movie poster/promotional imagery | Used under educational fair use for student portfolio project | Displayed in the three `#hobbies` cards |
| Website of Interest | `ice-cream-logo-transparent.png` | Custom transparent PNG brand mark created for project | Created/adapted for educational coursework showcase | Displayed in navbar `.brand-mark` and hero `.title-mark` across both pages |
| Website of Interest | `staff.png`, `noordin.png`, `owners.png` | Inside Scoop team, Noordin One storefront (clarified), and founders photos | Brand/storefront imagery used for educational coursework | Used in `#home` hero, `.info` store card, and `#aboutus` section |
| Website of Interest | `littlescoopers.png`, `trio.png`, `frozen.png`, `cookie.png`, `berry.png`, `rocher.png`, `cnk.png`, `by.png`, `uni.png`, `rs.png`, `mcc.png` | Inside Scoop flavour & Little Scoopers promotional visuals | Brand product imagery used for educational coursework | Used in `.info` promo card, `#signatureflavours` grid, and `newflavours.html` |

---

## Problems to check early

| Problem | How you check it | Fix or backup plan |
| --- | --- | --- |
| Broken image paths | Open `index.html` and `newflavours.html` in browser and inspect DevTools Console/Network for `404` errors on `assets/images/...` | Verify exact lowercase filenames and `.png` extensions inside `assets/images/` and ensure relative paths match |
| Navigation & multi-page links | Click every anchor link (`#home`, `#education`, `#signatureflavours`, etc.), `newflavours.html` link, Google Maps link, and WhatsApp/social links | Confirm section `id` attributes match `href` targets and relative links (`index.html#home`) return cleanly from `newflavours.html` |
| Mobile layout & navbar collapse | Test at `390px` width in DevTools Responsive Mode; check that portfolio's `navbar-toggler` expands `#mainNavbar` and Inside Scoop's `.menu-links` wrap cleanly | Use Bootstrap's `bootstrap.bundle.min.js` for navbar toggling, keep `overflow-x: hidden` on wide sections, and adjust `.info-card` / image `min-height` on small viewports if images stretch |
| Text contrast & typo polish | Visually scan all sections for contrast and proofread copy (`Enginering`, `enviroment`, `expereince`, `espeically`, `bagpacks`) | Fix minor spelling typos in HTML paragraphs and ensure white text maintains strong contrast over `background.png` |

---

## Presentation notes

### My Portfolio

- **Purpose of the site:** To showcase my educational journey, retail and F&B work experience, school Editorial Board leadership, creative/office software skills, hobbies, and contact information in a structured, responsive single-page portfolio.
- **One design choice:** Pairing Bootstrap's responsive 12-column grid for asymmetric text-and-photo sections (such as the alternating `col-md-8` and `col-md-4` work experience rows) with pill-shaped white skill badges and rounded photo frames so each section is visually distinct against the dark background.
- **The HTML or CSS that I show, and why it gives this result:**
  ```css
  .skill-box {
      display: grid;
      gap: 24px;
  }

  @media (min-width: 768px) {
    .skill-box {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
  }