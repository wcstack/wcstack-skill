# wcstack on a page it does not own — islands and widgets

Sources: `docs/islands.md` (+ `.ja.md`), `docs/server-markup-format.md`, `docs/server-frameworks/` (a guide each for Hono, Django, Rails and Laravel — PHP, Go and Rust), `packages/turbo/README.md`, `packages/state/README.md` "Inserting markup yourself" and "Mounting Additional State", `docs/binder-protocol-design.md` §10, `docs/scoped-custom-element-registries.md`, `packages/state/src/features/release.ts`, `packages/state/src/features/diagnostics.ts`, and the `community-hall` seam app in `docs/seam-apps.md` (a CMS site with htmx 2, five islands, a widget on a Turbo site that runs wcstack 4.17). All verified against the actual files at v5.6.0; the htmx and Turbo frame snippets below were run in Chromium.

Read this before adding wcstack to a server-rendered site whose pages come from another template language and are swapped by htmx or Turbo, or before writing a widget that other sites paste into their pages. Everything else in this skill still applies inside the island.

## 1. Where the root goes

- **One root `<wcs-state>` per page, inside the body the navigator swaps** (htmx's `hx-boost`, Turbo Drive). The old root leaves with the old body; the new page's root binds the new page. Every island of the page is a key of that one state (`booking.*`, `filter.*`) — separate roots on one document collide (`[wcs/second-root]`, `#47`, the winner depends on load timing).
- **Never keep the root across a swap** (`hx-preserve`, `data-turbo-permanent`): the old root stays bound to the old page and the new page's markup is never walked. Nor the root's bindings: in a kept part they stay wired to the old page's state, and what is typed there never reaches the new one (the diagnostics add-on: `[wcs/kept-binding]`). An island that should outlive the page keeps its own root `<wcs-state>` in the kept element's shadow root.
- **What the server knows about the page** reaches the state as data. A seed volume puts it in the tree before the page is bound: `<script type="application/json" id="init">…</script>` then `<wcs-state mount="user" state="init"></wcs-state>`, then the root — in that order, with the root declaring no `user` of its own. Without a root the volume waits and nothing is drawn (the diagnostics add-on: `[wcs/volume-without-root]`, once after `load`). Write the JSON with the framework's JSON-script helper (Django `json_script`, Jinja `|tojson`, Laravel `@json($user)` with one variable): a `<` in it has to be `\u003c`, or a `</script>` or `<!--<script>` in a value swallows the page without a word. To let the root own the shape (defaults, the lint), declare the keys and read the script in `$connectedCallback`. `docs/islands.md` "Passing the server's values".
- **One volume per path, for as long as the root lives** — there is no unmount. Where only a part of the page is replaced and the root stays (a Turbo frame, `hx-get` into a region), a fragment that brings the same seed volume again is refused (`will not graft: another volume already holds "detail"` — when the holder has left the page, the message adds that it keeps its path and to write the new data to `"detail"` on the root) and its bindings draw the old data: write the fragment's seed to the root's path and take its volume out before handing the markup over (`docs/islands.md` has `rootHas()` / `takeSeed()` to copy).
- **A state module loaded with `src=`** is fine on every page since 4.20: each `<wcs-state>` naming it gets its own evaluation. On a page pinned to 4.19 or earlier, they shared one object — build the state inline from a factory instead.
- **The server's template language uses `{{ }}` too:** declare `$behavior: { enableMustache: false }` and write bindings as `data-wcs` and comment bindings (`<!--@@: total|locale-->`). Never put wcstack's `{{ }}` inside such a template — the server renders it first. The lint follows the declaration since 4.20.

## 2. Lists and branches the server draws (`enable-ssr="markup-1"`, 5.2)

A `for:` list is empty until the script arrives. A server with its own templates (ERB, Django, Blade, …) can draw the rows, and wcstack binds those same elements. Put `enable-ssr="markup-1"` on the root and marks around what was drawn, **right after the template**:

```erb
<script type="application/json" id="seed"><%= raw json_escape({ items: @items }.to_json) %></script>
<wcs-state mount="page" state="seed"></wcs-state>
<wcs-state src="/cart.js" enable-ssr="markup-1"></wcs-state>
<ul>
  <template data-wcs="for: page.items"><%= render "item", item: {} %></template>
  <!--wcs-rows-->
  <% @items.each do |item| %><!--wcs-row--><%= render "item", item: item %><% end %>
  <!--wcs-end-->
</ul>

<template data-wcs="if: page.open"><p>Open</p></template>
<template data-wcs="else:"><p>Closed</p></template>
<!--wcs-branch:1--><p>Closed</p><!--wcs-end-->
```

- **Draw the template and the rows from one partial**: a row has the template's elements in the template's order. Where the number or the shape differs, wcstack draws again and says `[wcs/server-markup]` once.
- **Bind with `data-wcs` in the rows**, not `{{ }}` or a comment binding: those do not have the shape of the server's text, and the row is drawn again.
- **The rows' data has to be in the page** (the seed above): a list fetched later is empty when the page is bound, and the server's rows go. The state's values win where the text differs.
- `<!--wcs-rows-->` … `<!--wcs-end-->` for an empty list too. `<!--wcs-branch:N-->` after the last `elseif:` / `else:`, with `N` the branch drawn (`if:` is 0); none when no branch is drawn. A `for:` / `if:` inside a row: write its template again in the row, with its own marks.
- Marks that do not pair stop the initialization, with an error that names the mark. Do not minify comments away. Not inside a Light DOM component. `$connectedCallback` runs, unlike after `@wcstack/server`.
- Never write the marks of `@wcstack/server`'s output by hand: they are not a promise. Rows with many getters and filters: have `@wcstack/server` draw them in a Node process beside the app (`docs/server-markup-format.md` B), rather than writing the computation twice.
- **The lint does not see a seed the template writes**: `wcs/path-dynamic-unknown` (info) says that the paths under it are unchecked. Lint the HTML the server sends, from the server's own tests, or give a `stateSchema`.

## 3. Turbo: `@wcstack/turbo` (5.2)

One script, no tag and no option, for a page that uses Turbo. **Put it before `@wcstack/state`'s line** (or `wcstack`'s): it has to see the page before it is bound.

