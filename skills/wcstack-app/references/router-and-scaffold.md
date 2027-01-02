# wcstack router / autoloader / app scaffold reference

Sources: `packages/router/README.md` / `README.ja.md`, `packages/autoloader/README.ja.md`, root `README.md`, `examples/README.ja.md`, `examples/router-spa/` (index.html / server.js / README.ja.md), `packages/router/src/`, plus `docs/csp.md` / `docs/sri.md` and, for what `@wcstack/state` 4.0 changes on routes, `docs/migration-v4.md` §3.9 and `packages/state/src/dom/mount.ts`. All verified against the actual files at v5.7.0. The router behaviour 4.0 relies on arrived with router 3.5: a route carries its whole range out and back in (§1), a parameter-only navigation reconnects the route content once (§2), layouts bind on the first navigation (§3). What changes with `@wcstack/state` 4.0 is what state renders inside a route (§1), and `bootstrapRouter(options)` / `bootstrapAutoloader(options)` throw on an option they do not have (§1, §6).

## 1. Minimal SPA scaffold

### CDN loading (one package per line, `/auto` entry)

```html
<script type="module" src="https://esm.run/@wcstack/fetch@5.7.0/auto"></script>
<script type="module" src="https://esm.run/@wcstack/router@5.7.0/auto"></script>
<script type="module" src="https://esm.run/@wcstack/state@5.7.0/auto"></script>
```

`/auto` is a zero-config bootstrap that only performs registration (it passes no options). **List every I/O node package (and `@wcstack/devtools/auto`) before `@wcstack/state/auto`** — module scripts run in document order, so this guarantees the elements are defined before state binds. Property/spread bindings survive a late definition (deferred via `whenDefined`, in `for:` / `if:` rows too), but a **command-token emit is never replayed**, so an emit fired while an element is still undefined is silently dropped.

When you bootstrap the router yourself, `bootstrapRouter({ tagNames: { … }, enableShadowRoot, basenameFileExtensions })` **throws** on an option it does not have, a value of another type, an unknown `tagNames` key or a non-string tag name (`[@wcstack/router] bootstrapRouter: "…" is not one of its options, or not of the option's type.`); every option is checked before any is applied.

### Hardening the same scaffold for production

Swap each `esm.run` line for a version-pinned direct path with an `integrity` attribute; the order rule is unchanged.

```html
<script type="module"
        src="https://cdn.jsdelivr.net/npm/@wcstack/router@5.7.0/dist/auto.min.js"
        integrity="sha384-…"></script>
```

`dist/auto.min.js` has zero static imports, so one hash covers the whole runtime. Digests come from the GitHub Release (`sri.json` asset), not from the CDN's own data API. `esm.run` cannot be hashed at all — it redirects to a re-bundling `+esm` endpoint — and under CSP it also costs two hosts (`https://esm.run` **and** `https://cdn.jsdelivr.net`), because the redirect target is re-checked. When the server issues a CSP nonce, put it on the state and router tags as well (`nonce="{RANDOM}"` next to `integrity`): the inline state and the route guards are imported through `blob:` URLs, and those imports inherit the nonce of the tag that loaded the bundle, so the policy needs no `script-src blob:`. Full directive table and the state-loading caveats: `references/state-binding.md` §1–2.

### Basic router structure

**A `<template>` is required directly under `<wcs-router>`**. Place `<wcs-route>` elements inside it. The render target is the `<wcs-outlet>` **right after the `<wcs-router>`** (whitespace and comments may sit between them, another element may not). Without one there, the router creates one right after itself. A `<wcs-outlet>` anywhere else — inside `<main>` while the router sits at the top of `<body>`, or inside the router — is never used: it stays empty while the pages render right after the router (above the header). Since 4.0.4 the router warns `[wcs/router-outlet-misplaced]` on the console and `wcs-validate` reports it. To render inside a region, put the router there too, right before its outlet (`<main><wcs-router>…</wcs-router><wcs-outlet></wcs-outlet></main>`; a router renders nothing itself).

```html
<wcs-router>
  <template>
    <wcs-route path="/">
      <wcs-head><title>Home</title></wcs-head>
      <app-home></app-home>
    </wcs-route>
    <wcs-route path="/about">
      <about-page></about-page>
    </wcs-route>
    <wcs-route fallback>
      <error-404></error-404>
    </wcs-route>
  </template>
</wcs-router>
<wcs-outlet></wcs-outlet>
```

