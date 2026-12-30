# MCP server

**Trigger:** the repo ships a Model Context Protocol server. An MCP `server.json`, or source that builds a server on an SDK. The SDK names to look for, checked 2026-12-30:

- **npm:** `@modelcontextprotocol/server` (v2) or `@modelcontextprotocol/sdk` (v1)
- **PyPI:** `mcp` or `fastmcp`
- **Other languages:** `server.json`, or the server entry point in source

A dependency alone is not enough. A repo that only *calls* MCP servers uses the same packages and is a client.

An MCP server is installed by pasting a config block into a client and restarting it. The client reports a failure as "server disconnected" and nothing else, so a packaging defect that any other project would surface as a build error surfaces here as a tool that silently is not there. Every item below is about the gap between what the README tells someone to paste and what actually resolves.

- [ ] **The install block in the README resolves.** A config that runs `npx -y <pkg>` or `uvx <pkg>` against a name that is not on the registry fails for every reader, and it fails after they have already edited their client config. Check it, do not read it:

```bash
PKG=            # the package name from the README install block
npm view "${PKG:?set PKG}" version                                                             # npx
curl -s -o /dev/null -w '%{http_code}\n' "https://pypi.org/pypi/${PKG:?set PKG}/json"            # uvx, pipx: 200 or 404
```

  A 404 here is `P1`. The same applies to an npm version badge — `img.shields.io/npm/v/<pkg>` renders as a broken "invalid" pill for a package that does not exist, which is the first thing on the page. **A repo not yet published leads with the local path config** — `node /absolute/path/to/dist/index.js`, with a sentence saying `npx` replaces it once the package is on npm — rather than shipping a command that documents a future. For Python, that is `uv run --directory /absolute/path <script>`. `P1`.

  Then check the arguments. Every flag the block passes to the server has to exist in the server's own argument parser, and its value has to be used. Most parsers exit on an unknown flag, and the client shows the same bare "disconnected"; a flag that is parsed and dropped is quieter, because the server starts with the wrong settings. `P1`.

- [ ] **The ownership marker matches `server.json` `name`.** The registry reads the marker off the published package and compares it to the name being claimed; a mismatch or a missing marker rejects the publish. It is two strings in two files with nothing comparing them, which is the shape every drift takes. Where it lives depends on the package type ([registry docs](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/package-types.mdx), checked 2026-12-30). `P1`.
  - **npm:** `mcpName` in `package.json`
  - **PyPI and NuGet:** the string `mcp-name: <server name>` in the package README; an HTML comment is fine
  - **Cargo:** the same string as visible text, because crates.io strips HTML comments
  - **Docker/OCI:** the image label `io.modelcontextprotocol.server.name`

- [ ] **`server.json` `version` and every `packages[].version` match the version in the package manifest** (`package.json`, `pyproject.toml`). Three copies of one number. A stale `packages[].version` points the registry entry at a tarball that is not the code in the repo, and the client installs the old one without an error. `P1`.

- [ ] **`server.json` validates against the `$schema` it declares**, not just against a reading of it. Fetch the schema named in the file and run it through a validator rather than eyeballing the shape. Two traps, both of which parse as valid JSON, read as obviously correct, and are rejected on the first publish attempt:
  - **Argument discriminators.** A `packageArguments` entry missing `"type": "named"` fails `NamedArgument`, which requires both `type` and `name`.
  - **String length caps that are not in the obvious place.** `ServerDetail.description` carries `maxLength: 100`, and it lives under `definitions`, not at the top level — so a validator pointed at the root properties reports nothing wrong. Two of three repos audited on one day were at 167 and 118 characters. The `package.json` description is a separate string with no such cap, which is exactly why they drift past it unnoticed. `P1`.

- [ ] **The publish workflow exists at all.** Do not check the workflow's contents before checking that `.github/workflows/` has one. A repo can carry `server.json`, `mcpName`, a `glama.json`, and every packaging artifact while shipping no publish workflow and no CI — the packaging looks complete because every file a reviewer would open is present. Confirm the directory listing, not just the files you went looking for. `P2`.

- [ ] **The publish workflow can perform the *first* publish, not only subsequent ones.** npm Trusted Publishing is configured per-package in the npmjs.com package settings, and a package that has never been published has no settings page to configure. A workflow with `id-token: write` and `--provenance` but no `NODE_AUTH_TOKEN` therefore 404s on run one and works on every run after, so it looks correct in review and fails exactly once — at launch. Either the first publish is done by hand with a token and the workflow takes over after, or the workflow carries a token path for the bootstrap case. Say which in the release notes. `P1`.

- [ ] **Tool results are bounded.** Every tool returns into a context window, so a handler that returns whatever the upstream gave it is a denial of service against the model: one call to an unbounded list or search can consume the budget the conversation needed. Check that each tool caps what it returns — a `limit` parameter with a default and a hard maximum, a date range, a truncation with a stated count of what was dropped. Unbounded dumps are `P2`, or `P1` where the upstream size is unbounded by nature (logs, search, file reads).

## README section this contributes

```markdown
## Install

Add to your client config:

    <the block that actually resolves today — local path until the package is published>

<one line naming what replaces it after the first publish>
```

If the package is not published yet, the README says so in that sentence rather than shipping the `npx` form early. A reader who pastes a config that cannot resolve has no way to tell your bug from theirs.
