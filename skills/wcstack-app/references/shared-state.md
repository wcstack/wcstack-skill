# State shared through a server (`$remote`, `@wcstack/sync`)

Several people on one list, board or form, each seeing what the others write. Sources: `packages/sync/README.md`, `packages/state/README.md` "Sharing state with a server", `docs/remote-state-design.md` (+ `.ja.md`), `examples/shared-list/`. The example was run in Chromium with the published 5.7.0 packages.

**Experimental**: the names, and what the two sides send each other, may change in a minor. Say so to the user, and pin `@wcstack/state` and `@wcstack/sync` to one version, in the page and on the server.

## 1. Is it the right tool

| The app | Use |
|---|---|
| Several people change the same data and see each other's changes | `$remote` + `@wcstack/sync` |
| One visitor's data kept on the server, live in all their tabs (a cart) | the same, with `mode: "single"` (§4) |
| The page loads and saves its own data | `<wcs-fetch>` |
| The server only tells (prices, a feed) | `<wcs-sse>` / `<wcs-ws>` |
| Tabs of one browser | `<wcs-broadcast>` / `<wcs-storage>` |

It needs a server process of the user's own (Node.js, Bun or Deno) that keeps WebSocket connections. It is not a server and not a database. A static host is not enough.

## 2. The page

One `state.js` is read by the page **and** by the server. Only what `$remote.paths` names is shared; the rest (`draft`, a filter) stays the page's own. Do not touch `document` or `window` at the top of the file.

```js
// state.js
export default {
  $remote: { url: "/sync", paths: ["title", "items"], status: "sync" },
  $listKeys: { items: "id" },              // needed: each list of objects, a list in a row too
  title: "", items: [], draft: "", sync: { state: "connecting", error: "" },
  add() {
    this.items = this.items.concat({ id: crypto.randomUUID(), text: this.draft, done: false });
    this.draft = "";
  },
};
```

`$remote` is **not in the full entry**: `@wcstack/state/auto` does not have it. Use `/core`, the add-ons and `installSync()`, from jsDelivr's plain files (never `esm.run` for the split form):

```html
<script type="importmap">
{ "imports": {
  "@wcstack/state/core": "https://cdn.jsdelivr.net/npm/@wcstack/state@5.7.0/dist/split/core.js",
  "@wcstack/state/features/list-keys": "https://cdn.jsdelivr.net/npm/@wcstack/state@5.7.0/dist/split/features/list-keys.js",
  "@wcstack/state/features/remote": "https://cdn.jsdelivr.net/npm/@wcstack/state@5.7.0/dist/split/features/remote.js",
  "@wcstack/state/features/script-guard": "https://cdn.jsdelivr.net/npm/@wcstack/state@5.7.0/dist/split/features/script-guard.js",
  "@wcstack/sync/client": "https://cdn.jsdelivr.net/npm/@wcstack/sync@5.7.0/dist/client.esm.js"
} }
</script>
<script type="module">
  import { bootstrapState, installFeatures } from "@wcstack/state/core";
  import listKeys from "@wcstack/state/features/list-keys";
  import remote from "@wcstack/state/features/remote";
  import scriptGuard from "@wcstack/state/features/script-guard";
  import { installSync } from "@wcstack/sync/client";

  installSync();
  installFeatures([listKeys, scriptGuard, remote]);
  bootstrapState();
</script>
<wcs-state src="./state.js"></wcs-state>
<p>Connection: <output data-wcs="textContent: sync.state"></output></p>
<p role="alert" data-wcs="textContent: sync.error"></p>
```

