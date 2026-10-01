# Subheader: progressive enhancement

The subheader was rebuilt **server-side first**:
1. Everything works without JavaScript first (tested with `export const csr = false`).
2. JavaScript was then added on top, step by step.

If JavaScript fails, everything keeps working.

The subheader has three parts:

| Part | What it does |
|---|---|
| **Add** (plus button) | Add a partner or URL through an overlay |
| **Breadcrumbs** | Choose which partner, URL or principle you're viewing |
| **Filters** | Filter or sort the content of the page |

---

## Components

| Component | Type | Role |
|---|---|---|
| `addButton.svelte` | molecule | Plus button, an `<a href="?add">` |
| `selectField.svelte` | molecule | Shared `<label>` + `<select>` for the breadcrumbs and filters |
| `addForm.svelte` | organism | One form for both partners and URLs (labels and `action` as props) |
| `breadCrumbs.svelte` | organism | `<nav>` with an `<ol>`, one GET form per level |
| `filterForm.svelte` | organism | GET form with the filters of the current page |
| `formOverlay.svelte` | template | Overlay with a `<dialog>` for the add form |

Helpers, queries and routes:

| File | Role |
|---|---|
| `utils/breadcrumbPath.js` | Builds a path from partner, URL and principle. Used on the server and in the browser. |
| `utils/filters.js` | `createFilter()` reads and validates a filter from the URL. `sortOptions` holds the sort choices. |
| `server/queries/partner.js` | GraphQL queries with a `sort` argument for partners and URLs |
| `server/repositories/partnerRepository.js` | Turns the sort choice (`a-z` / `z-a`) into a Directus sort (`title` / `-title`) |
| `routes/navigate/+server.js` | Redirects a breadcrumb choice to the right page when there's no JavaScript |

---

## 1. Add (plus button + overlay)

### Without JavaScript
- The plus button is a **link** to `/?add` or `/[websiteUID]?add`. It used to be a `<button onclick>`, which did nothing without JS.
- When `?add` is in the URL, the server renders the same page **with an overlay** (`<dialog open>`) on top.
- The form POSTs to a form action on the page itself (`?/addPartner` or `?/addUrl`).
- The close button and the backdrop are links back to the page without `?add`.

### With JavaScript
- `use:enhance`: saves without a reload and shows a loading state on the button (`$state`).
- If saving fails, the entered values are kept.
- `$effect` + `showModal()`: a real modal. Focus stays inside the dialog, and Escape or a click on the backdrop closes it.
- `replaceState` removes `?add` from the URL after saving, without a new navigation.
- `data-sveltekit-noscroll`: the page doesn't jump to the top.

---

## 2. Breadcrumbs

### Without JavaScript
```html
<nav aria-label="Kruimelpad">
  <ol>
    <li><form method="GET" action="/navigate"> partner select + "Ga" </form></li>
    <li> … url … </li>
    <li> … principle … </li>
  </ol>
</nav>
```
- `/navigate` reads the choice and sends you to `/partner/url/principle` with a **303 redirect**.
- The first option in every select goes back to the overview of that level.

### With JavaScript
- A choice navigates right away with `goto()` (on `change`).
- The "Ga" buttons disappear (a `$state` that is set in `onMount`).
- The server and the browser use the same `breadcrumbPath()`, so the behaviour is exactly the same.

---

## 3. Filters

Each page decides which filters it has. Its `load()` returns them and the subheader shows them.

| Page | Filters | Handled by |
|---|---|---|
| `/` | Sort by (A-Z / Z-A) | Directus query |
| `/[websiteUID]` | Sort by (A-Z / Z-A) | Directus query |
| `/[urlUID]` | Principle, Level | Page data |
| `/[principleUID]` | Description (Simple / Official), Level | Page data |

