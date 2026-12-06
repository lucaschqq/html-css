# Viewport test record

Test both websites before you submit them. In the "Result" column, write what you saw, not only a check mark.

## My Portfolio

| Width | Check | Result |
| --- | --- | --- |
| 390px | Navigation, text, images, section order, sideways scrolling | Navbar collapses into the Bootstrap hamburger menu (`#mainNavbar`) cleanly. All grid columns (`col-12`) stack vertically in section order (Home, Education, Work Experience, School Clubs, Hobbies, Contact Me). White text is readable over `background.png`, and `.skill-box` stacks into a single column. No sideways scrolling, though `min-height: 600px` on `.me-info img` and `min-height: 400px` on `.work-img` stretch narrow mobile images vertically. |
| 768px | Tablet spacing, repeated items, image sizes | Navbar remains collapsed (`navbar-expand-lg` expands at 992px). Home, Work Experience, and School Clubs switch to side-by-side 2-column layouts (`col-md-6` and `col-md-8`/`col-md-4`). Education and Hobbies cards wrap nicely with `gap: 48px` (`max-width: 300px`), and `.skill-box` switches to a 3-column CSS grid. |
| 1200px | Desktop layout, line length, spacing | Navbar expands horizontally with links aligned right (`ms-auto`). Content sits centered inside Bootstrap `.container` wrappers with comfortable line lengths in `col-md-4` and `col-md-6` text blocks. Work Experience alternates image-left/text-right and text-left/image-right cleanly, and the footer splits into Contact Me (`col-md-8`) and Socials (`col-md-4`). |

Links that I tested:

* `#home` (Navbar brand "Lucas Cheong" and "Home" link) – scrolls smoothly to the top introduction section.
* `#education` – jumps to the Education section.
* `#workexperience` – jumps to the Work Experience section.
* `#schoolclubs` – jumps to the School Clubs & Skills section.
* `#hobbies` – jumps to the Hobbies section.
* `#contactme` – jumps to the footer Contact Me section.
* `https://www.instagram.com/lucas.chq/` – opens Instagram profile.
* `https://www.facebook.com/profile.php?id=100092351199310` – opens Facebook profile.

Images that I checked:

* `assets/images/background.png` (CSS background) – loaded properly across the page body.
* `assets/images/me.png` – loaded; alt text verified (`"picture of someone in a suit,taking a mirror pic,wearing a watch,white phone"`).
* `assets/images/sxc.png` – loaded; alt text verified (`"picture of school,cars,gate,trees around"`).
* `assets/images/sxi.png` – loaded; alt text verified (`"picture of school,malaysia flag,cross,white building"`).
* `assets/images/forward.png` – loaded; alt text verified (`"banners,college name on the banners,"`).
* `assets/images/colegacy.png` – loaded; alt text verified (`"storefront,store logo on top,white logo,mannequins,clothes"`).
* `assets/images/insidescoop.png` – loaded; alt text verified (`"shopfront,yellow logo,"`).
* `assets/images/edboard.png` – loaded; alt text verified (`"group picture,huddled up,smiling,in uniform,wearing ties"`).
* `assets/images/valo.png` – loaded; alt text verified (`"Game,red background,game characters grouped together"`).
* `assets/images/mu.png` – loaded; alt text verified (`"football players,huddled up,shows upcoming matches"`).
* `assets/images/movie.png` – loaded; alt text verified (`"movie,four kids,on bicycles,red sky,wearing bagpacks"`).

One fix that I made after the tests:

* **Problem:** The `<footer>` element was missing its closing `</div>` for `<div class="container">`, and fixed `min-height` rules (`600px` and `400px`) stretched mobile images vertically at `390px`.
* **Change:** Added descriptive `alt` text to all images, added the missing closing `</div>` inside `<footer>`, and refined image scaling/framing across viewports.

## Website of Interest (`index.html` & `newflavours.html`)

| Width | Check | Result |
| --- | --- | --- |
| 390px | Navigation, text, images, section order, sideways scrolling | Brand logo and navigation links wrap cleanly via flexbox without horizontal overflow. On `index.html`, promo cards, Signature Flavours, About Us, and Cool Feedback stack vertically in order. On `newflavours.html`, the full-width `trio.png` banner scales down, and the three flavour columns (`col-12`) stack cleanly with readable text on the `#fffbc4` background. |
| 768px | Tablet spacing, repeated items, image sizes | Navigation links sit beside the brand mark in `.container` (`max-width: 1000px`). On `index.html`, the two info cards and About Us blocks sit side-by-side (`col-md-6`). On `newflavours.html`, Frozen Hot Chocolate, Cookie Nomster, and Berry Fruity sit side-by-side in a 3-column row (`col-md-4`) with rounded `.ice-card img` borders (`30px`) and `object-fit: cover`. |
| 1200px | Desktop layout, line length, spacing | Content stays centered within `.container` (`max-width: 1000px`) with comfortable text line lengths across paragraphs and feedback cards. Both pages share the `#fffbc4` navbar and dark `rgb(55, 55, 55)` footer split into Contact Us (`col-md-8`) and Socials (`col-md-4`). |

