# Filament Panels

Standing rules from the project owner for every Filament panel of the team. Before writing Filament code you are not sure about, check "Verified Filament facts" below, use Boost `search-docs`, or read the installed source in `vendor/filament`; do not guess. Use only the APIs of the installed Filament version, never code from another major version. When something you needed was missing here, tell the owner so it is added to this package.

## Screens hold no business logic

- Business logic lives in action and service classes. Filament screens, Livewire components and API controllers are thin adapters that call them; a screen never calls `save()`, `create()` or `DB` itself.
- Point a simple Filament action (no modal fields) at a page method by name (`Action::make('save')->action('save')`). An action with a modal form (`schema()`) calls the page method from a closure instead, `->action(fn (array $data) => $this->sendTest($data))`, since a string handler never receives the modal data.
- Shared rules are applied through shared components (a base class, trait or helper), never by copying the same code into every screen.

## Plugins

- As few Filament plugins as possible: free, actively maintained, and under a permissive license (MIT, BSD, Apache 2.0 or ISC; never GPL or AGPL). Every new plugin needs the owner's approval.

## Tables

Every table has sorting, searching, filters, row actions and bulk actions on every column and record they can apply to, export in the common formats, and delete with a trash.

- Every column that can be sorted is `sortable()`, including relationship columns (like `tenant.name`), dates, numbers, money and statuses, and the table has a sensible `defaultSort()`.
- Every text column people look things up by is `searchable()` (names, codes, phone numbers, emails, references).
- A filter for every column that can be filtered: a `SelectFilter` for every status, type, enum, currency and relation (searchable and preloaded for long lists), a `TernaryFilter` for every yes/no column, and a date range filter (from and until) for every important date. Money and count columns that people compare get a from/to range filter.
- Secondary columns are toggleable and hidden by default: `toggleable(isToggledHiddenByDefault: true)`.
- Row actions for what can be done to one record (view, edit, and the actions that fit it), and bulk actions with row checkboxes for what can be done to many (activate and deactivate, confirm payment, and similar).
- Export in the common formats with `Mo7mud\FilamentConventions\Tables\TableExport`: `TableExport::actions($permission, 'file-name')` in the table header exports what the table shows (visible columns, current search, filters and sort) as Excel (XLSX), CSV or OpenDocument (ODS), or opens the print window (print or save as PDF); `TableExport::bulkActions($permission, 'file-name')` does the same for the selected rows. `$permission` is a permission name or a closure.
- Clicking a row opens a useful view page when one exists, not an edit modal. Editing is a button in the row and in the header of the view page. On a resource list page, `->recordAction(null)` makes the row click use the view page URL.
- Tables stay fast on tens of thousands of rows: server-side pagination, eager loading (no N+1), and indexes on the columns they sort and filter by.

## Delete and trash

- Every business table has delete on the row and as a bulk action, plus a "Trash" button with a trash icon above the table that shows the deleted rows only, with restore and permanent delete, on the row and in bulk.
- Delete is a soft delete first (`deleted_at`); permanent delete is the operator's choice from the trash.
- A record with work in progress cannot be deleted at all (an active subscription, a shipment on its way, a payment started or under review), and the reason is shown.
- A record with financial transactions is only ever soft deleted and can be restored; it is never deleted permanently. A record linked to money without transactions can be deleted permanently.
- Records that are history themselves are never deleted, not even softly: ledger and wallet entries, payments, invoices, cash movements, audit and activity logs, sent notification logs. Correct them with a reversing entry instead. Their tables still get sorting, filters and export.
- `belongsTo` relations to a model with a trash read it `withTrashed()`, duplicate checks in code use `withTrashed()`, and internal deletes (deleting a tenant, replacing an invoice) use `forceDelete()`.
- Build it with the shared tools in `Mo7mud\FilamentConventions`:
  - The model uses `Trash\Trashable` (soft deletes).
  - The rules per model are set once, in a service provider's `boot()`, with `Trash\TrashRules::define(Model::class, blocker: fn ($record): ?string => ..., kept: fn ($record): bool|string|null => ..., trashing: ..., purging: ...)`: `blocker` returns why it cannot be deleted now, `kept` returns `true` (money history) or a reason to never delete it permanently.
  - The page (List page, relation manager or custom page with a table) uses `Tables\ShowsTrash`.
  - The table passes its query through `Tables\TableTrash::scope($query, $livewire)` (in `modifyQueryUsing`), adds `TableTrash::toggle($permission)` to its header actions, `...TableTrash::recordActions($deletePermission, $purgePermission)` to its row actions, and `...TableTrash::bulkActions($deletePermission, $purgePermission)` to its bulk actions.

