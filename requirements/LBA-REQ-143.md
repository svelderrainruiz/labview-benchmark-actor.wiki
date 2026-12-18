# LBA-REQ-143: The ecosystem UI page as a read-only MCP resource

## Status

Planned

## Area

MCP server

## Statement

The MCP server shall list the read-only resource
`lba-ecosystem://ui/page` (`text/html`), the page that `src/page.ts` of
the ecosystem-ui package (`ecosystem-ui-types`) renders for the package's
reference reading (`examples/reference-reading.ts`), only while the folder
of the `labviewBenchmarkActor.ecosystemUiRoot` setting holds both files,
and shall read it without writing any file or taking any path from an MCP
argument.

## Rationale

On 18 Dec 2026 the operator decided that the UI of a release
(the TypeScript UI of the ecosystem-ui package, per the release rule of
UI-REQ-007 in ecosystem-ops issue 106) is attached to this server as one
read-only resource, built by a pull request. The resource follows
[[ADR-0084]]: a fixed pathless URI, side-effect-free reads, and the folder
given only through the stdio process environment.

## Acceptance Criteria

- `resources/list` lists `lba-ecosystem://ui/page` with `text/html` beside
  the capture resources only while the configured folder holds a package
  whose `src/page.ts` renders `examples/reference-reading.ts`. Any other
  folder, an empty setting or a package that renders nothing lists no such
  resource, and `resources/read` of its URI then answers -32002.
- `resources/read` of the URI returns the page `src/page.ts` renders for
  the reading; the server writes no file and opens no network connection.
- Measured on Node 24.19.0 with the ecosystem-ui package at commit
  6055ecd: 3088 bytes, equal to the output of its `npm run page` command.

## Verification

`node test/ecosystem-ui-page.mjs` (also in `npm test`), with
stand-in packages written in a temporary folder; the real package's page
is covered by its own tests. The Node version of the VS Code extension
host is not measured by this change; a host that cannot load TypeScript
lists no resource.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-143]]

## CodeRef

src/mcp/ecosystemUiPage.ts; src/mcp/benchmarkActorMcpServer.ts; src/mcp/runBenchmarkActorMcpServer.ts; src/mcp/benchmarkActorMcpServerProvider.ts; test/ecosystem-ui-page.mjs; docs/testing/test-plan.md

## RTM Status

Planned
