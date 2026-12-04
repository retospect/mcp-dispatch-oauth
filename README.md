# mcp-dispatch-oauth

Sign-in for MCP servers built on [mcp-dispatch](https://github.com/retospect/mcp-dispatch).

**Status: 0.0.1 holds no code.** This release sets up the name and the path a
release takes (checks, build, publish from a tag).

What will live here: one OAuth 2.1 authorization server that any mcp-dispatch
host can use, drawn from the two that exist today in reticula-mcp and
precis-mcp. Assistants register themselves (no client id to type in), limited
to an allowlist of their hosts, with `localhost` callbacks for assistants that
run on your machine. The host says where it lives and supplies its accounts and
its database.

## Versions

Plain semantic versions. 0.1.0 will be the first release with code.

## Licence

MIT, as mcp-dispatch.