### Without JavaScript
- A `<form method="GET">` with one select per filter and an "Apply" button.
- The choice ends up in the URL (for example `?niveau=AA`). The `load()` filters the data on the server.
- `createFilter()` only accepts existing options. An invalid value falls back to the first option.
- Saving the checklist keeps the filters: `?niveau=AA&beschrijving=simpel&/updateChecklist`.

### Sorting with Directus
Sorting happens in the GraphQL query, so Directus sorts **all** items before the page of 20 is taken:

```
?sort=z-a  →  createFilter() checks: only 'a-z' or 'z-a' allowed
           →  repository: 'z-a' → '-title'
           →  toolgankelijk_website(limit: 20, offset: 0, sort: ["-title"])
```

- Partners are sorted on `title`, the URLs of a partner on `name` (`urls(sort: ["name"])`).
- Only the fixed values `title`/`-title` and `name`/`-name` reach the query. Nothing from the URL ends up in it directly.

### With JavaScript
- A choice filters right away with `requestSubmit()`. SvelteKit handles the GET form without a reload.
- The "Apply" button disappears.
- `data-sveltekit-noscroll` and `data-sveltekit-keepfocus` keep the scroll position and the focus where they are.

---

## 4. The select (`selectField.svelte`)

- A plain `<label>` + `<select>`. With `hideLabel` the label is hidden on screen, but screen readers still read it.
- **Customizable select** (Chromium), inside `@supports (appearance: base-select)`:
  - `::picker-icon` as the arrow, which rotates when the select opens
  - `<selectedcontent>` with `text-overflow: ellipsis` for long names
  - the options are as wide as their content, the selected option has the primary colour and the checkmark is hidden
  - a fade and slide animation with `@starting-style` (turned off with `prefers-reduced-motion`)
- **Other browsers** get the fallback: a `background-image` arrow and a regular select.

---

## What does the server do, and what does JavaScript add?

| | Without JS | With JS |
|---|---|---|
| Add | Link → overlay from the server → POST with a reload | Modal, saving without a reload, loading state |
| Breadcrumbs | Choice + "Ga" → `/navigate` → redirect | Navigates right away with `goto()` |
| Filters | Choice + "Apply" → GET with a reload | Filters right away without a reload, focus stays where it is |
| Sorting | Directus sorts in the query | Same query, called through the client router |
| Select | Regular select with a fallback arrow | Styled dropdown with an animation (Chromium) |

---

## Cleaned up and fixed
- The separate routes `/addPartner` and `/[websiteUID]/addUrl` were removed. Adding now happens in an overlay on the page itself.
- `urlForm` and `partnerForm` were merged into `addForm`.
- The old `NavButton` dropdowns in the breadcrumbs were replaced (about 150 lines of CSS less).
- The placeholder "Levels" and "Principles" filter buttons were replaced by real filters.
- In the checklist, the separate level select and the per-criterion simple/official button (which used `classList.toggle`) were replaced by filters.
- Sorting moved from JavaScript (per page of 20) into the Directus query (across all items).
- **Bug:** the `addPartner` action was missing the import of `normalizeHttpUrl`, so adding a partner always failed.
- The form actions now check whether the user is logged in.
- Global `:global(.navbutton)` styles in `dialog.svelte` were removed. They gave every button on the site a white border.

---

## Accessibility
- Semantic HTML: `<nav>` + `<ol>` for the breadcrumbs, a `<label for>` for every select, and a `<dialog>` for the overlay.
- Every part works with the keyboard and has a visible `:focus-visible`.
- Messages have `role="status"`, so screen readers announce them.
- **Trade-off around WCAG 3.2.2 (On Input):** with JS, the breadcrumbs navigate as soon as a choice is made. In browsers where the arrow keys already fire a `change` on a closed select, a keyboard user can end up on another page by accident. The filters are less affected, because they stay on the same page and keep the focus.

## Known limitations
- The customizable select styling only works in Chromium. Other browsers get the fallback.
- The principle, level and description filters work on the data the page already loads, not in a Directus query.


