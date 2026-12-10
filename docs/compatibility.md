# Compatibility

| Item            | Value                                                               |
| --------------- | ------------------------------------------------------------------- |
| DSH install gate | `>=0.2.2-rc.5 <0.2.3-0 \|\| >=0.2.3-alpha.4`                 |
| Local dev CLI    | Latest compatible stable; highest compatible prerelease otherwise        |
| Verified DSH     | Pending plugin-specific verification                                |
| Node.js          | `^24.22.3 \|\| >=26.13.1`                                           |
| Profile          | `{{DSH_PROFILE}}`                                                   |

## Integration contracts

List each DSH service, slot, route or DOM anchor the plugin relies on, and how the plugin behaves when it is missing. Check this list again whenever the verified DSH version changes.

- Host admission: DSH checks `engines.dsh` when present and falls back to `@deepseek-ai/dsh` peer ranges only when it is absent. Both fields declare the same range. DSH includes prereleases in comparisons: the RC branch ends before any 0.2.3 prerelease, and the next branch begins at alpha.4. See [DSH's plugin compatibility rules](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.md).
- Client: `./client` registers a lazy CommonJS factory through `window.__ModuleLoader__.load`. Source `inject` lists Cordis services; `dsh.client.external` lists module requests beyond the platform baseline. `dsh.client.inject` is informational metadata. This scaffold has no client module or service dependencies.
- Plugin Manager icon: DSH reads a package-root plugin's top-level `icon` from its exported `package.json`; the path is relative to the package root. This template declares `./icon.svg` and ships it in the npm package. Missing or invalid icons use DSH's default artwork. See the [versioned metadata guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.2/docs/cookbook/adding-a-package.md).
- These contracts were inspected in the published `0.2.0-rc.2` packages `@deepseek-ai/dsh-app-boot`, `@deepseek-ai/dsh-client-modules` and `@deepseek-ai/dsh-package-manifest`. See the [versioned module documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.2/packages/client/modules/README.md). Recheck the live contract before relying on a DSH API, then record plugin-specific services and tested behavior here.

## Manual verification

<!-- template:start -->

Blank scaffold verified on 2026-12-11 with Windows and Node 26.13.1: DSH 0.2.2-rc.5 and 0.2.3-alpha.4 each mounted the bundle in an isolated web profile. Both logged host `0.1.0 loaded` and browser `client 0.1.0 ready`.

<!-- template:end -->

Record the exact DSH version and observed host/client behavior for each verification. `pnpm smoke` checks installation and merged configuration only; confirm runtime activation with `pnpm dev` and the browser. `pnpm dev:cli` prefers the latest compatible stable npm release and falls back to the highest compatible prerelease SemVer version only when no compatible stable version exists; it does not rely on the `latest` dist-tag.

- TODO
