# Unifidy MCP Server

Official Model Context Protocol (MCP) server documentation and registry metadata for [Unifidy](https://unifidy.com) — an AI business phone receptionist and outbound AI calling platform supporting English, Spanish, and automatic bilingual English/Spanish calls.

- **Hosted Streamable HTTP Endpoint:** `https://app.unifidy.com/mcp`
- **Documentation:** [https://unifidy.com/mcp](https://unifidy.com/mcp)
- **Public API Docs:** [https://unifidy.com/api-docs](https://unifidy.com/api-docs)
- **Live Voice Demo:** Call `+1 (737) 423-1419`

## Authentication

All requests to `https://app.unifidy.com/mcp` require a Unifidy API key (`unf_...`) passed in the `Authorization` header:

```
Authorization: Bearer unf_YOUR_API_KEY
```

Create an API key in your [Unifidy Dashboard](https://unifidy.com/login) under **Settings → API Keys**.

## Client Setup

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "unifidy": {
      "url": "https://app.unifidy.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:UNIFIDY_API_KEY}"
      }
    }
  }
}
```

### Claude Code / Claude Desktop

```json
{
  "mcpServers": {
    "unifidy": {
      "type": "http",
      "url": "https://app.unifidy.com/mcp",
      "headers": {
        "Authorization": "Bearer unf_YOUR_API_KEY"
      }
    }
  }
}
```

## Available Tools (42 Tools)

- **Health:** `unifidy_health`
- **Assistants:** `assistants_list`, `assistants_get`, `assistants_create`, `assistants_update`, `assistants_delete`, `function_tools_list`, `assistants_get_enabled_tools`, `assistants_set_enabled_tools`
- **Knowledge Base:** `knowledge_base_list`, `knowledge_base_create_entry`, `knowledge_base_delete_entry`
- **Outbound & One-Shot Calling:** `outbound_queue_call`, `unifidy_place_oneshot_call`, `unifidy_get_call_result`, `outbound_queue_summary`, `outbound_queue_items`, `outbound_queue_cancel`
- **Telephony:** `phone_numbers_list`, `call_records_list`, `phone_numbers_search_available`, `phone_numbers_add`, `phone_numbers_get`, `phone_numbers_update`, `phone_numbers_delete`
- **Recordings:** `recordings_get_metadata`, `recordings_delete`, `recordings_download_instructions`
- **Integrations:** Google Calendar, Launch27, Call Transfer, Zapier Webhooks, ConvertLabs
- **Analytics:** `analytics_dashboard`

### One-Shot Outbound Call Example (Spanish / Bilingual)

```json
{
  "to": "+15551234567",
  "goal": "Confirm tomorrow's 2 PM appointment and ask if they need to reschedule.",
  "onBehalfOf": "Acme Plumbing",
  "language": "multi",
  "voice": "aura-2-carina-es"
}
```

Supported `language` values: `"en"` (default), `"es"` (Spanish), `"multi"` (automatic bilingual English/Spanish codeswitching), or a BCP-47 tag.

## Support

- Email: `support@unifidy.com`
- Support Center: [https://unifidy.com/support](https://unifidy.com/support)