```html
<script type="module" src="https://esm.run/@wcstack/turbo@5.6.0/auto"></script>
<script type="module" src="https://esm.run/@wcstack/state@5.6.0/auto"></script>
```

With it, take out `<meta name="turbo-cache-control" content="no-cache">` and every `turbo:*` handler of §4.

- **Back** binds the page again, with the seed volumes' data and the fields (found by `id`, or a `name` only one field has) as they were left, without a request. The root's own values start again and `$connectedCallback` runs: keep what should come back in a seed volume.
- **Streams and Frames** are bound, and what they take out is released. New markup may bring a seed volume for a path the page has: it replaces the value there. A `for:` / `if:` template goes inside an element, not at the top of the markup.
- **A morph** leaves alone what the bindings draw and merges the server's data into the seed volumes: what the server changed wins, the rest stays as the user left it. Rows are matched by `id`. Give each list an element of its own: everything directly beside a `for:` / `if:` template or a `{{ }}` is left alone too.
- Only the changed values are written: `$watch` the value's path (`"saved.items.*.price"`), not a parent.
- To keep unsaved input over the server's values, put the edits in a volume of their own and fall back (`this["local.edits"].price ?? this["saved.price"]`).
- Without it, a morph over bindings leaves the screen and the state different: the diagnostics add-on says `[wcs/morphed-binding]` once.

## 4. Markup another library inserts

The state walks its root once. Markup inserted later — an htmx swap into `#results`, a Turbo frame, an `innerHTML` — keeps its `data-wcs` and does nothing until it is handed to the binder (since 4.20 the diagnostics warn `[wcs/inserted-unbound]` a second later).

```js
const binder = () => globalThis[Symbol.for("wcstack.binder")];
const REGIONS = "#results, #booking";   // the regions the page's htmx swaps into

// htmx: htmx:load for each element a swap inserted; htmx:beforeCleanupElement for each it removes
document.addEventListener("htmx:load", (e) => {
  if (e.detail.elt.parentElement?.closest(REGIONS)) binder()?.bind(e.detail.elt);
});
document.addEventListener("htmx:beforeCleanupElement", (e) => {
  // a region's own children — what the server rendered there first too, which the page walk bound
  if (e.detail.elt.parentElement?.matches(REGIONS)) binder()?.release?.(e.detail.elt);
});

// Turbo frames, only without @wcstack/turbo (§3): the frame element stays and its children are replaced
document.addEventListener("turbo:before-frame-render", (e) => {
  for (const el of e.target.children) binder()?.release?.(el);
});
document.addEventListener("turbo:frame-render", (e) => {
  for (const el of e.target.children) binder()?.bind(el);
});
```

