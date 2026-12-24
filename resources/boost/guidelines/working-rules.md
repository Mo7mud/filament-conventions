# Working Rules

Standing rules from the project owner for every project of the team.

## Flexibility: everything from the panel

- No operational values in code: prices, countries, currencies, texts, colors, time limits, rules and links are settings in the panel, and their defaults come from seeders.
- Never hardcode a single business behavior. When customers might do something differently, build every option and let them choose in the panel, either at the moment of the action or as a setting (per company or per tenant where the project has tenants).
- Anything that holds a number or could take more than one value is a panel setting, with no exception and for no reason: thresholds, counts, limits, durations, and the contents of presets and ready-made templates (set by the platform for every tenant, then editable by the tenant after it picks one). Only its default lives in code, in the setting's definition or a seeder.
- When planning a feature, do not ask the owner to pick one behavior; build the options and the setting or action choice that switches between them. Ask only when the options themselves are unclear.

## Floating menus, not side panels

- Menus and lists opened from the top bar of any interface (notifications, account, themes, quick actions) open as a floating window under their button, like the account menu, never as a side panel that slides over the page. In Filament panels this is built with the shared tools (see Filament Panels, "Topbar menus").

## One person, accounts in several tenants

- In a project with tenants, a user is unique within its tenant only: the same email, phone and password may open accounts in several tenants.
- Where the address does not tell the tenant (the platform's main domain, a phone app), sign-in takes the email or phone and the password only: one matching account goes straight in, several are listed by their tenants' names for the person to choose, and no other tenant is ever shown. Never a public search or list of tenants.
- Each tenant has a public link on the platform's main domain (`/open/{tenant ULID}`) with a QR code in its panel, that opens the phone app on the tenant (Android App Links and iOS Universal Links, set from the platform panel) or a page with the app's stores and the sign-in. A tenant's own domain is never an app link, since an app's domains are fixed when it is built.

## Two-factor authentication is never required

- Two-factor authentication is each user's own choice, turned on from their profile, in every panel and every app. Nothing requires it: no setting, role, panel or middleware forces a user to turn it on.

## Dependencies and licenses

- Libraries only under MIT, BSD, Apache 2.0 or ISC; never GPL or AGPL. Fonts under OFL, icons under open licenses, and no images without a license.
- Every new dependency needs the owner's approval.

## Full features, not a minimal version

- Build each user role's area (staff, customers, field workers, admins) to the level of the best competitors, not as a bare minimum screen.
- Before building or declaring done any role-facing area, check the project's competitor comparison documents when they exist, and build to that level, or tell the owner up front exactly what is left out and why.
- Verify the result in a real browser (screenshots), not only with tests.

## Decisions once, in the shared places

- A decision, rule or instruction the owner gave in one project holds in every project: before building or asking, search the starter kit, then Cademia (the reference project), then these guidelines. Never ask again what one of them answers.
- What fits every project (Filament screens, public website behavior, dashboards, privacy, tenancy, tables, guides) is built in the starter kit or written into these guidelines, then pulled into the product; never only in the product.
- When the owner repeats an instruction, it is missing from these guidelines: add it here in the same change.
- Plan limits and gates come only from the owner. A limit copied from another project is not a decision: trace where it came from and ask the owner before it gates anything a customer needs.
- The owner runs the development server; use its address directly and never start another one.

## Names the owner uses

- `Mo7mud/filament-starter` is "الحزمة البادئة" (the starter package), never "القالب". "القالب" means an appearance template only (a site template, a theme).

## Passwords

- The minimum password length is 8 characters for every account, platform operators included.

## Tests on MySQL

- The servers run MySQL or MariaDB (the two are compatible), and they show errors SQLite hides (strict types, key lengths, grouping, date functions), so every test run is on MySQL and none on SQLite, not even a quick one (owner's order 2026-12-25): `phpunit.xml` sets `DB_CONNECTION=mysql` and a separate `<project>_test` database, and the user and password come from `.env`. The GitHub workflow stays as every project has it.
- Never point the tests at the development database: `RefreshDatabase` wipes it. The local database user may create `<project>_test_*` for parallel runs.

## Code map and package sources

- The graphify code map rebuilds itself after every commit through its git hook. Never rebuild it by hand, and never tell anyone to run `graphify update .` after an edit.
- Reading `vendor` is forbidden. When unsure about a package's API, use Laravel Boost's `search-docs`.

## Judge each screen as its user would

Tests pass on screens that are still wrong. Before declaring a screen done, look at its screenshot (desktop and phone, Arabic and English) and check:

- The main action of the page is the largest and first thing in reading order (the right side in Arabic); helpers (calculators, summaries, side info) take the smaller column.
- Every field is as wide as what it holds: an amount, a phone number, a date or a count never stretches across a wide form. A wide form puts its fields two or three to a row; a long text (a message, an address) takes the whole row.
- A form used in a narrow column and on a wide page adapts to its own width (CSS container queries, `@container`), not to the screen width.
- No holes: rows of cards, stats and fields are full, and a lone item is merged or completed.
- Every picture, title and button of a card that has a page opens that page.
- Every link leads where its label says, without a login the visitor did not ask for.
- Text alignment and the order of picture and text follow the language's direction.

## Standard Arabic inside the project

- Every Arabic text inside the project is Modern Standard Arabic (فصحى), never colloquial: translation files, interface text, demo data, default texts in migrations, notification templates, tests and documentation files.
- Chat replies to the owner may stay colloquial; only what is written into the project must be فصحى.
- Preferred terms: هاتف (not موبايل)، رمز (not كود)، الراتب (not المرتب)، الأموال (not الفلوس)، الطابق (not الدور for floors).
- Code that parses what users type (keywords, yes/no words in importers) may also accept colloquial forms.
- Default texts already stored on a live server change through a data migration that updates them only when they are still unchanged.
