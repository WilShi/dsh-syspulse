# Changelog

## 0.11.0 — 2026-12-27

- DSH 0.4.0-rc.1 compatibility: `engines.dsh` widened to `>=0.2.0-0 <0.5.0-0`; the
  46-item 0.3.0-rc.3 → 0.4.0-rc.1 upgrade guide was reviewed for the surfaces this
  plugin uses (client slot/store seats, `sidebarRightTabs`, locale/shortcuts/layout,
  `ctx.tools` and the host `webServer` route). Their contracts still accept the
  plugin's usage; no slot or store API change was needed.
  The `@deepseek-ai/cordis` peer range is now `>=4.1.0 <5.0.0` (0.4 ships 4.3.0).
- Fixed host route lifecycle: `ctx.webServer.register()` returns the route disposer
  as a function, but the plugin called a `{ dispose }` object. Disabling the plugin
  therefore leaked `/pulse-plugin`, and re-enabling in the 0.4 plugin manager
  failed with `webserver: duplicate prefix route "/pulse-plugin"`. The route is
  now registered once through the inject fiber and disposed through the returned
  function.
- Verified on DSH 0.4.0-rc.1 (Node 24.24.0, isolated DSH_HOME): `--dump-config`
  has no skip/disable; `pluginManager/listPlugins` shows `include:pulse`
  enabled/active; `/pulse-plugin/api/status` → 200; Pulse 监控 / Pulse 文件 main
  panels and their right-sidebar guide tabs render with 0 console errors; a
  plugin-manager disable → enable succeeds. `npm test` (17 pass),
  `npm run typecheck` and `npm run build` pass.

## 0.10.0 — 2026-12-16

- DSH 0.3.0-rc.2 compatibility: the client bundle now registers `meta: () => ({})`
  (a `ClientModuleMetaFactory`) instead of `meta: {}`, fixing the 0.3 console error
  `module styles: metadata of "dsh-syspulse" failed; ... TypeError: record.meta is not a function`.
  DSH 0.2.2-rc.5 ignores the `meta` field, so the same bundle stays compatible.
- Verified on DSH 0.3.0-rc.2 (isolated DSH_HOME: listPlugins active, console clean,
  Pulse monitor and Pulse files panels) and on 0.2.2-rc.5.

## 0.9.0 — 2026-12-15

- DSH 0.3.x support: `engines.dsh` widened to `>=0.2.0-0 <0.4.0-0`; verified real
  0.3.0-rc.2 boot + GUI both panels.
