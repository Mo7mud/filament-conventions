# Public Websites

Standing rules from the project owner for every public website a project serves (a tenant's landing page and its pages, or a platform's own site), whatever the template.

## Content and visibility from the panel

- Every text, picture, list, link and color of a template comes from the panel, with defaults from seeders; nothing on the page exists only in code or only in demo data. Whatever the page shows has its screen in the panel.
- Every home page section can be shown or hidden and reordered from the panel. The switch sits on top of the section's own content tab (and in one list of all sections for the order); an empty section hides itself.
- Every visual detail of a template is set from the panel, not only its colors: the corner radius of cards, whether cards have borders and their color, the card background and the page background, each for light and dark mode. Empty means the template's own default, so the reference look stays until the customer changes it. These are website settings shared by every template, never one template's own content: the starter kit gives them to each template as CSS variables (`--site-card-radius`, `--site-card-bg`, `--site-border`, `--site-page-bg`, set per mode), and every template reads them with its own values as the fallback (`var(--site-card-bg, #fff)`).
- A value some customers do not want public (a campaign's goal and raised amount, prices, counts) has a panel switch; the page then shows what is left (the progress only, for example).
- Every website setting (template, sections, hero picture, search engine details, analytics and codes) is open on every plan; only premium and paid templates, and the hero video, have their own limits.
- The hero video is closed to every tenant until the platform opens it, on a plan or for one tenant alone (a `closed` switch in the module's `limits`); the tenant then chooses the picture or a video over it from its own panel, and may return to the picture at any time.
- A hero video works in every template through shared code, never in one template: the picture shows first and the video loads after the page, silent and looping, with a pause button and a shade in the brand's dark color that is heavier on the text's side. Phones, saved data and reduced motion keep the template's own hero with its picture. An MP4 for every browser and a lighter WebM (AV1), 1280×720, 10 to 20 seconds, within the size the platform sets. Never on the platform's landing page.
- A platform's landing page is always shown; it has no switch to hide it.
- Wording that depends on the customer's kind (association or foundation, school or academy) comes from a setting, not from code.

## Pages, not one long page

- Each subject has its own page: about, contact, the list of each kind of record, each record's page, policies. Platform pages belong to the platform only; each tenant has its own pages, edited from its own panel.
- The home page shows a limited number of each list (the newest or featured) with a "view all" link; the list page has search, filters and pagination.
- The top menu holds the pages only, in the design reference's order; home page sections without a page of their own never go into the menu. An entry opens the subject's page (`/gallery`, `/news`), never its section on the home page.
- A page's address never collides with a panel's path (`/app`, `/admin`, `/platform`, `/donor`...): a template gives such a page another address, and every link uses the address the system gives, never a hand-built one.

## Sharing

- Every public page that can be shared has share buttons: each record's page (a campaign, an event, an album, a sponsored person, an article) and the pages people pass on (a sponsorship or donation page). The buttons are WhatsApp, Facebook, X, Telegram, copy the link, and the phone's own share sheet (`navigator.share`) where the browser has one. Each network shows as its icon in its own color, never its name as text; the name is in the button's `aria-label` and `title`. They stand out where the visitor looks first: on the page's main picture, or in a bar at the top of the page when it has none; never a small card further down.
- The shared link carries the network it was shared on (`utm_source`), so the reports tell which network brought the visitor. Build the links with one shared helper (in the starter kit `Modules\Site\Data\ShareLinks::for()`), never by hand in each page.

## Layout

- A website's content fills the window at every width, responsively: the side space and the letters grow with the window. Never a fixed column in the middle of a wide screen; only a long text to read (an article, a policy) keeps a comfortable line.
- Text never touches or crosses a drawn line (a timeline, a border): the line has its own column or space beside it.
- The first part of a page (its hero) fits the window with the top bars on a common desktop screen; its picture is cut by the window's height, never stretching the part.
- Moving parts (sliders, moving words) do not stop when the pointer passes over them; a pause button and the visitor's reduced-motion setting stop them.
- A long screenshot scrolls inside its own window with a visible scroll bar and moves down slowly by itself once it appears on the screen, under a mouse-wheel mark alone, with no words. The pointer (or a finger, or keyboard focus) stops it, and the visitor scrolls it by hand; it goes on when they leave. A magnifier button on every picture, or a press on the picture itself, opens that picture alone in a window of about two thirds of the screen with zoom buttons. It is never a gallery: no arrows, no counter and no small pictures of the others.
- A page's background is seen at a glance, in light and in dark: its pattern or colour is clear at the sides and calmer behind the text, and the sections of a long home page alternate their grounds. A pattern that needs looking for is not a background.
- Dark surfaces and the dark mode lean to blue or green, never to brown or red.
- Decorative patterns (lattices, stars, line drawings) stay faint, about a tenth of their color's strength: seen when looked for, never competing with the text or the pictures over them.
- The menu's prices link goes to the plans section of the platform's home page from every page; the prices page stays for its own links. A link to a section stops it under the sticky header and closes the phone menu.
- Plan cards share one height with their buttons on one line, and one or two plans stand in the middle.
- Whoever signs up chooses their own plan among those shown on the website: a plan's button opens the form with it, a sign-up with no plan chosen goes to the plans section, and a lone plan is taken at once. Never a hidden setting that picks the plan or closes sign-up.
- Tajawal is the default font of every template, the platform's and the tenants', for headings and texts alike, served from the project's own files. A template takes another font only when the owner asks.
- Phone app screens shown on a website are interactive: real screenshots inside a phone frame, with tap areas that open the next screen and a back button; the pictures and the tap areas come from the panel, and the screens after the first load on the first tap.
- Screenshots of the system on a website are taken again whenever the screens they show change. Each shows the whole page from top to bottom, in the hero and everywhere else: the content to its last row with inner scrolls opened, and the whole side menu, its groups folded as needed to fit beside the content.
- A screenshot of the system shows the whole page, its full length, not only the part a window shows: when the panel scrolls inside its layout, the screenshot grows by what that inner area hides.
- Screens of a phone app are the app's real ones, all shown side by side and whole, never cut, each under the name of the role that uses it; the pictures, roles and texts come from the panel.
- The page's main action is the largest column and comes first in reading order: on a donate page the form takes two thirds on the start side (the right in Arabic), and the summary and the calculator take the last third.
- A contact page always has a contact form: the form on two thirds on the start side, the other ways to reach the organization (phone, WhatsApp, email, address, hours) on the last third, and the map of its address across the page under them.
- A card's picture opens the same page as its title (a duplicate link kept out of the tab order with `tabindex="-1"` and `aria-hidden="true"`).
- Forms follow "Judge each screen as its user would" in Working Rules: fields as wide as their content, two or three to a row on a wide form, container queries for forms used in narrow and wide places.
- Text alignment and the order of picture and text flip with the language's direction.
- Every page of every website has the back-to-top button of Filament Panels (`@include('core::back-to-top')` before `</body>` in each layout, a product's own layout included).

## Maps

- Maps use a free engine that needs no key or account: the OpenStreetMap embed (`openstreetmap.org/export/embed.html` with a marker), allowed in the security policy (`frame-src`). Never a Google Maps embed or a paid map service without the owner's approval.
- The organization's location is one field in its site settings that takes coordinates or a link from any map service (Google, Apple, OpenStreetMap, including short links), stored as coordinates. The server follows a short link only on the map service's own hosts.
- The map has a link that opens the place in the map service.

## Photo galleries

- A gallery is albums, never one long list of photos: each album has a title, date, category and cover, and the gallery page filters them by category and year, with search and pagination. A record with photos (a campaign, an event) has its own album, so a photo is uploaded once. A sponsored person's album shows on their own page only, never among the gallery's albums.
- Every uploaded photo is converted to WebP (a large size and a thumbnail) with its metadata (EXIF, location) removed, and the original is not kept.
- Photo storage has a limit per plan, set from the platform panel; the trash counts toward it.
- A photo showing beneficiaries stays off the website until their consent (or their guardian's) is recorded.
- An album has a description that tells the visitor what happened, where, how and for whom, and a place with its date. Its page puts the album (the photos first, then the details and the description in paragraphs under them) on two thirds at the start side, and on the last third the record it belongs to (a campaign with its donate button, an event), the gallery's search, filters and order, and the other albums with their covers.
- On every record's page (an album, a campaign, an event, an article, a sponsored person) the pictures stand above the text, never under it.
- The home page shows the latest photos in a row that moves by itself, each with its name on hover (always on a touch screen). A photo there opens its album, not the photo alone; the album's own page opens a photo in the full-screen viewer.
- Each kind of card (campaign, event, sponsored person...) has its own look, so a visitor tells them apart at a glance, and a card with a page opens it.
- A beneficiary's documents (medical reports, social research, papers) each carry a visibility the organization chooses: internal only (the default), the sponsors in their portal, or every visitor once the consent of the person or their guardian is recorded.

## Match the reference design page by page

- Each page is ported from the reference's own code for that page, with its sizes, grid, shades and motion read from the source files: a page often uses another component than its home section (a gallery page with a bento grid where the home page has a sliding row), so never reuse the home section for a page without comparing them.
- Each page takes the background of the same page in the reference design (measure the computed colors; a reference often uses different colors for the home page and the inner pages), plus its decorations (glows, shapes) and the footer picture.
- Check every page in light and dark mode against the reference before calling it done.

## Templates and demos

- Every behavior the owner asks for holds in every template: build it in the shared views or services, never in one template only. A template that draws a page itself follows the same behavior.
- A new design is added as another selectable template beside the existing ones, never in their place. When the owner gives a reference design, it is copied exactly (layout, sizes, colors, motion), then the owner chooses per part between it and the current one, or a merge of both.
- The demo tenant shows every feature of every template with realistic content and pictures, and no real personal data, so the owner can judge each part in the browser.
- Pictures of people, generated or stock, show men, boys, and girls under 12 only: never a woman, not even in the background. A text about a woman gets a picture without people. Each picture shows what its own record says, and none carries a brand, a readable text or a recognisable face.
- The demo data fills every screen of every panel: no empty list, card or chart. It covers a long period (a year, the work growing month by month, up to today) so each period of the dashboard and its charts has a shape, and its figures look like a healthy business: its net is positive. A year lived day by day goes through the same actions the screens use, at each day's own time.
