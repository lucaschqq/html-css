# Project plan

## My Portfolio

| Decision | Your plan |
| --- | --- |
| Site purpose | Showcase my front-end web work, skills, and project feedback in a clean personal portfolio |
| Audience | Instructors, assessors, potential collaborators, or employers reviewing my HTML/CSS/Bootstrap work |
| Five pages or five sections | 1. Hero / Intro, 2. About / Overview, 3. Skills & Progress, 4. Projects / Work, 5. Feedback & Contact |
| Colors and fonts | [Confirm exact hex colors and font families used in your portfolio CSS] |
| Layout method | HTML5, custom CSS, and Bootstrap grid/flexbox utilities and card components |
| Main responsive change | Stacking multi-column grids and cards cleanly on narrow screens while preventing horizontal overflow |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1 | Intro / heading and quick navigation to sections | [Profile / hero visual or icon if used] |
| 2 | Short introduction and overview of my work | [Portrait or graphic asset if used] |
| 3 | Technical skills and accessible progress bars | Skill icons or badges (if any) |
| 4 | Highlighted web work (including project previews/links) | Project preview images (PNG/JPG) |
| 5 | Feedback cards and contact links | [Avatar/icon assets if used] |

## Website of Interest

| Decision | Your plan |
| --- | --- |
| Topic | Inside Scoop (ice cream shop / parlour website) |
| Site purpose | Present Inside Scoop's flavours, store locations, team/atmosphere, and contact/social links clearly |
| Audience | Ice cream fans and visitors looking for flavours, outlets, opening/contact info, and social updates |
| Five pages or five sections | 1. Hero / Brand Intro, 2. New Ice Cream Flavours, 3. Store Locations, 4. Staff / Team Showcase, 5. Contact & Social Links |
| Colors and fonts | Brand palette and typography chosen to match Inside Scoop's look ([fill in exact colors & font names]) |
| Layout method | HTML5, custom CSS, and Bootstrap grid, flexbox, and card layouts |
| Main responsive change | Keeping cards, images, and social/flavor rows aligned without horizontal overflow or cropped/unbalanced images |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1 | Brand headline, intro copy, and logo/hero visual | Transparent PNG logo / hero image |
| 2 | Featured and new ice cream flavours in structured cards/rows | Flavour / product photos |
| 3 | Store location details and outlet information | Storefront / location photos |
| 4 | Staff / team section with balanced imagery | Staff photos sized to fit containers cleanly |
| 5 | Contact details and social media links | Social icons or links |

## Asset list

| Site | File name or asset | Where it came from | Permission or license note | How it is used |
| --- | --- | --- | --- | --- |
| My Portfolio | [e.g., `profile.png` / project images — list actual filenames] | [e.g., Own photo / course asset / stock source] | [Confirm license/permission for each file] | Used in hero, project cards, or feedback/skill sections |
| Website of Interest | Transparent PNG logo (`[confirm filename]`) | Created with AI assistant / [confirm source] | [Confirm permission/usage terms for assessment] | Displayed in header/brand area |
| Website of Interest | Flavour, storefront, and staff images (`[confirm filenames]`) | [Confirm exact source/URLs for each image] | [Confirm license/permission for each image] | Styled inside cards and sections with centered/consistent framing |

## Problems to check early

| Problem | How you check it | Fix or backup plan |
| --- | --- | --- |
| Broken image paths | Open pages in browser and inspect broken image icons or DevTools Network/Console | Fix relative paths (`./` or folder names), match exact letter case, or replace with a verified local image |
| Navigation links | Click every navbar, section anchor, and footer/social link in the browser | Fix `href` targets/IDs and ensure active/collapsed mobile menu links work properly |
| Mobile layout | Resize browser / use DevTools responsive view at 390px and check for horizontal scroll | Use Bootstrap responsive columns/gutters, constrain media widths, and apply `overflow-x: clip` where needed |
| Missing content | Scan every planned section from top to bottom against the checklist | Fill in placeholder text/alt attributes and verify all five planned sections are complete |

## Presentation notes

### My Portfolio

- Purpose of the site: To present my front-end web layout work, skills, and feedback clearly across desktop and mobile viewports.
- One design choice: Using consistent card/row layouts and accessible progress indicators to keep sections scannable.
- The HTML or CSS that I show, and why it gives this result: [Pick one specific HTML block + CSS/Bootstrap rule from your portfolio and explain how it controls layout, spacing, or accessibility.]

### Website of Interest

- Purpose of the site: To showcase Inside Scoop's ice cream flavours, store locations, staff imagery, and contact/social links in a cohesive layout.
- One design choice: Aligning paired product/storefront/staff visuals and card components so sections stay balanced and readable.
- The HTML or CSS that I show, and why it gives this result: [Pick one specific HTML/Bootstrap/CSS snippet from your Inside Scoop site—such as card/image sizing or flex/grid alignment—and explain the exact visual effect.]

### One technical fix

- The site, and the layout or responsive problem: [Name the site] — horizontal overflow / sideways white bar on narrow mobile screens or image/card alignment issue.
- The code that I changed, and why: Added `overflow-x: clip` (and adjusted Bootstrap responsive classes/image sizing) so overflowing elements don't push the viewport wider while keeping sticky/layout behavior intact.
- How I checked it in the browser, and what I saw: Tested in browser responsive mode across widths and confirmed no unwanted horizontal scrollbar appeared and elements stayed aligned.

| Site | File name or asset | Where it came from | Permission or license note | How it is used |
| --- | --- | --- | --- | --- |
| My Portfolio | `sxc.png`, `sxi.png`, `forward.png`, `colegacy.png`, `edboard.png` (clarified versions) | Original/provided photos enhanced for clarity using AI assistant | Personal / school / project photos cleared for coursework use | Used in portfolio project/gallery cards and overview sections |
| My Portfolio | `ps.png` & Premiere Pro (`Pr`) icon (`300x200`) | `ps.png` reference; `Pr` icon generated with AI assistant to match style and `300x200` ratio | Created for educational portfolio coursework | Displayed as matching skill/software icons in the Skills / Tools section |
| Website of Interest | `insidescoop.png` (clarified version) | Storefront photo enhanced for clarity using AI assistant | Used for educational coursework showcase | Displayed in the Store Locations / brand showcase section of the Inside Scoop site |