Links that I tested:

* `index.html#home` (Navbar brand logo and "Home" link on both `index.html` and `newflavours.html`) – returns to/scrolls to the Inside Scoop home section.
* `index.html#signatureflavours` – jumps to the Signature Flavours section.
* `index.html#aboutus` – jumps to the About Us section.
* `#contactus` – jumps to the footer Contact Us section on the current page.
* `https://www.google.com.my/maps/place/Inside+Scoop+Noordin+One/...` ("Find Us") – opens Google Maps location for Inside Scoop Noordin One.
* `newflavours.html` ("View New Flavours") – navigates to the New Flavours page.
* `https://api.whatsapp.com/send/?phone=60126232971&text=Hey+Inside+Scoop+Team!` ("Customer Service") – opens WhatsApp chat link with pre-filled greeting.
* `https://www.facebook.com/MYinsidescoop/` – opens Inside Scoop Facebook page.
* `https://www.instagram.com/myinsidescoop/?hl=en` – opens Inside Scoop Instagram page.
* `https://www.tiktok.com/@insidescoopmy?lang=en` – opens Inside Scoop TikTok page.

Images that I checked:

* `assets/images/ice-cream-logo-transparent.png` (Navbar & Hero) – loaded; descriptive alt text confirmed on `index.html` (`"picture of ice cream inside a cone,yellow ice cream,white cone"`), while `alt=""` on `newflavours.html` should be updated to match.
* `assets/images/staff.png` – loaded; descriptive alt text confirmed (`"staff grouped together,some holding cups,some holding balloons,wearing grey aprons"`).
* `assets/images/noordin.png` – loaded; descriptive alt text confirmed (`"picture of shopfront,sign board, glass door with wooden handles"`).
* `assets/images/littlescoopers.png` – loaded; descriptive alt text confirmed (`"three ice creams,red ice cream,blue ice cream,chocolate ice cream,each inside cups,blue background"`).
* `assets/images/rocher.png` – loaded; descriptive alt text confirmed (`"3 brown ice cream,pink background,ice creams inside a cup"`).
* `assets/images/cnk.png` – loaded; descriptive alt text confirmed (`"3 white ice cream,blue background,ice creams inside a cup"`).
* `assets/images/by.png` – loaded; descriptive alt text confirmed (`"3 pink ice cream,blue background,ice creams inside a cup"`).
* `assets/images/uni.png` – loaded; descriptive alt text confirmed (`"3 blue and white ice cream,blue background,ice creams inside a cup"`).
* `assets/images/rs.png` – loaded; descriptive alt text confirmed (`"3 red ice cream,pink background,ice creams inside a cup"`).
* `assets/images/mcc.png` – loaded; descriptive alt text confirmed (`"3 green ice cream,green background,ice creams inside a cup"`).
* `assets/images/owners.png` – loaded; descriptive alt text confirmed (`"a couple sitting down on a red bench,holding ice cream, sign-board in the background,behind a store"`).
* `assets/images/trio.png` – loaded; descriptive alt text confirmed (`"3 ice cream side by side,red ice cream,blue ice cream,brown ice cream, ice creams in cups,blue background with stars,little scoopers logo on the left"`).
* `assets/images/frozen.png` – loaded; descriptive alt text confirmed (`"brown ice cream,ice cream in a cup,blue background with stars"`).
* `assets/images/cookie.png` – loaded; descriptive alt text confirmed (`"blue ice cream,ice cream in a cup,blue background with stars"`).
* `assets/images/berry.png` – loaded; descriptive alt text confirmed (`"red ice cream,ice cream in a cup,blue background with stars"`).

One fix that I made after the tests:

* **Problem:** In the first version of the HTML, `<header>` sat inside `<main>` on `index.html`, and on `newflavours.html` the new flavour cards (`frozen.png`, `cookie.png`, `berry.png`) needed consistent cropped framing and styling within `.new-flavour-section`.
* **Change:** Moved `<header>` outside above `<main>` and added `.new-flavour-section` and `.ice-card img` rules (`object-fit: cover`, `border-radius: 30px`, and `#fffbc4` background) in `custom.css` so the three flavours align evenly across desktop and mobile viewports.