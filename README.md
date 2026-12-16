# ArcSight MCP

ArcSight reports which files depend on a file before an agent edits it. The server is local stdio. It reads the repository you point it at. A tool call does not upload source.

The tools are `check_file_impact`, `check_diff_impact`, `plan_fix`, and `architecture_status`.

## Install

In a small git repository, add this to `.cursor/mcp.json`. This does not run `init` and does not scan the repository.

```json
{
  "mcpServers": {
    "arcsight": {
      "command": "npx",
      "args": ["-y", "arcsight@1.0.31", "mcp"]
    }
  }
}
```

Reload the editor. Automatic fixes and Git hooks stay off.

`npx arcsight@1.0.31 init` asks before it writes. Declining writes nothing. A repository over 4,000 files, 32 MB, or a single file over 1 MB is refused before the impact tools read it.

This repository does not contain the engine. `index.js` starts `arcsight@1.0.31`.

## Links

* Website: [https://arcsight.ai](https://arcsight.ai)
* npm: [https://www.npmjs.com/package/arcsight](https://www.npmjs.com/package/arcsight)
* Issues: [https://github.com/joepenmandev/arcsight-mcp/issues](https://github.com/joepenmandev/arcsight-mcp/issues)
