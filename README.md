# rubygems-latest-gems — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://rubygems.org/api/v1/activity/latest.json` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/rubygems-latest-gems
- **Apify Actor ID:** `furkan_orbeyi/rubygems-latest-gems`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-rubygems-latest-gems": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/rubygems-latest-gems"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "name": "runapi-kie",
  "downloads": 80,
  "version": "0.1.0",
  "version_created_at": "2026-12-01T10:04:28.266Z",
  "version_downloads": 80,
  "platform": "ruby",
  "ruby_abi": null,
  "authors": "RunAPI",
  "info": "The KIE Ruby SDK is the language-specific package for KIE on RunAPI. Use this package for image and video upscaling workflows when your application needs request bodies, task status lookup, and consistent RunAPI errors in Ruby.",
  "licenses": [
    "Apache-2.0"
  ],
  "metadata": {
    "runapi_slug": "kie",
    "homepage_uri": "https://runapi.ai/models/kie",
    "changelog_uri": "https://github.com/runapi-ai/kie-sdk/blob/main/CHANGELOG.md",
    "bug_tracker_uri": "https://github.com/runapi-ai/kie-sdk/issues",
    "source_code_uri": "https://github.com/runapi-ai/kie-sdk",
    "documentation_uri": "https://github.com/runapi-ai/kie-sdk/blob/main/ruby/README.md"
  },
  "yanked": false,
  "sha": "93c5b8ca8d80aeac91123b4e84db39731ca97b1689bf38775f696887ecb6ac69",
  "spec_sha": "50f7ae5c65bd3a807acc266107097381f3a4f41ed33e7141afb54e3d435501d2",
  "project_uri": "https://rubygems.org/gems/runapi-kie",
  "gem_uri": "https://rubygems.org/gems/runapi-kie-0.1.0.gem",
  "homepage_uri": "https://runapi.ai/models/kie",
  "wiki_uri": null,
  "documentation_uri": "https://github.com/runapi-ai/kie-sdk/blob/main/ruby/README.md",
  "mailing_list_uri": null,
  "source_code_uri": "https://github.com/runapi-ai/kie-sdk",
  "bug_tracker_uri": "https://github.com/runapi-ai/kie-sdk/issues",
  "changelog_uri": "https://github.com/runapi-ai/kie-sdk/blob/main/CHANGELOG.md",
  "funding_uri": null,
  "dependencies": {
    "development": [],
    "runtime": [
      {
        "name": "runapi-core",
        "requirements": "~> 0.6.1"
      }
    ]
  },
  "_sourceUrl": "https://rubygems.org/api/v1/activity/latest.json",
  "_extractedAt": "2026-12-01T12:47:13.015Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~rubygems-latest-gems/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
