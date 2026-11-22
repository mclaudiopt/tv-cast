# Cast (Vetro Shard for Samsung TVs)

Standalone project, split from the Notification Center repository (github.com/mclaudiopt/tv-notification-center). Goal: send **one notification to every Samsung TV on the home network**
(or a group, or one TV) through each TV's Notification Center, which shows the native Samsung banner over the running app.

## What exists (v0.1.0)
- `index.js` (Shard, plain **ES5**, runs in Vetro on the TV, Node 4.4 compatible), `ui.html` (panel, no `<form>`: the Vetro frame has no `allow-forms`), `manifest.json` (`id: cast`, no `exec`).
- Routes under `/plugins/cast/api/`: `state` (GET), `cast`, `test`, `tv` (add/update/delete), `scan`, `pair`, `confirm`, `lang`, `senderkey` (POST).
- `cast`: `{title,message,level,mode,duration,icon}` plus optional `group` or `tvIds`; answer `{results:[{id,name,ok,error}]}`; failed TVs are retried at 10 s, 30 s, 60 s.
- **Find TVs** works like Apps2Samsung: SSDP + sweep of port 8001 on the hub's /24; each Samsung Tizen TV answers `http://<ip>:8001/api/v2/` with name and model; then checks port 8099 for Notification Center.
- Only private addresses (192.168/10/172.16-31/127, or local names) are accepted as targets. Keys (Vetro pairing tokens) live in `ctx.config` and are never returned to the panel.

## Tested (one Samsung Q70C, Tizen 9, Vetro 0.7.0, pairing off)
Find TVs found three Samsung devices (the TV itself and two Smart Monitors); Cast delivered to the same TV listed twice (loopback and LAN address); a public address was refused.

## Not tested / open
- Casting to a **second TV with Notification Center installed** (the monitors found do not have it: a stock Samsung TV has no notification API, so each screen needs the Notification Center app + Shard).
- The **pairing** flow (Pair / Confirm with the 6-digit code) and the sender key.
- Ideas (see roadmap): groups and per-TV rules, delivery status view, Match alerts casting to all TVs, installing the companion app on discovered TVs (Apps2Samsung / TV-Store route, TV needs Developer mode).

## Build, install, test (Vetro on the TV, Developer mode on)
- Tooling is Vetro's `vetro-plugin.cjs` (from github.com/andrearicci93/vetro, `app/scripts/`): `node vetro-plugin.cjs check <folder>` and `pack <folder>` (writes `cast-0.1.0.vplugin`; delete an old `.vplugin` from the folder before packing or it is bundled).
- Install: `POST http://<TV-IP>:8099/plugins/install` with the bundle as body and header `X-Vetro-Sha256: <sha256 of the file>`; then `POST /plugins/cast/enable`. Update = `disable`, install again, `enable`.
- Limits of a Shard: ES5 only, <= 20 files, <= 512 KB, text only, no downloaded code, no `eval`/`new Function`. Keep sources ASCII (use `\u` escapes or `String.fromCharCode`).
- The panel buttons show a spinner then a green/red flash (`act()` in `ui.html`); keep that pattern for new buttons.

## Related projects (separate repositories)
- **Notification Center** (the banner Shard + companion app): github.com/mclaudiopt/tv-notification-center, PR to the Vetro catalog: github.com/andrearicci93/vetro-plugins/pull/20.
- This project (Cast): github.com/mclaudiopt/tv-cast.
- **Match alerts** (football goal banners): github.com/mclaudiopt/tv-match-alerts.
- Vetro itself: github.com/andrearicci93/vetro. Samsung TV know-how: see the user-level Claude skill `samsung-tizen-tv`.

No personal data (IP addresses, keys) belongs in this repository.
