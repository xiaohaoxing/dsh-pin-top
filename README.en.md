# dsh-pin-top

> Forked from [MingGH/dsh-pin-top](https://github.com/MingGH/dsh-pin-top).
> Upstream is no longer updated. This repository has been maintained
> independently since v2.3.0: DSH version compatibility, fixes and docs.
> Original code and design belong to the upstream author; see [LICENSE](LICENSE).

A DeepSeek Harness (DSH) plugin: gathers the harness's own pinned sessions into a dedicated sidebar section, and adds macOS-style colour labels plus workspace navigation buttons.

English | [中文](README.md)

![Pinned section in the sidebar](docs/screenshots/pinned-section.png)

1. **Pinned sessions gathered** — reads DSH's own `pinnedSessionIds` and shows each pinned session as a row in its own sidebar section, opened in a single click. Pinning and unpinning still go through the harness's menu item and hover pin; this plugin keeps no second copy of that state.
2. **Colour labels** — right-click any session to pick a colour; it pins the session through the harness's own `pinSession`, and the row tint and dot follow.
3. **Three header buttons** — locate the current session, collapse all, expand all.

The three parts are independent: a missing service degrades only its own feature and never keeps the host from booting.

## Colour labels

Right-click any session row → **Label colour ▸**:

![Label colour menu](docs/screenshots/color-menu.png)

After picking a colour the row leading cell becomes a dot and the row is tinted in that colour:

![A pinned row after picking a colour](docs/screenshots/color-picked.png)

- Seven macOS system colours, with dark variants applied automatically; the current colour is marked ✓.
- Picking a colour also pins the session; **No colour** clears the label without unpinning, and the in-row unpin action unpins without dropping the label.
- An idle pinned row shows its colour dot; while running, waiting, or unread it shows the host's own status indicator instead. Shipped session rows get a matching dot to the left of their timestamp.
- Colours live in `~/.dsh/pin-top/labels.json`, read and written by the Host half over `GET` / `POST /pin-top/labels` behind the host's connection check.

## Locate, collapse, and expand

![The three workspace header buttons](docs/screenshots/header-buttons.png)

- **◎ Locate** — scrolls the current session into view; when it is hidden by a collapsed group it opens only that session's own group chain. It neither selects nor opens the session.
- **⤓⤒ Collapse all** / **⤒⤓ Expand all** — these click the host's own group rows, so expansion state and the host's persisted view stay exactly in sync.

![The three button glyphs](docs/header-glyphs.png)

(Left: locate. Middle: collapse all. Right: expand all. Rendered from the coordinates in the code; the real glyphs follow the theme foreground.)

## Install

### Pick the right profile first

DSH installs plugins into a **profile**, and **different launch paths read different profiles**. A plugin installed into the wrong one reports no error, yet never shows up in the Plugins page and never takes effect.

| How you start DSH | profile | Notes |
| --- | --- | --- |
| Open `DeepSeek Harness.app` (desktop) | `desktop` | The desktop app reads `~/.dsh/profiles/desktop` |
| `dsh --profile web`, or the Web UI in a browser | `web` | Reads `~/.dsh/profiles/web` |

If you use both, install twice — once per profile. A single install does not cover both.

```sh
# Web (dsh --profile web / the Web UI in a browser)
dsh plugin --profile web add github:xiaohaoxing/dsh-pin-top#v2.6.1

# Desktop (macOS; on Windows use %LOCALAPPDATA%\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd)
"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" \
  plugin --profile desktop add github:xiaohaoxing/dsh-pin-top#v2.6.1
```

Or open **Plugins** → **Add plugin** and paste `github:xiaohaoxing/dsh-pin-top#v2.6.1`:

![The Add plugin dialog](docs/screenshots/install-dialog.png)

### `add` installs; it does not enable

`add` only writes the package into the profile's `dependencies` and into `node_modules`. It does **not** add it to `dsh.profile.bundles`. The Plugins page renders from `bundles`, so until you add it there **the row does not appear at all** — there is no switch to flip.

Two steps are required after installing:

1. **Enable it**: restart DSH, then turn the `dsh-pin-top` switch on in **Plugins**.
   The command-line equivalent (DSH must be closed):

   ```sh
   node -e '
   const fs=require("fs");
   const f=process.env.HOME+"/.dsh/profiles/web/package.json";   // use desktop for the desktop app
   const p=JSON.parse(fs.readFileSync(f,"utf8"));
   const b=p.dsh.profile.bundles;
   if(b.indexOf("dsh-pin-top")===-1) b.push("dsh-pin-top");
   fs.writeFileSync(f, JSON.stringify(p,null,2)+"\n");
   console.log("bundles:", b.join(", "));
   '
   ```

2. **Restart DSH.** Configuration is read at startup; editing it without a restart changes nothing, because the running instance keeps the configuration it loaded.

### Confirm the install

```sh
# All three must be true before the install is real
grep -c "dsh-pin-top" ~/.dsh/profiles/desktop/package.json   # expect 2 (dependencies + bundles)
ls ~/.dsh/profiles/desktop/node_modules/dsh-pin-top          # directory exists
```

In the UI: the **◎ ⤓ ⤒** buttons appear at the right of the Workspace section header (that header row, not the top of the page). If it is installed but still invisible, check whether it loaded:

```sh
curl -s http://127.0.0.1:<current GUI port>/pin-top/labels -w "\nHTTP %{http_code}\n"
```

`403 forbidden` means loaded (expected; the connection fence rejects the unauthenticated request). `404` means not loaded — go back to the enable and restart steps.

To update, `remove` the old version and `add` the new one; to uninstall, `remove dsh-pin-top`.
For local development use `add file:<path to this repo>`, or `plugin_manager` `install_bundle` with the repository root as its target.

## Development

```sh
node _test/smoke.mjs     # 256 assertions
node --check client.js
node --check index.js
```

```
package.json          # bundle manifest (dsh.bundle.patch + dsh.client)
cordis.patch.yml      # inserts one Host row
index.js              # Host half: label store + /pin-top/labels routes
client.js             # Client half: pinned section, colour menu, header buttons, styles, zh/en dictionaries
locale/{zh,en}.json   # display metadata
icon.svg
docs/                 # README screenshots
_test/smoke.mjs       # offline smoke test
```

Appearance is driven by `TUNING` at the top of `client.js` (row height, spacing, tint strength, collapse limit, menu order); saving the file hot-reloads it.

## Known limits

- One colour per session, stored locally, not synced across machines.
- The pinned section holds at most `maxVisible + 2` rows (6 by default); the rest collapse into "N more pinned…".
- In the collapsed rail the section label and control rows are hidden, leaving only icons per row.
- Dictionaries cover zh and en only.

## Getting help

This repository is maintained independently; please report problems to
[this repository's issues](https://github.com/xiaohaoxing/dsh-pin-top/issues).
Upstream is no longer updated and no longer accepts reports.

## Changelog

| Version | Change |
| --- | --- |
| 1.0 | Pinned section in the sidebar, opened in a single click |
| 1.1 | The row's pin matches the host pin badge, with a slash on hover |
| 2.0 | macOS-style colour labels; picking a colour pins the session |
| 2.1 | "No colour" moved first, whole-row right-click, Shift+F10 |
| 2.2 | Three header buttons: locate / collapse all / expand all |
| 2.3 | DSH 0.3 support: `engines.dsh` widened to `^0.3.0-rc.2` (the old `<0.3.0-0` refused every 0.3 release) |
| 2.4 | Docs: the desktop / web profiles differ, and `add` installs without enabling |
| 2.5 | Docs: credit the upstream project and split where issues belong |
| 2.6 | Fix: colour labels were refused with 403 on DSH 0.3.0-rc.x (use `admit` + `connection.authentication`, keep the old `requestRejection` path) |
| 2.6.1 | Docs: this repository is maintained independently; report issues here |

## License

MIT
