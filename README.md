# doomscroll remote-config

The **heal channel** for the Doomscroll desktop app (app repo `SPEC.md` §9).
One file, `config.json`, served from:

```
https://raw.githubusercontent.com/doomscroll-app/remote-config/main/config.json
```

Every installed app fetches it at launch and before a sync (at most once every
5 minutes), validates it, and overlays it on its baked-in defaults. It lets us
fix an X query-id rotation, tune pacing, or pause a feature **without shipping a
release**.

## Rules

- **Override, never requirement.** Every field is optional. Remove a field and
  the app falls back to its baked value. An unreachable, invalid, oversize
  (> 64 KB) or too-new (`schemaVersion` > 1) file is ignored whole; the app
  keeps its last good copy or the baked defaults. A bad push can't break the
  app; it just does nothing.
- **Public repo: no secrets, ever.** No cookies, tokens, API keys or webhook
  URLs. Query ids and feature-flag names are public X identifiers.
- **Never hand-edit.** Build every change with the app repo's builder (below),
  which validates with the app's own parser and rejects unknown keys and
  secret-looking values.

## What's in `config.json` today

A mirror of the app's baked defaults, so hosting it is a no-op:

| Field | Meaning |
|---|---|
| `schemaVersion` | `1`. The app ignores files with a major above what it understands. |
| `queryIds.Bookmarks` / `TweetDetail` / `Viewer` | GraphQL query ids (16–32 chars, `A-Za-z0-9_-`). |
| `riskProfiles.<id>` | `{ delayMinMs, delayMaxMs }` page pacing for `cautious`, `balanced`, `brisk`, `rapid`, `maximum` (0–60000 ms). |
| `killSwitches.bookmarksImport` / `enrichment` / `autoSync` | `true` pauses that feature fleet-wide. |
| `message` | `null`, or one line (≤ 280 chars) shown in the app. |
| `features.<bookmarks\|tweetDetail\|viewer>.<flag>` | Optional GraphQL feature-flag overrides (not set today). |

## Before any change: repeat what is already on

The builder starts from the app's baked defaults **every time**. It does not read
the live file. So pass a `--set` for every override that is live now, plus your
new one. Leave one out and you silently undo it: setting only a `message` would
switch a paused feature back on.

Before you commit, run `git diff config.json` in this repo. Only the fields you
meant to change should differ.

## How to rotate a query id

The app already re-discovers rotated ids from x.com's JS bundles on a 404. Use
this channel when that self-heal fails (the canary alerts, or users report).

1. Find the fresh id: open x.com in a browser, DevTools → Network, filter
   `graphql`, open your bookmarks; the request path is
   `/i/api/graphql/<queryId>/Bookmarks`.
2. In the **app repo**, build the file:
   ```powershell
   npm run remote-config:build -- --set queryIds.Bookmarks=<new id>
   ```
   It prints `ACCEPT`, the change list, and writes `remote-config-out/config.json`.
   A bad value prints `REJECT` with the exact field and writes nothing.
   Add a `--set` for every other override that is live now (see above).
3. Copy that file over `config.json` here, check `git diff config.json`, commit,
   push to `main`.
4. Confirm: `curl.exe -s https://raw.githubusercontent.com/doomscroll-app/remote-config/main/config.json`
   (raw.githubusercontent.com caches for up to ~5 minutes), then run the canary
   (below). Apps pick it up on next launch or before their next sync.

Other changes use the same builder: `--set killSwitches.bookmarksImport=true`,
`--set "message=Imports are paused. Back soon."`, `--set riskProfiles.balanced.delayMaxMs=4000`,
`--set features.bookmarks.<flag>=false`. To revert one,
rebuild without its `--set` but keep the `--set` of every other live override.

## How the canary uses it

The app repo's transport canary (GitHub Actions, every 4 hours, burner account)
fetches this same URL, validates it with the app's `validateRemoteConfig`, and
runs the real transport with these `queryIds.Bookmarks`, `queryIds.TweetDetail`
and `features`. Its result reports `configSource: remote` when it used this file
and `baked` when it couldn't (fetch failed / invalid).

The loop: **break** (X rotates an id) → **detect** (canary fails, Discord alert
names the stale id) → **heal** (push a fixed `config.json` here) → **verify**
(Actions → Transport Canary → Run workflow; green with `configSource: remote`
proves the fleet's config works).
