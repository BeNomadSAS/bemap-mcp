# BeMap MCP

Gives your AI coding assistant — Claude, Codex, Gemini CLI, Cursor, Copilot and others — the
BeNomad BeMap API: every operation and field, and what most values mean. The
assistant looks things up instead of guessing, and checks each request before it
is sent.

## Download

**https://github.com/BeNomadSAS/bemap-mcp/releases** — the newest release, under
**Assets**:

| File | For |
|---|---|
| `benomad-bemap-<version>.mcpb` | Claude Desktop: double-click it |
| `benomad-bemap-mcp-<version>.tgz` | every other assistant |

Or clone this repository. How to install each: **[INSTALL.md](INSTALL.md)**.

## What is inside

Documentation, and the small program that serves it:

- the BeMap API reference — operations, fields, types, allowed values —
  generated from BeMap's own OpenAPI specification, with what BeMap's code
  declares about it: what most values mean, and the role a service needs
  where its endpoint declares one;
- BeNomad Tiles' API reference, from its own specification;
- BeMap's guides, tutorials and SDK pages;
- the service limits of BeMap's production (points per request, radii…);
- a skill: plain-text advice on choosing a service and avoiding BeMap's traps,
  with example requests and responses — for every assistant but Claude Desktop,
  which loads no skill from an extension.

No BeMap source code, no account or customer data, no map data, no calculation
engine: the only results in it are documentation examples. It works offline and
without an account; only sending a real request needs one.

## Install

| Your assistant | How |
|---|---|
| Claude Desktop | double-click the `.mcpb` |
| Claude Code — in a terminal or in VS Code | the `.tgz`, then a few commands |
| Cursor, VS Code Copilot, Codex, Gemini CLI, Zed, Devin | the `.tgz`, then a few lines of configuration |
| Any of them, from a clone of this repository | `git clone`, `npm install`, then the same configuration |

Step by step: **[INSTALL.md](INSTALL.md)**. Then ask your assistant:

> What are the required parameters for a BeMap routing request?

## Tools

<!-- BEGIN TOOL TABLE — generated, do not edit -->
| Tool | Purpose | Needs credentials |
|---|---|---|
| `bemap_list_services` | Catalogue: every service and its operations | no |
| `bemap_status` | Which release the snapshot describes, and whether an environment runs it | no (live check: yes) |
| `bemap_limits` | Request limits, map data release, geocoding back-ends | no (live check: yes) |
| `bemap_search` | Ranked search over operations, schemas, fields, enum values and guides | no |
| `bemap_get_operation` | One endpoint in full: method, URL, request body, response | no |
| `bemap_get_schema` | One type: its fields, and what every enum value means | no |
| `bemap_read_guide` | BeMap's guides, tutorials and SDK pages | no |
| `bemap_map_setup` | For any platform: asks which BeMap, which map and with or without an account; then the hosts, the sign-in and every guide using that map | no (live defaults: yes) |
| `bemap_try_request` | Check a body against the specification, then send it | **yes** (`validateOnly`: no) |
<!-- END TOOL TABLE -->

## Environments

| `env` | Host |
|---|---|
| `beta` | `bemap-beta.benomad.com` |
| `preprod` | `bemap-preprod.benomad.com` |
| `prod` (default) | `bemap.benomad.com` |
| `own` | your own BeMap installation, set with `BEMAP_BASE_URL` — its address, such as `https://bemap.example.com` |

## MCP protocol

The server speaks MCP 2026-07-28 and the 2025 revisions over stdio: the
client's first message picks the revision. It needs Node.js 20 or later.

Limitations:

- stdio only: no HTTP transport.
- No optional MCP features such as Tasks, resources or prompts: only tools.
- The tool list never changes while the server runs; a 2026-07-28 client may
  keep it for one hour.
- `bemap_map_setup` asks its questions in a form. A client that cannot show a
  form gets them as text; a 2025 client's form waits up to 10 minutes, and a
  2026-07-28 client's answers between two forms are kept for one hour.
- A "no" to testing with the account holds until the server restarts; it is
  not saved.

## Support

**bgis-support@benomad.com**. Use of this package is governed by
[LICENSE.md](LICENSE.md).

Documentation: https://benomad.com/dev/doc/bemap-api/