## Tabs: client-side only

Every tab set is a client-side tab set: Alpine.js switches tabs at once in the browser, and the server does not draw the page again.

- Build tabs with `Filament\Schemas\Components\Tabs` and `Tab` inside the form or the page content, all in the header of one card, and keep the open tab in the address with `->persistTabInQueryString()`.
- Never bind tabs to a Livewire property (`->livewireProperty(...)`): every switch then becomes a server round trip that redraws the page.
- Clusters (`Filament\Clusters\Cluster`) and sub-navigation are forbidden, since they load a new page for every tab.
- A table inside a tab: the page `implements HasTable`, uses `InteractsWithTable`, and the tab holds `EmbeddedTable::make()`.
- Relation tables on a View or Edit page are client-side tabs too, never the default relation manager tabs (bound to a Livewire property). Either use the `Mo7mud\FilamentConventions\Concerns\HasInstantRelationManagerTabs` trait on the page, or put each relation manager as a tab inside the page's own `Tabs` card with `Livewire::make(SomeRelationManager::class, ['ownerRecord' => $record, 'pageClass' => static::class])`.
- The trait loads every table with the page (lazy tables never load inside a hidden tab) and refreshes a tab's table through Livewire when the tab opens, so it shows changes made in other tabs.
- Tables update through Livewire (filters, actions, refreshes), never through a full page reload or a link to the same page.
- List page tabs (`getTabs()` on a List page) filter the table through Livewire and are allowed as they are.

- Settings pages use tabs down the side (`Tabs::vertical()`) once they pass three, and similar groups share one tab as titled sections, so the list of tabs stays short (in the starter kit: `settings_tabs` in `module.php`). On a phone the tabs lie in one sliding row above the fields.
- The platform's settings page holds the platform's own settings, and, in one tab, the values the state sets (tax brackets, insurance limits, legal terms), changed there once for every tenant without a value of its own. What concerns one tenant alone (its registration number, receipt prefix, reminders) is edited from that tenant's panel only (in the starter kit: `'law' => true` or `'platform' => true` on the setting).

## Side menu

- Every screen but the dashboard stands in a named group, and the groups come in the order of daily use: what is worked on every day first, then money and reports, then settings and system, and help last. The panel sets that order in one place (`navigationGroups()`), and a test fails on a screen left out of it.
- The platform panel's top bar has a button that opens the platform's own website in a new tab.

## Plans of a platform