- To display a component, **write it directly as a child of `<wcs-route>`**. On match, the children are stamped into `<wcs-outlet>`.
- Static HTML (without `data-wcs`) may also be written directly inside a route.
- **What state renders in a route body.** The router hands state the body's *elements* when it stamps them, declaring that it carries the route's range (the binder's `bind(subtree, { range: true })` — internal to router and state; you pass it only if you write your own inserter):
  - `data-wcs`, `{{ }}` and comment bindings **inside elements** bind on the landing route and on every navigation;
  - a `for:` / `if:` template **directly under `<wcs-route>`** renders with `@wcstack/state` 4.0 and router ≥3.5, and its rows or branch (with its `elseif:` / `else:`) leave and come back with the route. Inside `<wcs-head>`, or in content other code inserts without that declaration, 4.0 does not render it and reports `[wcs/template-syntax] #204` (`… was not rendered … wrap it in an element.`);
  - **text `{{ }}` directly under `<wcs-route>`** (not inside an element) is bound only on the landing route, by state's first scan — never when the route is entered by navigation. Wrap it in an element (`<p>{{ title }}</p>`).

  Wrapping the body in one element works in every combination, and is the simplest thing to generate:

  ```html
  <wcs-route path="/products/:productId(int)">
    <wcs-head><title data-wcs="textContent: product.name"></title></wcs-head>
    <article>
      <h2 data-wcs="textContent: product.name"></h2>
      <ul><template data-wcs="for: product.variants"><li data-wcs="textContent: .name"></li></template></ul>
    </article>
  </wcs-route>
  ```
- **A route carries its range.** A shown body ends with `<!--@@wcs-route-end:<path>-->` (the SSR end marker); leaving takes everything from the route's placeholder to it out of the document — rows state rendered there, nodes your code inserted — and the next entry puts the same nodes back. A top-level node your code removed stays removed; a node you moved out of the route body (a dialog moved to `<body>`) is taken back into it on exit. The outlet has one more child node, but `wcs-outlet:empty` is unaffected.
- **The state outlives the route, and nothing says so.** The route's nodes are taken out and put back, and the state is one object for the document: a page's selection, its search text and the record it last showed are still there on return, and while record 51 loads, record 50 is still in the state (shown under the new URL). A framework whose pages unmount forgets by itself; here the page resets what it should forget — bind `routeName` (and `params`) from `<wcs-router>` and watch them: `$watch: { routeName(now, before) { if (before === "list") this.selected = []; if (now === "detail") this.report = null; }, "routeParams.id"() { this.report = null; } }`. Writing `null` first also rebuilds an `if:` branch around the record, which restarts a part inside it (React's `key={id}`).

### `<wcs-route>` attribute list

| Attribute | Description |
|------|------|
| `path` | Absolute path starting with `/` at the top level; relative path when nested. Parameters are `:name`. Catch-all is `*`. Relative paths are not allowed at the top level |
| `index` | Inherits the parent path (matches the parent path itself) |
| `fallback` | Displayed when no route matches |
| `fullpath` | Full path including ancestors (read-only) |
| `name` | For identification |
| `guard` | The absolute redirect path used when the guard cancels with a falsy return (default `/`; a non-empty string return redirects there instead — §4). A route with a `<wcs-guard-handler>` has a guard without it (since 4.1 — before, the landing route went unguarded); a handler set from JS (`guardHandler`) needs it |

Route elements are **detached controllers** after parsing: they are not part of the live DOM, cannot be found with `querySelector`, and cannot be bound with `data-wcs`. Match results (`params` / `typedParams` / `routeName`) are read from the **`<wcs-router>` element** — see §5. `guardHandler` can still be set from JS on a route object obtained before parsing.

### Matching priority

1. More segments → 2. more static segments (`"users"` > `":id"` > `"*"`) → 3. definition order. `/products` and `/products/` are treated as identical.

### Characters in a path (4.24.2)

- **A static segment is the characters as written**: `path="/v1.0"` matches `/v1.0` only, and `.`, `+`, `(`, `[`, `|`, `?` have no special meaning. A route can be written in any script — `path="/café"`, `path="/お知らせ"`: the URL's segments are percent-decoded before they are compared (the browser's `location.pathname` is `/caf%C3%A9`).
- **`params` / `typedParams` are decoded**: at `/users/%E2%82%AC`, `params.id` is `"€"`. Never `decodeURIComponent()` a param again — a value with a `%` in it throws. An encoded slash stays inside the value (`/users/a%2Fb` → `"a/b"`), and `params['*']` is the remaining segments, each decoded, joined with `/`.
- **`path` (the router's output) and a guard's `toPath` / `fromPath` are in the URL's form** (`/users/%E2%82%AC`): give them back to `navigate()` as they are, and decode only to display.
- `navigate()` and `<wcs-link to>` take a path written either way (`"/users/€"` or encoded). A **value** put into a path is encoded first — `` navigate(`/users/${encodeURIComponent(name)}`) `` — or a `/`, `?` or `#` in it changes the URL.
- **Up to 4.24.1 none of this held**: a static segment was a regular expression (`/v1.0` matched `/v1x0`; a `+` or `(` in a path stopped the whole router), a route with a character outside ASCII or a space matched no URL, a `<wcs-link>` to such a path was never the current page, and params arrived percent-encoded. On those releases keep route paths to ASCII letters, digits, `-` and `_`, and decode a param yourself.

## 2. Typed path parameters

Syntax: `:paramName(typeName)`

```html
<wcs-route path="/users/:userId(int)"><user-detail data-bind="props"></user-detail></wcs-route>
<wcs-route path="/posts/:date(isoDate)/:slug(slug)"><post-detail data-bind="props"></post-detail></wcs-route>
```

| Type name | Description | Converted type |
|------|------|------|
| `int` | Integer | `number` |
| `float` | Floating-point number | `number` |
| `bool` | `true`/`false`/`0`/`1` | `boolean` |
| `uuid` | UUID v1-5 | `string` |
| `slug` | Lowercase alphanumerics and hyphens | `string` |
| `isoDate` | ISO 8601 date | `Date` |
| `any` | Any string (default) | `string` |

A value that fails the type check **does not match that route** (no error; it falls through to other routes or the fallback route). Unknown type names fall back to `any`.

### How to receive parameters

**(a) From JS**: read the **router element** — `document.querySelector('wcs-router').params.userId` (string) / `.typedParams.userId` (type-converted). (Route elements are detached controllers — they cannot be found with `querySelector`.)

**(b) `data-bind` auto-binding** — automatically injects parameters into elements inside the route:

| `data-bind` value | Behavior |
|------|------|
| `"props"` | Merged into `element.props` |
| `"states"` | Merged into `element.states` |
| `"attr"` | Set via `setAttribute()` |
| `""` (empty string) | Direct property (`element.userId = value`) |

**Timing**: for elements that are *already defined* when the route renders — built-ins, and custom elements whose `define()` ran before the router stamped the content — parameters are assigned **before** `connectedCallback` fires. For a custom element that is **not yet defined**, assignment waits for `customElements.whenDefined()`, which resolves *after* the upgrade — so the `connectedCallback` run by the upgrade does **not** see them yet (autoloader-compatible, but `this.props.userId` read there is `undefined`, with no error). Either read the params in the `props` / `states` / attribute setter (or `attributeChangedCallback`) instead, or make sure the element is defined before the route renders (load its script before `@wcstack/router/auto`). When the params are needed in state anyway, prefer (c). **A parameter-only navigation** (`/users/1` → `/users/2`) takes the route's content out and puts it back in order, so its custom elements' `connectedCallback` runs again — once, with the new parameters, nested routes included.

**(c) From state (via wc-bindable)** — bind `typedParams` / `routeName` on `<wcs-router>` and consume the **parsed** results; no path-string regex needed (see §5 and §7).

## 3. Nested layouts and `<wcs-head>`

### `<wcs-layout>`

Loads a template, inserts its children into `<slot>`, and writes the result out to `<wcs-layout-outlet>`.

| Attribute | Description |
|------|------|
| `layout` | id of the `<template>` used as the layout template |
| `src` | URL of an external file template |
| `name` | Identifier name |
| `enable-shadow-root` / `disable-shadow-root` | Toggles Shadow/Light DOM for the outlet |

### Real example mixing routes and layouts

```html
<wcs-router>
  <template>
    <wcs-route path="/">
      <wcs-layout layout="main-layout">
        <main-header slot="header"></main-header>
        <main-body>
          <wcs-route index>
            <wcs-head><title>Main Page</title></wcs-head>
            <main-dashboard></main-dashboard>
          </wcs-route>
          <wcs-route path="products">          <!-- nested routes use relative paths -->
            <wcs-route index><product-list></product-list></wcs-route>
            <wcs-route path=":productId"><product-item data-bind="props"></product-item></wcs-route>
          </wcs-route>
        </main-body>
      </wcs-layout>
    </wcs-route>
    <wcs-route fallback><error-404></error-404></wcs-route>
  </template>
</wcs-router>
<wcs-outlet></wcs-outlet>

<template id="main-layout">
  <section><h1> Main </h1><slot name="header"></slot></section>
  <section><slot></slot></section>   <!-- route content goes into the default slot -->
</template>
```

**The template needs a default `<slot>`** (one without `name`) for what the layout holds outside its named slots — the nested routes and their pages. Without one they are not shown; the outlet warns `[wcs/layout-slot-missing]` at runtime and the lint reports it (4.2). Do not put a `<wcs-outlet>` in a layout template: no router uses it (`[wcs/router-outlet-misplaced]`).

### Light DOM limitation

With `disable-shadow-root`, slot substitution applies **only to direct children of `<wcs-layout>`**. Elements with a `slot` attribute inside a `<wcs-route>` are not slotted.

### Layouts and state bindings

`<wcs-layout-outlet>` hands the elements it places to state's binder once they are in the page (the template loads asynchronously), with the same range declaration as a route body, so the layout template's own bindings and the route content in its slots bind on the **first** navigation into the layout. Only elements are handed over: **a `{{ }}` in text directly under the layout template (not inside an element) is not bound on a navigation** — wrap it in an element, as for a route body (§1). With `enable-shadow-root` the template sits in the outlet's shadow root, which the page's state does not bind (the slotted route content is bound).

### `<wcs-head>`

Manages the document `<head>` per route. Stack-based: the last one connected wins. Supported elements: `<title>` `<meta>` `<link>` `<base>` `<script>` `<style>`. When all `<wcs-head>` elements disconnect, the initial state is restored. `<meta>` is identified by `name`/`property`/`http-equiv`; `<link>` by `rel`/`href`.

## 4. Guards, basename, fallback

### Route guards

```html
<wcs-route path="/dashboard" guard="/login">
  <wcs-guard-handler>
    <script type="module">
      export default function(toPath, fromPath) {
        return document.cookie.includes('session=');   // true | false | object | string, or a Promise of one (table below)
      }
    </script>
  </wcs-guard-handler>
  <dashboard-page></dashboard-page>
</wcs-route>
```

`false` cancels → navigates to the path in the `guard` attribute. **A `<wcs-guard-handler>` without a `<script type="module">`** — a bundler that processes the HTML (Vite) takes inline scripts out; add `wcstack()` from `@wcstack/typescript/vite`, which keeps them (or mark them `vite-ignore`) — **closes its route since 4.7**: every navigation into it goes to the `guard` path (default `/`), with a `console.error`. Up to 4.6 it opened the route. Since 4.1 a redirect **replaces** the history entry (Back does not loop back into the redirect), is not logged, and guards that keep redirecting each other stop after 10 with an error; a redirect on page load stays in the page. **A guard cannot see the state tree, and on page load the landing route's guard can run before `@wcstack/state` has loaded** — read the session inside the function from where the page keeps it (`localStorage` under the `<wcs-storage>` key, stored as JSON: `JSON.parse(localStorage.getItem("app.session"))?.token`), which is also current in every tab. The module is evaluated **once**: never read the session at its top level. `toPath` has no query string — rebuild it from the third argument's `searchParams` for `?next=`. A redirected `navigate()` rejects with `AbortError`. `<wcs-guard-handler>` is removed from the DOM after parsing. It guards the `<wcs-route>` it is inside, wherever it sits there — before or after the nested routes, or inside an element (since 4.3; before, it guarded the route parsed last, so one after a route's nested routes guarded the last child). Outside any route it is reported with `console.error` (`[wcs/guard-handler-ignored]`): one that follows a route at the same level still guards that route, as before 4.3 — move it inside. Can also be set from JS via `route.guardHandler = fn`.

**The guard can be a file** (5.0): `<wcs-guard-handler src="./guard.js"></wcs-guard-handler>`, the function being the file's `default export`. `src` resolves against the document's base URL, as `<wcs-state src>` does, and the file's own relative `import`s resolve against the file — an inline guard is evaluated from a `blob:` URL and can import no relative file. Use it to share one guard between routes, to import a helper, or under a strict CSP. With both, `src` is used.

**A guard that throws, or rejects, closes its route** (5.0): the navigation goes to the `guard` path, as for `false`, and the error is reported (`[wcs/guard-failed]`); a file that cannot be loaded does the same. So a guard that reads data which can fail catches it and says where to go: `try { … } catch { return "/error"; }`.

**Guard return values and the third argument** — the guard is the one async step before the route content swaps, so it doubles as the route's **loader** and **dynamic redirect**:

| Return | Effect |
|---|---|
| `true` | enter |
| an object | enter **and** commit it as `<wcs-router>.data` (output-only, `wcs-router:data-changed`, fires first; nested chain shallow-merged parent → child; `null` on navigations whose guards return no object; same-match keeps it) |
| a non-empty string | cancel and redirect **there** (wins over `guard=`) — e.g. `` return `/login?next=${encodeURIComponent(toPath)}` `` |
| any falsy (`false` / `undefined` / `null` / `""`) | cancel → `guard=` path (unchanged: a forgotten `return` still rejects) |

A navigation overtaken while its guard runs — the reader clicks another link while the loader fetches — is dropped when the guard settles, whatever it returns: nothing is placed and nothing redirects (4.11.2; up to 4.11.0 its route appeared too, under the other link's URL). Under `<wcs-view-transition>`, Back then Forward within a frame shows the Forward's page (4.11.2; up to 4.11.0 the Back's page stayed on screen).

The third argument is a frozen `{ params, typedParams, searchParams, routeName }` snapshot of the match being entered — the same vocabulary the router exposes after the commit, readable before it. Canonical loader:

```html
<wcs-router data-wcs="data: routeData; typedParams: routeParams">
  <wcs-route path="/users/:id(int)" name="user" guard="/users">
    <wcs-guard-handler><script type="module">
      export default async function (to, from, { typedParams }) {
        const res = await fetch(`/api/users/${typedParams.id}`);
        if (res.status === 404) return "/users";
        if (!res.ok) return false;
        return { user: await res.json() };
      }
    </script></wcs-guard-handler>
    <h1 data-wcs="textContent: routeData.user.name"></h1>
  </wcs-route>
</wcs-router>
```

`data` is the one router output that is **not** frozen (it is the guard's own object) and the router does not cache it — same route with other params loads again. Use it when the page must not show the new route with empty content (a `<wcs-view-transition>` otherwise animates a blank frame). A loader guard is still a guard under CSP: no `src=` form (below).

**A guard runs on navigation only.** When another tab of the same browser logs out — or logs in as someone else — the `<wcs-storage>` `storage` event changes the session under an open page, and the page keeps showing the member's data until its next navigation. Handle every session change in one `$watch` on the token getter: drop the member's data, leave member pages (`navigateUrl` to `/login?next=…`), and move an open login form on to `next` (`examples/router-auth` in the wcstack repo).

**A guard is a `blob:` module: a relative or root-relative `import` in it does not resolve** (`import { check } from "./guards.js"` fails, and the route closes). To share code with the page, import a full URL inside the function — `const { check } = await import(new URL("/js/guards.js", location.href).href);` — or a name the page's import map gives. Since 4.23 the failure names the `blob:` base; before, it pointed at the CSP.

**A guard that takes time and redirects a page load**: on a page pinned to 4.22 or earlier, the route it redirects to is not bound (`[wcs/inserted-unbound]` a second later) — a guard that answers at once is fine. Fixed in 4.23.

**Under a CSP, guards need the page nonce on the `<script>` that loads router, or `script-src blob:`.** The handler is evaluated through a `blob:` URL, and that import inherits the nonce of the tag that loaded the router bundle — `<script type="module" nonce="{RANDOM}" src="https://cdn.jsdelivr.net/npm/@wcstack/router@5.7.0/dist/auto.min.js">` runs guards under a policy without `blob:`. Unlike `<wcs-state>` there is **no `src=` form to escape to** — this asymmetry is known and unimplemented — so where no nonce can be issued (static hosting), guards force `script-src blob:` (router also retries through a `data:` URL, so `script-src data:` would pass too — do not open it; it is the riskier source). If that policy must stay strict, drop guards and gate on the route-content side (a `<template data-wcs="if: isAuthed">` swap) instead. A CSP-blocked guard is reported as CSP (on Firefox too), and the message names the nonce fix.

### basename

```html
<wcs-router basename="/app"> ... </wcs-router>
```

The `basename` attribute does not change what relative URLs resolve against (`<wcs-fetch url="api/…">`, `<wcs-state src>`, the import map, the autoloader's `@components/`): on a deep link they resolve under the page's URL — an app in a subfolder wants `<base href="/subfolder/">`, which also gives the router its basename. Resolution order: (1) `basename` attribute → (2) derived from `<base href>` → (3) neither: the basename is empty, whatever URL the page was opened at — the app's root is the origin's root, and a deep link (`/products/3`) is routed as it is. An app in a subfolder that names neither has no route for its first URL: its `fallback` route shows, or without one the error `No route matched for path: /app`, which says that the basename is empty. An app at the root needs neither for its routes, but its relative URLs miss on a deep link: write `<base href="/">`, or root-absolute URLs. Normalization: prepend leading `/`, collapse consecutive slashes, strip trailing `/`, strip trailing `*.html` (`/app/index.html` → `/app`). Multiple routers can coexist in the same document as long as their basenames differ.

**Multilingual sites: the locale goes in the basename, not a route pattern** (`examples/router-i18n`). Write `<base href="/ja/">` from a synchronous `<head>` script once the locale is known. A `/:lang` route parameter *breaks* the language switch: the router intercepts every same-origin navigation under its basename, so a link to another language would be handled client-side and per-locale modules (dictionary, `Intl` formatters) would never re-evaluate — the language silently does not change. With the locale in the basename, a link to `/en/…` falls outside the router's own path, and the browser performs a real navigation. Consequences: route patterns and in-app links stay locale-free, and **every URL on the page must be absolute** (`<base>` changes relative resolution — including `<wcs-state src>`, which resolves against the document base URL). Repair a locale-less URL in that same head script via `location.replace`, not a route guard (a guard *can* redirect dynamically by returning a string, but the head script runs before any module loads and the basename decision has to be made there anyway). **The language switch is a plain `<a href="/en/…">`**, not `<wcs-link>`: `to` is a route path the basename is added to, so `<wcs-link to="/en/search">` on a `/ja/` page goes to `/ja/en/search`. With `leaveConfirm` set the switch asks first, and the page cannot tell whether the reader accepted — record the chosen language on the next page (mark it in `sessionStorage` on click; the next page's head script commits it when the URL carries that language). Under a non-root base, lint a root-absolute `<wcs-state src="/app.js">` with `--root=<dir>` (4.10).

### Fallback route / catch-all

- `<wcs-route fallback>` — for 404.
- A trailing `*` in `path` matches the entire remaining path; retrieve it via `params['*']`; lowest priority.

## 5. Navigation

### Declarative links: `<wcs-link>` (use this, not a raw `<a>`)

```html
<wcs-link to="/">Products</wcs-link>
<wcs-link to="/about">About</wcs-link>
```

- Converted to an `<a>`. If `to` starts with `/`, it is a route path (basename auto-prepended; a `?query` / `#hash` suffix is kept). **The attribute is `to`, not `href`** — with a binding too (`data-wcs="to: .detailUrl"`): a link given only `href` makes an `<a>` with no `href`, and a click does nothing (`[wcs/link-href]`, lint error). A value starting with `?` is a **query-only link** (current pathname + that query). Other values are external URLs.
- The `active` CSS class is applied on current-location match — and `aria-current="page"` alongside it. A `to` without a query compares the **pathname only**: `to="/products"` stays active on `/products?page=2`. A `to` with a query is the current page only when the URL's query equals it (4.10.1: the same parameters with the same values, in any order; a repeated key needs the same set), so `to="?q=a&page=2"` ("Next page") is not the current page on page 1, and a page-1 link that leaves `page` out (`to="?q=a"`) is not on page 2 — 4.10.0 allowed other parameters, so that link was current on every page, and up to 4.9 every such link was `aria-current="page"`. With `match="prefix"` a link with a query is also active, with `aria-current="true"`, where the URL's query has its parameters and more (a facet link `to="?type=book"` on `?type=book&sort=-year`). A `to` that ends with `?` (4.11) is a link with an empty query: an "All" tab `to="/notices?"` beside `to="/notices?cat=event"` is the current page only where the URL has no query (`to="/notices"` would be current on every tab); its href drops the `?`. Over a **paged** list the page is in the query too, so add `query-keys` (4.12): `<wcs-link to="/notices?" query-keys="cat">` and `<wcs-link to="/notices?cat=event" query-keys="cat">` compare `cat` only, and each tab is current on every page of its category — `aria-current="page"` on its first page, `"true"` on the others (without it the "All" tab is current on page 1 only, and with `match="prefix"` on every category). Keys are separated by spaces or commas. Name the keys `to` sets: a `query-keys` that names none of them (`to="/notices?cat=event" query-keys="page"`) leaves the link's own query out, so the tabs are all current at once (`wcs/link-query-key-ignored`, 4.15); leaving some out is fine (a category tab to page 1, `to="?cat=a&page=1" query-keys="cat"`). A repeated key (`?tag=a&tag=b`) is read two ways: `searchParams` keeps the last value, a link compares every value — give a key one value in links where state reads it through `searchParams`. `match="prefix"` (4.1) keeps a section link active on the paths under it (`/products/3`), with `aria-current="true"` there — so on `/products/new` a prefix "Products" and a "New product" link are both active (`"true"` and `"page"`); style `[aria-current="page"]` to show one mark.
- **`current="page"` (4.30)** names the `aria-current` value the anchor gets wherever the link is active: `<wcs-link to="/reports" match="prefix" current="page">` is the current page on `/reports/12` too — a navigation whose items are sections. Without it: `page` on the path itself, `true` under it or through `query-keys`. A bound `aria-current` never reaches the anchor (the element sets it); `attr.current:` may be bound.
- **Attribute forwarding**: at anchor creation, all `aria-*` plus `title` / `rel` / `target` / `download` / `hreflang` / `lang` / `dir` are copied host → anchor (`lang` / `dir` set the announcement language and direction of the link text, so a multilingual nav wants them). Afterwards only those fixed names keep tracking; **dynamic `aria-*` changes never reach the anchor** — including `data-wcs="attr.aria-label: ..."`. Write `aria-*` on `<wcs-link>` as static attributes. **`class` and `style` are never forwarded** (the host is `display:none`, and the anchor's `class` carries `active`): the `<a>` is the element after the host, not inside it — `wcs-link.back a` matches nothing; select it through its container (`nav a`) or `wcs-link.back + a`.
- Since 4.7 a reload the page asks for (`location.reload()`, `history.go(0)`, `navigation.reload()`) reloads the document — up to 4.6 the router took it as a route change, so an "update available — reload" button or a service worker's update did nothing.
- In browsers with the Navigation API, a plain `<a href="/about">` under the basename is **also** intercepted as an SPA navigation; fallback browsers get SPA behavior only through `<wcs-link>` — so it stays the recommendation.
- **A form that posts goes to the server** (4.35), also when its `action` is under the basename: the router does not take a navigation that carries form data, and with `leaveConfirm` set it asks first. A `method="get"` form under the basename stays an SPA navigation (its fields become the query). To handle a form in the page, prevent its submission — `onsubmit:` does on a form with neither `action` nor `method`, `onsubmit#prevent:` on any — and send it with `<wcs-fetch>`, or write `navigateUrl` from the handler. A page pinned to 4.34 or below: `versions.md`.

### Programmatic navigation

**(a) JS API**: the router element's `async navigate(path: string): Promise<void>` (Navigation API, with pushState fallback when unavailable).

**(b) From state** — `<wcs-router>` exposes the whole navigation state over wc-bindable:

```html
<wcs-router data-wcs="path: path; typedParams: routeParams; searchParams: query;
                      routeName: routeName; data: routeData;
                      navigateUrl: navigateUrl; replaceUrl: replaceUrl">
```

| Member | Direction | Notes |
|---|---|---|
| `path` | output | Current route path, basename sliced. Fires **last** on a navigation, after the route's content is placed — doubles as "navigation finished". The outputs above it fire before the content; with `<wcs-view-transition>` the content is placed a frame later, so for that frame state's `path` is still the page being left — code that runs then for another reason (a 401, a timer) reads `location` or `routeName` / `params` / `searchParams` |
| `params` / `typedParams` | output | Merged params of the matched chain; `typedParams` type-converted (`:id(int)` → number). `{}` on fallback / before init |
| `searchParams` | output | Query as `Record<string,string>`; duplicate keys last-wins, `URLSearchParams` decoding; `{}` when none |
| `routeName` | output | `name` of the deepest matched route (fallback route's `name` on a 404); `""` when unnamed |
| `data` | output | What the current navigation's guards **returned as an object** (§4 loader) — `null` when no guard returned one, including before init; a query-only same-match keeps the previous value. The one member that is **not** frozen: it is the guard's own object, passed through; the router neither copies nor caches it. Fires `wcs-router:data-changed` |
| `navigateUrl` | write (null-idle transient) | Assign a target to **push**-navigate; resets itself to `null` on finish; `null`/`""` writes are no-ops The target is a **route path** (the basename is added for you) — not an `href` (`/ja/x` under the basename `/ja` goes to `/ja/ja/x`) |
| `replaceUrl` | write (null-idle transient) | Same contract, but **replaces** the history entry |
| `leaveConfirm` | input (`leave-confirm`, 4.1) | While a non-empty string, a navigation to **another route** (link, Back / Forward, `navigate()`) asks `confirm(leaveConfirm)` first and stays when declined. Since 4.2 so does a navigation that **leaves the page** and the page may cancel — a link outside the `basename` (a language switch, with the locale in the basename), another site, a form submission — where the Navigation API is; accepted, the browser does not ask again. Closing / reloading gets the browser prompt. Bind unsaved changes: `leaveConfirm: discardPrompt` with `get discardPrompt() { return this.dirty ? "Discard your changes?" : null; }`. Query-only navigations and a confirmed navigation's redirect do not ask; a save handler may clear it and write `navigateUrl` together. Since 4.9 a boolean works too — `true` asks with an English default (`Leave this page? Changes you made may not be saved.`), `false` asks nothing; up to 4.8 the boolean became the text, and `leaveConfirm: dirty` asked `confirm("false")` on every navigation. Bind a string to ask in the page's language |
| `leaveHold` | input (`leave-hold`, boolean, 4.32) | While `true`, a navigation to **another route** — link, Back / Forward, `navigate()` / `replace()`, `navigateUrl` / `replaceUrl` — is **held**, not made, and its destination goes to `leaving`: the page shows **its own dialog** and answers with the commands `proceed()` (make it as it was) / `stay()` (drop it) — React's `useBlocker`. Bind it to unsaved changes (`leaveHold: dirty`) and keep `leaveConfirm: dirty` beside it for what no page can hold (reload, closing the tab, a link out of the app). Not held: a query-only navigation, one to the path already in the URL, the first route, `proceed()`'s navigation and a guard's redirect. `proceed()` works even after `leaveHold` turned `false`; a save handler may clear `dirty` and write `navigateUrl` in one update. Without the Navigation API, Back / Forward are not held |
| `leaving` | output (4.32) | The held destination, in the form `navigate()` takes (path under the basename + query + hash), or `null`. Show the dialog while it is not `null`: `<template data-wcs="if: asking">` with `get asking() { return this.leaving !== null; }` |
| `basename` | input | Writes the `basename` attribute, which the router reads **once, at initialization** — set it in markup (a later write does not move the routing base). Reads back the basename in effect |

- Outputs are **read** when the binding attaches, then streamed via change events — a binding attaching after the first route resolution misses nothing. On a committed navigation all values commit first, then events fire `data` → `params` → `routeName` → `search` → `path`, each only when changed (`data` by identity); a guard-rejected navigation updates and fires nothing. The exposed objects are **frozen snapshots** — copy, don't mutate (`data` is the exception: it is owned by the guard that returned it).
- **Choosing the write surface**: pagination/tabs (back button should step through) → `navigateUrl = "?page=2"`; search boxes/filters (history should not record keystrokes) → `replaceUrl = "?q=" + …` with `<wcs-debounce>` in front.
- Commands `navigate(path)` / `replace(path)` are also declared (invocable via command tokens), and since 4.32 `proceed()` / `stay()`: `data-wcs="leaveHold: dirty; leaving: leaving; command.proceed: $command.leave; command.stay: $command.stay"` with `$commandTokens: ["leave", "stay"]`, and the dialog's buttons call `this.$command.leave.emit()` (after `this.draft = this.saved` to discard) or `this.$command.stay.emit()`.

### Query strings in navigation targets

`navigate()` / `navigateUrl` / `replaceUrl` / `<wcs-link to>` accept `/path` (query **not** carried over), `/path?k=v`, `?k=v` (**query-only**: pathname keeps its value), and `?` (clears the query). Queries never participate in route matching, and a query-only navigation is a **same-match**: guards do not re-run, content is not restamped, no view transition, no announcement, focus/scroll stay. Only `searchParams` and the URL change. The hash is passed through untouched (never routed on).

### Accessibility contract

Default: the router **delegates to the browser** — on the Navigation API path it passes the spec defaults explicitly (`scroll: "after-transition"`, `focusReset: "after-transition"`: push scrolls to top, traverse restores scroll, focus goes to `[autofocus]` or `<body>`); on the fallback path it scrolls to top after a committed push and leaves `popstate` to `history.scrollRestoration`. Opt-in policies — both off by default, never on first load, never on a guard-rejected navigation:

- `<wcs-router focus="heading">` — moves focus to the first **visible** `h1`–`h6` of the **leaf** route's content (adds `tabindex="-1"` if needed; hidden headings are skipped, since focusing them is a no-op). With no visible heading, the router reproduces the spec-default reset itself — first `[autofocus]`, else blur to `<body>` — and only the exact value `"heading"` activates the policy, an empty or unknown value falling back to the browser default. **Two authoring rules**: write exactly `focus="heading"` or omit the attribute, and **give every route a visible heading near the top of its content** (focusing a heading scrolls it into view, but the scroll-to-top after a push wins, so a heading far down ends up focused off-screen).
- `<wcs-router announce="title">` — writes the commit-time `document.title` snapshot into a router-owned live region (`role="status"`). Known limits: a bound `<title data-wcs>` may still be stale at commit; a title change outside navigation is not re-announced; and navigating between two routes that share a title may not be announced at all by some screen reader / browser pairs, because the live-region text never changes — give routes distinct titles.

- **In-page links (4.10)**: a link whose `href` as written is a bare fragment — a skip link `<a href="#main">`, `href="#"` for the top — stays on the current page: the URL gets the hash, the browser scrolls, and the router focuses the target (adding `tabindex="-1"` if needed); no route changes, no guard runs, `leaveConfirm` does not ask. Up to 4.9 it resolved against `<base href>` and navigated to the home route. A link to another page's fragment (`/faq#x`) is a navigation as before.
- **A message meant to be heard after a navigation does not live in the route content** — it is inserted with its text and never announced (lint `wcs/live-region-inserted`, 4.10). Keep one `role="status"` region for the page, outside the router and its `<wcs-outlet>`, bound with `textContent:`; empty it when a navigation commits (a `$watch` on the router's `path`) and write the new page's sentence after that, when the page has it (`$on` on the response).

**Recommended default for an SPA scaffold**: `<wcs-router focus="heading" announce="title">`, plus one `<h1>` and one `<wcs-head><title>` per route. Both policies are inert without that markup, so opting in without the headings and titles buys nothing.

### Route transition animations

Load `@wcstack/view-transition/auto` and put `<wcs-view-transition for="router"></wcs-view-transition>` on the page: route swaps run inside a View Transition, styled in CSS via `::view-transition-old/new(root)`. Guards run first (an awaiting guard does not hold the transition open); the first paint never animates, and since 4.10.1 neither does a state update that lands before the page has drawn (data fetched on load — Chromium held the first paint until the transition's callback). With the default (`for="router state"`), a state update that changes structure lands on a frame too, and since 4.10 `$watch` runs after it — see `state-binding.md` §10; `for="router"` keeps state's updates on the microtask.

### Server-side rendering the initial route

`<wcs-router enable-ssr>` + `@wcstack/server`'s `renderToString(html, { url, bootstraps })` renders the request URL's initial route on the server — typed params, nested routes, and structural templates inside route content included. The client router **adopts** the server-rendered DOM instead of re-rendering (state bindings hydrated on those nodes stay live); anything that fails verification falls back silently to client-side rendering. Guarded routes are never server-rendered (guards are authorization and run client-side; the outlet ships empty); `<wcs-layout>` routes are rendered on the server but not adopted — the client renders them again, replacing the server's nodes (and what a reader typed into them); `<wcs-link>` anchors are server-rendered with `active`/`aria-current` and adopted — in `for:` rows and `if:` branches too since 4.3 (before, they were served empty); a route's `<wcs-head>` keeps its children on the server and applies them on the client since 4.3 — write the `<title>` a crawler should see in the HTML you wrap the output in. Packages whose classes extend `HTMLElement` cannot be imported top-level in plain Node — pass async loaders: `bootstraps: [bootstrapState, async () => (await import('@wcstack/router')).bootstrapRouter()]`.

**A `<wcs-layout src>` is fetched in every render, and the render waits for it** (4.36; within `timeoutMs`): where the server cannot reach the file at the page's own origin, put the template in the page (`layout="id"`). Each render has its own `<head>` too. Up to 4.35 the first page's `<base>` and layout file served every later page of the process.

**Server and client move together.** Since 4.3, `@wcstack/server` depends on the `@wcstack/state` of its own version, so pinning the server pins the engine; take the client's version from `<wcs-ssr version>` in the output. Deploy `@wcstack/server` and the client at the same major.minor: a 4.0 client discards the snapshot of a 3.x server (`<wcs-ssr version="3.x.y"> does not match 4.0.0 …`) and renders the page on the client from its own state — it works, but the server's work, `$connectedCallback` and its fetches included, is redone; a 4.0 server with a 3.x client is not supported. Purge HTML cached from the old version when you switch. `renderToString(html, { url, bootstraps, timeoutMs })` — `timeoutMs` defaults to 30 000 ms (`0` disables; keep it finite and ≤ 2 147 483 647), so one page that never becomes ready cannot hang the process. Keep the comments in the output (text bindings and the row / branch markers are comments — a minifier's `removeComments` breaks hydration), keep SSR state JSON (`Date` / `Map` / class instances do not survive the snapshot), and expect `outerHTML:` / `outerText:` to be applied on the client only. Hydration adopts the server's rows and branches — nested `for:`s and a `for:` inside an `if:` included — and applies every binding; `$connectedCallback` does not run again on the client. Details: `state-binding.md` §11.

## 6. autoloader

### Import Map + element placement

```html
<script type="importmap">
  {
    "imports": {
      "@components/ui/": "./components/ui/",
      "@components/app/": "./components/app/"
    }
  }
</script>
<script type="module" src="https://esm.run/@wcstack/autoloader@5.7.0/auto"></script>
<body>
  <wcs-autoloader></wcs-autoloader>   <!-- Triggers the load lifecycle. Required -->
  <ui-button></ui-button>    <!-- auto-imports ./components/ui/button.js -->
  <app-header></app-header>  <!-- auto-imports ./components/app/header.js -->
</body>
```

### Resolution rules

**Lazy loading (namespace)** — key ends with `/`: `"@components/<prefix>[|<loader>]/": "<path>"`
- The prefix part of the tag name matches and the remainder becomes the file name: `@components/ui/` + `<ui-button>` → `./components/ui/button.js`
- Slashes inside the prefix are converted to dashes. Loader specification: `"@components/ui|lit/": "./ui/"` (default `vanilla`)

**Eager loading** — key does not end with `/`: `"@components/my-button": "./my-button.js"`, `"@components/fancy-input|vanilla,input": "./fancy-input.js"` (when extends is omitted, it is auto-detected from the prototype)

**A loader by the file's extension** (4.28): an eager key that names no loader gets the loader whose postfix matches the file it is mapped to — `.js` → `vanilla`, `.html` → `dcc` — a query or a fragment after it not counted. A lazy namespace names its loader (`|dcc`), default `vanilla`.

**A Declarative Custom Component in a file** (4.28) — the `dcc` loader, postfix `.html`: `"@components/midori-pager": "./parts/midori-pager.html"` (eager), `"@components/midori-badge|dcc": "./parts/badge.part"` (named), `"@components/ui|dcc/": "./parts/ui/"` (lazy: `<ui-note>` → `./parts/ui/note.html`). The file holds the definition (`<midori-pager data-wc-definition><template shadowrootmode="open">…`), one part per file, named after its tag; the page loads `@wcstack/state` as well, which defines the tag.
- The loader fetches the file, parses it with `setHTMLUnsafe()` and puts its `[data-wc-definition]` elements into a hidden `#wcs-autoloader-definitions` at the end of the page. Text, comments and `<style>` outside the definitions are left behind: a part styles itself in its shadow root.
- A failure is reported with the file's URL (`Failed to eager load component '…'`): `HTTP 404`, a file with no definition, a browser without `setHTMLUnsafe()`; a tag nothing defines within 10 s (a page without `@wcstack/state`) fails instead of holding the other loads back.
- Under Trusted Types the file's text goes through the policy in wcstack's slot. The definitions go into the document: a scoped registry is not served.

**Component requirements** (vanilla loader): `.js` extension + `default` export of the custom element class:

```javascript
// components/ui/button.js
export default class UiButton extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' }).innerHTML = '<button><slot></slot></button>';
  }
}
```

- The `is` attribute (customized built-ins) is also auto-detected (the autoloader defines with `{ extends }`).
- A custom element outside every `@components/` namespace — another library's tag, a wcstack tag whose package loads later — is left alone since 4.7. Up to 4.6 one such element (a `<wcs-link>` when the autoloader's script came first, `<wcs-state>` under the split auto entry) threw `No matching namespace found` and no component of the page loaded.
- Components that fail to load are not retried (failure detection is the responsibility of `@wcstack/defined`). Dynamically added elements are also detected via MutationObserver. Waiters await the load promise itself, which settles on success *or* failure, so one broken component does not stall the other lazy loads.
- **Scoped custom element registries (Chrome/Edge 146+, Safari 26+, Firefox 159+) are supported by the autoloader**: lazy loading defines into the scanned root's own registry, the in-flight ledger is per registry, and a root whose registry is explicitly `null` is reported instead of silently skipped. On platforms without the feature, behavior is byte-for-byte unchanged. (The same registry resolution applies across wcstack: `<wcs-defined>` watches the registry its subtree resolves against — tags with no governing registry report `missing` immediately rather than pending forever — and every package's `registerComponents(registry?)` can define into a scoped registry — `@wcstack/router` alone does not run from one, it needs the page's; see `docs/scoped-custom-element-registries.md`.)
- **Under a CSP the inline import map needs a `nonce`** (`<script type="importmap" nonce="{RANDOM}">`) — being inline, it cannot take `integrity` — and `script-src` must allow whatever host `@components/` resolves to. Autoloaded components are page-supplied code, so they are outside the wcstack bundle's `integrity` coverage; hash them yourself if that matters.
- **`bootstrapAutoloader(options)`** (only when you bootstrap it yourself — `/auto` passes nothing) throws on an option it does not have or a value of another type (`[@wcstack/autoloader] bootstrapAutoloader: "…" is not one of its options, or not of the option's type.`). There is no `scanImportmap` (the import map is always read; 3.x accepted the option and ignored it).

## 7. Full index.html structure of the real demo (actual examples/router-spa skeleton)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <!-- Pins the app's root: on a deep link (/products/3) relative URLs resolve from it too -->
  <base href="/">
  <title>wcstack: router + state + fetch demo</title>
  <style>/* style active links via a.active */</style>
  <!-- I/O nodes before state: module scripts execute in document order, so every
       element is defined before state binds to it (§9-4). -->
  <script type="module" src="https://esm.run/@wcstack/fetch@5.7.0/auto"></script>
  <script type="module" src="https://esm.run/@wcstack/router@5.7.0/auto"></script>
  <script type="module" src="https://esm.run/@wcstack/state@5.7.0/auto"></script>
</head>
<body>

<nav aria-label="Main">
  <wcs-link to="/">Products</wcs-link>
  <wcs-link to="/about">About</wcs-link>
</nav>

<wcs-state>
  <script type="module">
    export default {
      // Router observation surface: parsed results, no path regex anywhere
      routeParams: {},   // <- typedParams: :productId(int) arrives as a number
      routeName: "",     // <- name attribute of the deepest matched route
      navigateUrl: null,
      productsFetch: { value: null, loading: false, error: null, status: 0 },
      productFetch: { value: null, loading: false, error: null, status: 0 },
      get productId() { return this.routeParams.productId ?? null; },
      get isList() { return this.routeName === "products"; },
      get isDetail() { return this.routeName === "product-detail"; },
      // The url follows the product opened last, which stays while another page is shown:
      // <wcs-fetch> keeps it and stays quiet there, and a re-visit shows the value it has.
      // (Going back to undefined would take the element's url away: the next visit fetches again.)
      openedId: null,
      $watch: { productId(id) { if (id !== null) this.openedId = id; } },   // also runs for a deep link's id
      get "productFetch.url"() {
        return this.openedId === null ? undefined : "/api/products/" + this.openedId;
      },
      get products() { return this["productsFetch.value"] ?? []; },
      openProduct() { this.navigateUrl = "/products/" + this["products.*.id"]; },
      goToProducts() { this.navigateUrl = "/"; },
    };
  </script>
</wcs-state>

<!-- Router: owns the URL, history, page <title>, and static pages -->
<wcs-router data-wcs="typedParams: routeParams; routeName: routeName; navigateUrl: navigateUrl">
  <template>
    <wcs-route path="/" name="products">
      <wcs-head><title>Products</title></wcs-head>
    </wcs-route>
    <wcs-route path="/products/:productId(int)" name="product-detail">
      <wcs-head><title>Product detail</title></wcs-head>
    </wcs-route>
    <wcs-route path="/about">
      <wcs-head><title>About</title></wcs-head>
      <section><!-- write static content directly (no data-wcs) --></section>
    </wcs-route>
    <wcs-route fallback>
      <wcs-head><title>Not found</title></wcs-head>
      <section>
        <h2>404</h2>
        <p><wcs-link to="/">Back</wcs-link></p>
      </section>
    </wcs-route>
  </template>
</wcs-router>
<wcs-outlet></wcs-outlet>

<!-- Headless fetch nodes (spread all outputs into state slots) -->
<wcs-fetch url="/api/products" data-wcs="...: productsFetch"></wcs-fetch>
<wcs-fetch data-wcs="...: productFetch"></wcs-fetch>

<!-- Data-bound pages live under state-managed <template data-wcs="if:"> (directly under body) -->
<template data-wcs="if: isList">
  <section aria-label="Product list">
    <ul>
      <template data-wcs="for: products">
        <li>
          <button type="button" data-wcs="onclick: openProduct; attr.aria-label: .name">
            <span data-wcs="textContent: .name"></span>
            <span>¥<span data-wcs="textContent: .price|locale('ja-JP')"></span></span>
          </button>
        </li>
      </template>
    </ul>
  </section>
</template>

<template data-wcs="if: isDetail">
  <section aria-label="Product detail">
    <button type="button" data-wcs="onclick: goToProducts">&larr; Back</button>
    <h2 data-wcs="textContent: productFetch.value.name"></h2>
  </section>
</template>

</body>
</html>
```

### Server-side SPA fallback (actual examples/router-spa/server.js)

```javascript
// SPA fallback: every non-API, extensionless GET returns index.html
if (!url.pathname.startsWith("/api/") && extname(url.pathname) === "") {
  const html = await readFile(join(__dirname, "index.html"));
  res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
  res.end(html);
  return true;
}
```

## 8. How to put your own custom elements on a route

- Write the tag directly inside the route and receive parameters via `data-bind` (§2).
- **Defining is outside the router's responsibility** — the autoloader (§6) or a manual `customElements.define()` is required separately.
- Alternative pattern (proven in router-spa): create no custom elements; put only `<wcs-head>` + static content in the routes, and switch the data-bound page DOM via `routeName`-derived getters in `<template data-wcs="if: ...">` directly under body. (Bindings inside routes work, so this is a choice, not a requirement — but it is the pattern the official demo ships.)
- **Pick the shape per page, not per project (router README, "Where route content lives").** The route body is the default: stamped on entry, removed on exit, bindings bound on insertion, and everything the router offers — `<wcs-head>`, `focus="heading"` / `announce=`, the per-route view transition — is keyed to it. Switch to the body-level `<template data-wcs="if: …">` form **when the DOM must stay in the document across the navigation**: leaving a route removes its body and entering puts the same nodes back (not rebuilt), so what the nodes hold survives (a half-filled form) but what needs them connected does not: a playing `<video>`, a list's scroll position (Chromium, WebKit), a component that tears down in `disconnectedCallback`. What the exception costs: `focus="heading"` finds no heading in the empty route body and falls back to the browser-default reset (`announce=` still reads `document.title`), and a view transition wraps the state branch update rather than the route swap. router-spa shows both — About is the default shape, the product pages are the exception.

## 9. Pitfall checklist

1. **Deep links break without a `<base href>`** — `/`, or the folder (`/ja/`): relative URLs resolve under the deep path, and an app in a subfolder matches no route (the router derives no basename).
2. **The server needs a SPA fallback** — without it, reloads and direct links 404.
3. **Bindings in router-stamped content work** (binder protocol: the router hands inserted subtrees — route content *and* `<wcs-head>` clones — to state, so per-route `<title data-wcs>` binds too). On a page **without** state the router warns about bindings that cannot work; the body-level `<template data-wcs="if:">` architecture remains a perfectly good pattern (router-spa still uses it).
4. **Script order — I/O node packages must come before `@wcstack/state`.** State last closes the window in which a `$command.x.emit()` reaches zero subscribers (command tokens are not replayed). Where the order is out of your hands, gate the emitting control on `<wcs-defined timeout>`'s `pending` output rather than awaiting `customElements.whenDefined()` (which never rejects).
5. In Light DOM layouts, elements with a `slot` attribute are only effective as direct children of `<wcs-layout>`.
6. A type mismatch is not an error but "no match" — `/products/abc` passes through `:productId(int)` and falls to the fallback.
7. Relative paths cannot be written on top-level routes. Nested routes use relative paths.
8. A getter that returns `undefined` before any value writes nothing, but one that goes back to `undefined` after a url takes the url away — the next visit fetches again: keep the value the element should keep in the state (the skeleton's `openedId`). The auto-fetch guard compares against the last url **actually fetched**, and a state that fetches nothing (empty/`undefined` url) does not update it: leaving a detail route and coming straight back to the same id re-enters with the same url and is **skipped**. Use `command.fetch` when a genuine re-run is wanted.
9. Autoloader load failures are not retried (waiters settle on failure too, so other lazy loads continue).
10. Under a CSP, route guards need the page nonce on the `<script>` that loads router (their `blob:` import inherits it) or `script-src blob:`, and they have no external-file form (§4).
11. **`data-bind` params are invisible to the upgrade-time `connectedCallback` of a not-yet-defined element** — they are assigned after `whenDefined()` resolves, which is after the upgrade (an already-defined element does get them before `connectedCallback`). Read them in a setter / `attributeChangedCallback`, define the element before the router renders, or bind `typedParams` on `<wcs-router>` into state (§2).
12. **A guard that forgets to `return` still rejects** (every falsy value cancels), and an **object return enters the route** — a guard that hands back the fetched record by accident also lets the user in. Do the authorization check first, then return `true` / a string / an object deliberately (§4).
13. **`data` is `null` on any navigation whose guards return no object** — wrap content that reads it in `<template data-wcs="if: routeData">`. The router does not cache it: revisiting the same route with other params loads again, so keep anything worth reusing in your own state.
14. **Text `{{ }}` directly under `<wcs-route>` or a layout template binds on the landing route only** — wrap it in an element (§1, §3); lint reports it (`wcs/route-bare-mustache`, 4.2). A `for:` / `if:` directly under `<wcs-route>` renders with `@wcstack/state` 4.0, but not at the top of a `<wcs-head>` (#204). Wrapping the whole body in one element works everywhere.
15. **`bootstrapRouter(options)` / `bootstrapAutoloader(options)` throw on an option they do not have** (`scanImportmap` included); `/auto` passes none (§1, §6).
16. **`on*#delegate:` handlers belong to the root they were bound in** (`state-binding.md` §8): a node your code moves under another root — out of a component's shadow root to `document.body` (a dialog) — keeps its bindings but not its delegated handlers; leave `#delegate` off it (a plain `on*:` listens on the element and follows it). Moving within the document (a route body → `<body>`) keeps them.
17. **A guard reads the session itself, inside its function.** It cannot see state, it runs before state on a page load, and its module is evaluated once: a session taken from state, or read at the module's top level, decides every navigation with what was there at page load — logged-in members are sent to `/login`, or a tab that logged out gets in. Read `localStorage` (the `<wcs-storage>` key) or the cookie inside the function (lint `wcs/session-read-at-module-top`, error in a guard's module).
18. **A page drawn as many components (a tree of them) must not live inside a route** — a parameter-only navigation (`/node/1` → `/node/2`) disconnects and connects every one of them. Keep it outside the router, shown by a flag the router's `routeName` sets, and leave the route holding only `<wcs-head>` (router README, "switch it with state"; the `org-planner` seam app).

## `<wcs-link>` in a list, and coming back to a row (4.24)

- `attr.to: .href` is the form that works on every release. Since 4.24 `to: .href` (a property binding) works too; up to 4.23 it left the `<a>` with no `href`, silently.
- **Handlers go inside the link or around it, never on it**: `<wcs-link>` is `display: none` and the click is on the `<a>` beside it (lint `wcs/link-handler`, error). A card that is a link with a ★: the button **beside** the link (a button inside an `<a>` still follows the link), in one wrapper per row.
- **Back** restores the scroll position of a list by itself, as long as the list still holds its rows (keep them in state).
- **Your own link back to a row** — "back to the list" after a detail page — is a push navigation, and the browser scrolls to the top when it has finished: a `scrollIntoView()` from a `$watch` on `routeName` is undone. Give the row an `id` and navigate to its fragment: `this.navigateUrl = "/#photo-" + id` (or `attr.to: backHref`). The browser scrolls to the row and focus moves to it (a link, a button, an element with `tabindex`); `scroll-margin-top` clears a sticky header.