- **Hand over the new nodes, never their container.** An element the walk visited is left alone, with everything in it: `bind(#results)` after a swap into `#results` binds nothing.
- **A `for:` / `if:` template at the top of a fragment** is not rendered when handed over (`#204`): put it inside an element.
- **`release(subtree)`** (4.20, binder protocol version 2, the `release` add-on — in `/auto` and `.`; a `/core` page installs `@wcstack/state/features/release`) lets go of a subtree thrown away for good — whatever is bound under it, handed over or bound by the page walk (the server's first results). Without it, every set of results ever shown stays bound and every change writes into all of them. Released nodes are not bound again — hand over new markup. Never release content that comes back.
- **The binder is `undefined` until `@wcstack/state` has loaded**; markup inserted before that is bound by the first walk.
- **htmx attributes inside a `for:` / `if:` template** do nothing (rows are cloned after htmx processed the page), and a bound `attr.hx-get:` is not seen either. Keep `hx-*` outside wcstack templates.
- **htmx acts during the event's dispatch; bindings apply a microtask later.** Decide in htmx's own events (`htmx:confirm`), not on an attribute a binding sets.
- **One owner per element:** never let the server replace an element a binding renders (`hx-swap-oob`) — the new element is not bound.

## 5. History caches

htmx's history snapshot and Turbo's snapshot cache restore a page **as drawn**: no `<template>` left, comment bindings turned to text — it looks right and never updates (since 4.20 the diagnostics warn `[wcs/rendered-copy]`). On pages with islands, turn the cache off so that Back loads the page from the server (with Turbo: only without `@wcstack/turbo`, §3):

```html
<body hx-boost="true" hx-history="false">
<!-- Turbo -->
<meta name="turbo-cache-control" content="no-cache">
```

## 6. A widget on another site's page

A page defines `<wcs-state>` once: the first copy of `@wcstack/state` it evaluates defines it, a second copy does nothing (`[wcs/package-twice]`). A widget that loads `/auto` on a page that runs wcstack therefore runs on the page's copy, of whatever version. Give the widget a shadow root with a scoped registry and define wcstack's tags into it — every package's `bootstrapXxx(config, registry)` takes the registry:

```js
import { bootstrapState } from "https://esm.run/@wcstack/state@5.6.0";
import { bootstrapSse } from "https://esm.run/@wcstack/sse@5.6.0";

let registry = null;
function widgetRegistry() {
  if (registry === null) {
    registry = new CustomElementRegistry();
    bootstrapSse(undefined, registry);
    bootstrapState(undefined, registry);
  }
  return registry;
}

class PartnerWidget extends HTMLElement {
  connectedCallback() {
    if (this.shadowRoot) return;
    const shadow = this.attachShadow({ mode: "open", customElementRegistry: widgetRegistry() });
    shadow.innerHTML = `<wcs-state src="${new URL("./widget-state.js", import.meta.url)}"></wcs-state>…`;
  }
}
customElements.define("partner-widget", PartnerWidget);
```

- Import the main entries (they export `bootstrapXxx`), never `/auto` (it defines into the page's global registry), and pin the version.
- The shadow root is the widget's own root: one state tree beside the page's, and neither stylesheet reaches the other.
- Scoped registries ship in Chrome / Edge 146, Safari 26 and Firefox 159. Where `new CustomElementRegistry()` throws, show a fallback (a link to the full page) rather than run on the page's copy.
- **Pin state at 4.37.1 or later here.** Up to 4.37.0 a custom element in a `for:` row or an `if:` branch of a scoped shadow root — an I/O node or a component of your own — stays empty in Chrome 158 and later, Firefox and WebKit, with no word but `[wcs/element-undefined]`; elements outside rows and branches work.
- `@wcstack/router` does not work from a scoped registry alone (`route.initialize is not a function`): the URL belongs to the page, so a widget switches its views with `if:`.
- Turbo's snapshot is a clone, and a clone has no shadow root: the widget starts again in `connectedCallback`. Under `data-turbo-preview` on `<html>` show a placeholder.

## 5. Checking

- The lint reads templates in which `{{ }}` is the server's syntax, and fragments without a `<wcs-state>` (`wcs/state-absent` since 4.20 — their paths are not checked). To check a fragment's paths, lint the pages as rendered: render through the server, put each fragment into its page, run `npx @wcstack/lint --root=<public dir>` on the result.
- A main-flow e2e test that fails on any console warning catches `[wcs/inserted-unbound]` and `[wcs/rendered-copy]`.
- `@wcstack/testing` imports a state module anew for each `mount()`, so page-to-page flows (a second page, a second instance) belong in a browser test.