- **Never leave `script-guard` out.** What others wrote is shown on this page: without it, a `javascript:` URL of theirs bound to `href` runs here when it is clicked. Since 5.6 `$remote` does not start without it, and the message names it.
- `crypto.randomUUID()` exists on `https:` and `localhost` only: over plain `http:` on a LAN the `add()` above fails. Serve the page over `https:`, or make the id another way.
- Other features the page uses are add-ons too: `temporal` for `$watch`, `formats` for the formatting filters (`state-binding.md`, split entries).
- `paths`: `"items"` is the value and everything under it; `"!items.*.editing"` leaves a field out; `"rows.*.done"` shares one field of rows the page loads itself. A getter cannot be shared: share what it computes from.
- `status` gets `{ state, pending, error, user, loading }`. `state` is `connecting`, `live`, `offline`, `signed-out`, `refused` or `user-changed` (the cookie is somebody else's now). After the last three the page does not connect again: tell the user to sign in or reload. Declare it with the two fields you bind, or the lint warns about them. Always show `sync.error`: a refused change goes back, and this is where the reason is. It stays until a change at the same place is saved, or until the page writes `this["sync.error"] = null`.
- `commands: ["clear"]` names methods the page may ask the server to run: `await this.$remoteCall("clear")`.
- A shared text field may be bound with `value:`. While a write waits for its answer only the latest text is kept behind it, so there is no save for each key. `value#onchange:` sends it once, when the field is left.
- A text two people edit at once is not merged: the later write of a field stands, and nobody is told. Where that must not happen, name the path in `guard` (§6). `this.count++` of two at once is one: count in a method in `commands`, with `$remoteCall`.
- A change made while offline is in the page's memory: a reload loses it. Show `sync.pending`.
- The page sends the query of its own address: `/lists?list=home` connects to `/sync?list=home`.

## 3. The server

```js
import http from "node:http";
import { WebSocketServer } from "ws";
import { createSync, toRequest, refuse } from "@wcstack/sync";
import state from "./state.js";
import { sessionOf, memberOf, lists, tasks } from "./app.js";   // the app's own

const sync = await createSync({
  state,
  origins: ["https://shop.example"],                     // the pages that may connect
  access: {
    authenticate: async (req) => {                       // who is it? null: nobody
      const session = await sessionOf(req.headers.get("cookie"));
      return session && { user: { id: session.userId }, expires: session.expires };
    },
    room: async (user, params) => {                      // which state? null: no entry
      const member = await memberOf(params.get("list"), user.id);
      return member && { name: member.listId, user: { ...user, role: member.role } };
    },
    shape: (t) => ({ title: t.text(50), items: t.list({ id: t.id(), text: t.text(200), done: t.flag() }, 500) }),
    write: { title: ({ user }) => user.role === "owner" || "Only the owner renames the list", "items.*": true },
  },
  stores: {
    title: { load: (list) => lists.nameOf(list), save: (name, list) => lists.rename(list, name) },
    items: { load: (list) => tasks.of(list), save: ({ put, del }, list) => tasks.write(list, put, del) },
  },
});

const server = http.createServer(/* the app */);
const sockets = new WebSocketServer({ noServer: true, maxPayload: 1 << 20 });
server.on("upgrade", (incoming, socket, head) => {
  socket.on("error", () => {});
  const req = toRequest(incoming);
  if (!sync.allowed(req)) return socket.end("HTTP/1.1 403 Forbidden\r\nConnection: close\r\n\r\n");
  sockets.handleUpgrade(incoming, socket, head, (ws) => sync.connect(req, ws));
});
server.listen(3000);
process.once("SIGTERM", async () => { server.close(); await sync.end(); process.exit(0); });
```

- **`params` is what a page asks for.** `room` must check that this user may enter; returning `params.get("list")` unchecked lets anybody in.
- **`shape` is required** and is the only way in: each value is built again from it, and a field it does not have is refused, and never sent to a page either. Give every text and list a real limit. Its types are the page's too: export `shape` from a file of its own, and in `state.js` write `/** @typedef {import("@wcstack/state/hub").Data<typeof import("./shape.js").shape>} Shared */`, then `items: /** @type {Shared["items"]} */ ([])` — no row type written twice.
- **`write`**: without a rule a path is read-only. Only `true` allows; a string is the reason the user sees. For rows: `{ add, change, remove, move }` (`move` is never asked for a list with a sync store: its order is the store's, a new row is the last one, and moving rows is refused. To order rows, give them a field and sort by it). A rule gets `state`, as it was **before** the change, and `after`, as it would be: `"items.*": ({ after }) => after.total <= 100 || "Over the budget"`.
- **`stores`**: a change is saved before anyone else sees it. A list gets the rows that changed, `put: [{ row, was }]` and `del: [{ key, was }]`: write them in one transaction. `throw refuse("An item needs a text")` tells the user why; `throw stale()` when the row is no longer `was`. A value that may be lost is named in `unsaved: ["cursor"]`.
- A function of `stores` has `patience` seconds (30). After that a save is refused, and the changes behind it go on. Hand the last argument, an `AbortSignal`, to the database, and make a save safe to do twice. With `windows`, `find` is called several times at once.
- wcstack makes no table. Write the schema and the queries, with parameters.
- When another part of the app writes the table: `await sync.changed("items", list)`. Where somebody is signed out: `sync.recheck()`.
- Bun and Deno connect differently: the README's "Other servers".
- A room lives in one process. With several, send all of a room to the same one.

## 4. One state per visitor

```js
access: { mode: "single", days: 30, shape, write: ["cart", "!cart.*.price"] }
```

No room and no sign-in: each browser has its own state, found by a cookie the answer to the page sets. `const { cookie } = await sync.visit(req)`, then `Set-Cookie`, and that answer must not be cached. With `authenticate`, each user has one instead. Never let the page write a price: leave it out of `write` and look it up on the server.

## 5. Several rooms on one page

Each room is a volume; its `state.js` is the one the server has, unchanged, and the address is on the element, so one file serves many rooms:

```html
<wcs-state json="{}"></wcs-state>
<wcs-state mount="team" src="./board.js" remote-url="/sync?list=team"></wcs-state>
<wcs-state mount="mine" src="./board.js" remote-url="/sync?list=mine"></wcs-state>
<h2 data-wcs="textContent: team.title"></h2><small data-wcs="textContent: team.sync.state"></small>
<ul><template data-wcs="for: team.items"><li data-wcs="textContent: .text"></li></template></ul>
```

- Volumes are an add-on here: `installFeatures([listKeys, scriptGuard, scopes, remote])`, `scopes` from `@wcstack/state/features/scopes` (one more line in the import map).
- In `board.js` every path is the room's own (`this.items`, `$listKeys: { items: "id" }`, `this.$remoteCall("clear")`); in the HTML it has the mount in front.
- A room that is cut or refused says so in its own `sync`; the others go on. Show each one's state. Nothing is atomic across two rooms.
- Rooms with another `state.js` are another `createSync()`, at an address of its own.

## 6. Two people edit one text (`guard`)

```js
$remote: { url: "/sync", paths: ["notes", "items"], guard: ["notes", "items.*.text"], status: "sync" },
get lost() { return this["sync.refused"]?.find((r) => r.path === "notes" && r.theirs !== undefined); },
useMine() { this["sync.refused"] = []; },
useTheirs() { this.notes = this.lost.theirs; this["sync.refused"] = []; },
```

```html
<textarea data-wcs="value: notes"></textarea>
<template data-wcs="if: lost">
  <p>Somebody else changed the notes. Theirs is:</p> <pre data-wcs="textContent: lost.theirs"></pre>
  <button data-wcs="onclick: useMine">Use mine</button> <button data-wcs="onclick: useTheirs">Use theirs</button>
</template>
```

- A change made on a value that is not there any more is refused. The field keeps what this person wrote, and nothing is sent from there **until the place is taken out of `sync.refused`**: always draw the choice, or that field is never saved again.
- Read `this["sync.refused"]`, not `this.sync.refused`. Rows are named by their keys: `{ path: "items.*.text", keys: ["a1"], value, theirs }`.
- An entry without `theirs` was refused for another reason (a rule, a failed save): the field shows the agreed value again, and `value` is what was lost.

## 7. Pitfalls

| Symptom | Cause |
|---|---|
| `[wcs/feature-not-installed] $remote …` | `remote` is not in `installFeatures`, or the page loads `/auto` |
| Nothing is shared and nothing is said | The same, on a `/core` page without the `diagnostics` add-on: add it while developing |
| `createSync` throws at start | The message names what is missing: a store for each shared path (or `unsaved`), `origins`, `shape`, `authenticate`, `room` |
| `createSync` throws and names a list | A list of objects without a key's name in `$listKeys`, or with a function there |
| `sync.error` is `not saved: no answer` | A function of `stores` took longer than `patience` |
| The socket answers 403 | The page's origin is not in `origins`: `http://localhost:3000` and `http://127.0.0.1:3000` are two |
| `sync.state` is `refused` | `room` returned `null` |
| `sync.state` is `signed-out` | `authenticate` returned `null`; the page does not try again until it is loaded again |
| A change jumps back | No `write` rule, or the shape does not have it: read `sync.error` |
| The HTML from the server is empty until the page connects | The first values are not drawn into the HTML |

Try it with **two browser contexts**, not two tabs of one sign-in: one adds, the other sees it; one without the right is refused and told; reload, and it is still there.