- A plan is chosen by module: each module has its own card with its functions under it, taken whole or in part. What a plan leaves out loses its screens, permissions, public pages and API, and keeps its data.
- No selling points typed by hand: the plan's card on the website is written from its modules and limits.
- The platform's own tools are never offered in a plan.
- Every plan has a limit on the total storage space, beside the limits of single modules. It never refuses what visitors send (a payment proof, a request's papers).

## Topbar menus: floating dropdowns

- Everything opened from the topbar opens as a floating dropdown under its button, like the user menu: the notification bell, the theme switcher and any custom topbar menu. Never a slide-over (`slideOver()`) or a side drawer that covers the side of the page.
- The notification bell uses the shared dropdown in every panel that has database notifications: `->databaseNotifications(livewireComponent: \Mo7mud\FilamentConventions\Notifications\DatabaseNotificationsDropdown::class)`. It keeps Filament's unread count, mark all as read, clear, polling, live updates and paging.
- A custom topbar menu is built with `<x-filament::dropdown placement="bottom-end">`, not teleported when its content updates through Livewire, so it stays current while open.

## Forms and modals

- Cards side by side have about the same height: a short card next to a short one, a long one next to a long one, and a card with no match takes the full width.
- A grid of cards with lists of different lengths (modules with their functions) is ordered by length, so the cards of each row hold about as many items, and the last row has no hole.
- What an operator can open for one customer is offered on that customer's own page, never only after a record is made for it on another screen.
- A modal with two cards in a row is widened (`modalWidth`), and its row becomes one column on small screens.
- One choice from several options is a `Radio` group, or a `Select` for long lists. Never `ToggleButtons`, buttons styled as options, or several checkboxes for one value. In custom (non-Filament) views, `<input type="radio">` inside a `label`.
- Long lists (time zones, countries, currencies) are searchable, with translated names searchable in Arabic and English.
- Long texts customers read (instructions, terms) use `RichEditor`, with their images on the private disk.
- Every text goes through the translation files, Arabic is the default language, and the direction follows the language.
- Accessibility: a label for every field, enough contrast, and full keyboard use.

## Livewire

- Every action goes through a policy. Every record ID in a component is protected with `#[Locked]`, or the full model is passed instead. Each component has IDOR tests.
- Pure interface interactions use Alpine.js. Fields reach the server on blur or with a debounce, never on every keystroke.
- Heavy parts load as lazy islands, and links use `wire:navigate`.

## Themes: DaisyUI in every panel

- Every panel uses `osamanagi/filament-daisy-ui-themes` (MIT), with the theme switcher in the topbar. Install with `composer require osamanagi/filament-daisy-ui-themes:^1.1`, then `php artisan filament:assets`; it needs no npm or Tailwind build.
- Register it after `->colors()` in every panel provider, one instance per panel. The theme list and the default theme live in one place (one class or shared panel defaults), not repeated per panel:

```php
use Nagi\FilamentDaisyUiThemes\FilamentDaisyUiThemesPlugin;

->plugin(FilamentDaisyUiThemesPlugin::make()->allThemes()->defaultTheme('corporate'))
```

- Options: `themes([...])`, `defaultTheme()`, `allThemes()`, `allLightThemes()`, `allDarkThemes()`, `themeSwitcher(false)`, `themeSwitcherHook()`.
- The switcher button sticks to the icons next to it, so every panel gives it a margin on both sides:

```css
/* The DaisyUI theme switcher sits at the end of the topbar; keep it off the neighbouring icons in both directions. */
[data-daisy-theme-switcher] {
    margin-inline: 10px;
}
```

- With a built Filament theme (`resources/css/filament/{panel}/theme.css`), add it at the end of that file. Without one, put it in a `<style>` tag in a Blade view loaded through `PanelsRenderHook::HEAD_END` in every panel.
- Brand colors come from the appearance settings in one place (CSS variables) that both Filament and the custom views read.

## Dashboard stat cards

- Each card gets a color by its content (people, sessions, success, payments, problems...), and no color repeats on the same screen.
- The color goes in three places only: the card border, a side shadow, and the text and icon color inside it. The background never changes; it follows the theme (light, dark or DaisyUI).
- Build every card through one shared stat card helper. It adds the classes with `Stat::extraAttributes([...], merge: true)` on the card root (`fi-wi-stats-overview-stat`); style `-label`, `-value`, `-description` and the `.fi-icon` inside `-label-ctn`, and mirror the shadow for right-to-left (`[dir="rtl"]`).
- A row holds four cards, as on Cademia's dashboards: every stats widget sets `protected int|array|null $columns = ['@xl' => 4, '!@lg' => 4];` through one shared constant (in the starter kit `StatCard::COLUMNS`, enforced by an architecture test). Plan the cards in fours: a row of three or five leaves a hole; merge a lone figure into another card's description (an average under its count) or add the card the screen is missing.
- The home dashboard shows two rows of cards at most: the first two the person may see, by the widgets' sort. Each module's row also stands in the header of its own section's list page, so no figure is lost. After adding a module, open the home dashboard as the owner, who sees every row at once.
- Vertical spacing is compact on every screen (page header, sections, stat cards, tables), set once in the starter kit's `core::filament.panel-styles` view, never per screen.
- The dashboard has period buttons (this month, last month, this year...) that every figure and chart on it follows, each with its change from the period before.
- Each card opens what it counts: `->url()` to the resource's list with the matching filters (`Resource::getUrl('index', ['filters' => ['status' => ['value' => ...]]])`), and only for those allowed that screen.

## Dashboards: rich, like Cademia's

The dashboard is the first screen each role sees; build it to Cademia's level, never as a row of totals only. Every widget is gated by the permission of what it shows.

- A setup checklist on top until the required setup steps are done (the starter kit's `SetupSteps` contract and `SetupChecklist` widget), then it hides itself.
- A row of today's or this month's figures, with the change from the previous period in the description.
- A row of what needs action now: records waiting for review, things ending soon, unread messages, problems; each card opens the filtered list.
- A trend chart (per month, with a period switch) next to the latest records table; each row opens its record.
- A table of what is running (active campaigns, subscriptions, orders...) with its progress and what is left, the most urgent first.
- The rows of cards come first, then the charts and the lists under them, whatever their sort (the starter kit's `Dashboard` page orders them).
- Every portal (customers, donors, guardians) gets its own dashboard of the same kind: their figures this year and in total, what is due next, their latest records with their receipts, and a link to the full list.

## Side menu order

- The side menu is ordered by importance and frequency of use, never by module or alphabet: the daily work first, then what is used now and then, then set-up, with the settings last. The product lists its groups once, in that order, with `Panel::navigationGroups()`; inside a group `$navigationSort` puts the records people open every day before reports, and categories, types and stages at the end.
- Everything that reaches people (send a notice, message users, announcements, newsletter subscribers, message templates, sent messages) stands in one group, "Communication". What a person opens once in a while (my sessions, the user guide) stands in the last group of the menu.
- Reaching people is two screens: one sends a notice to the bell and the phone, one writes to users by email and the other channels. Both choose from the same audiences, show how many people will get it before sending, and keep a log.
- A group has one name in every language, taken from one translation key, or it splits in two.

## User guide

- Every guide page has a picture of its screen, taken from sample data in the light theme, with no real organization's name or logo, in every language of the interface; take it again when the screen changes. A page without a picture shows no empty frame.
- The guide names buttons and screens exactly as the interface does, and follows the order of the side menu. The platform's website links to it from its top menu.
- A guide page puts the steps first and the explanation after them. It opens with where the screen stands in the menu and the permission that opens it, both read from the panel itself and never written by hand.
- Each important step has its own picture, cut to the part it is about with a ring around what to press, and a short caption under it; one picture for the whole page is not enough. The same steps have pictures in every language, and a test finds a missing one.
- A screen's name in the text is a link to its guide page, and the contents follow the menu's own groups and order.
- The text tells the reader what each thing is good for, what it affects, and what follows from each choice of a setting, with an example; never only which button to press.
- Rows of a term and its meaning both start on the start side of the page.

## Back to top

Every panel page has a button back to the top: it shows once the page is scrolled a screen down, sits at the bottom on the start side (away from a WhatsApp button), has a label for screen readers, and scrolls without motion when the reader asks for reduced motion. In the starter kit it is `core::back-to-top`, added to every panel by `PanelDefaults`.

## Tests

- Every screen has an automated test, alongside the tenant isolation and permission tests (allowed and refused) each feature needs.

## Verified Filament facts (read from the installed source of Filament 5)

- Page content: `Filament\Pages\Page` renders `{{ $this->content }}`; `public function content(Schema $schema): Schema` defines it. Show the form inside it with `EmbeddedSchema::make('form')` (from `Filament\Schemas\Components`).
- Several schemas on a page: any method named after a schema that takes a `Schema` (like `kashierForm(Schema $schema)`) is discovered, and is used as `$this->kashierForm` or `EmbeddedSchema::make('kashierForm')`.
- A table inside a schema: `Filament\Schemas\Components\EmbeddedTable::make()` renders `$livewire->getTable()`, so the page must implement `HasTable`. `EmbeddedTable::make(SomeLivewire::class, [...])` returns a `Livewire` component.
- A Livewire component inside a schema: `Filament\Schemas\Components\Livewire::make($component, $data)`, with `lazy()`.
- Buttons inside a schema: `Filament\Schemas\Components\Actions::make([Action::make(...)])`.
- `Action::action('save')` (a string) becomes the button's `wire:click="save"` (`Action::getLivewireClickHandler()`); `getActionFunction()` returns null for a string, so on an action with a modal form the submit runs nothing and the method never gets `$data`. Such an action uses a closure: `->action(fn (array $data) => $this->save($data))`.
- Form wrapper: `Filament\Schemas\Components\Form::make([...])->livewireSubmitHandler('save')->footer([...])` renders a `<form wire:submit>`. Never put a table inside it (nested forms); use `Actions` buttons instead.
- Tabs: `Filament\Schemas\Components\Tabs::make()->tabs([...])`, with `persistTabInQueryString()` and `livewireProperty()` (the latter is forbidden here, see Tabs).
- Action schema: `Action::schema([...])` (`form()` is the old name); `using(Closure)` customizes saving, and `model(ModelClass::class)` sets the model of a create action on a table without a resource.
- Testing table actions: `TestAction::make('create')->table()` for a header action, `->table($record)` for a row action.
- Row click on a resource list page: `ListRecords` (and `ManageRecords`) picks the `view` row action, then `edit`, when they have no URL, so an `EditAction` in a modal opens on click. `->recordAction(null)` on the resource table uses the view page URL instead.
- View page: `ViewRecord::infolist()` calls `Resource::infolist()`. An `EditAction` in its header without an edit page opens a modal with `Resource::form()`.
- Page widgets: `getHeaderWidgets()` and `getFooterWidgets()` on `Page`. Record pages pass `['record' => $this->getRecord()]` to widgets through `getWidgetData()`, so the widget declares `public ?Model $record = null;`.
- Relation manager tabs on record pages are built in `Filament\Resources\Pages\Concerns\HasRelationManagers::getRelationManagersContentComponent()`; by default they are bound to the `activeRelationManager` Livewire property, which is why the shared trait replaces them. Relation managers are lazy by default (`'lazy' => true` in `getDefaultProperties()`).
- When a Filament panel has a tenant, Filament assigns the current tenant to new records of resource models on `creating`, also in tests; move a record to another tenant after creating it when a test needs that.
- Render hooks: `PanelsRenderHook::HEAD_END` adds a `<style>` to the head of every page of the panel.
- Notification bell: `Panel::databaseNotifications(livewireComponent: ...)` swaps the Livewire component the topbar renders (`filament()->getDatabaseNotificationsLivewireComponent()`). Filament's own `Filament\Notifications\Livewire\DatabaseNotifications` renders a slide-over modal (`slide-over` in `database-notifications.blade.php`); a subclass only overrides `render()`. Its `#[On('databaseNotificationsSent')]` listener refreshes it, so dispatching that Livewire event from the browser updates the bell at once.
- Clusters (for reference only, forbidden here): `Filament\Clusters\Cluster`, `$subNavigationPosition` from `Filament\Pages\Enums\SubNavigationPosition`, `$cluster` on a page or resource, and `discoverClusters(in:, for:)` on the panel.
- Panels load Tajawal from the project's own files (`LocalFontProvider` and a Filament `Font` asset), never from an outside font host: a slow one holds the page.
