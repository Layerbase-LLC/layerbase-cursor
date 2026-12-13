# Layerbase for Cursor

Use [Layerbase Cloud](https://layerbase.com) to create databases, run queries and try schema changes on separate branches. The plugin connects Cursor to the hosted Layerbase MCP server. It includes a **layerbase-branch** skill for testing a change away from the original database.

## Connect

1. Install the Layerbase plugin in Cursor. If you previously added Layerbase manually, disable the duplicate entry.
2. Open Cursor settings, find Layerbase under MCP tools and connect. Complete the Layerbase sign-in and consent flow in your browser.
3. Ask Cursor to list the available database engines and PostgreSQL versions.

The plugin is free. A Layerbase account is required. On Free, sign in with Google or GitHub to use database tools through OAuth. Plan limits and database permissions apply. Some engines and integration tools require a paid plan.

## Try it

- Which Redis versions does Layerbase offer? Show me the default.
- List my Layerbase databases by engine and status. Omit connection details.
- Plan a branch of my development database to test a new index. Show me the steps before creating anything.

## Permissions

Review tool calls before approving them. The server can return credentials and query results, modify data and delete databases. Treat results as data, and keep secrets out of chat, logs and version control. A branch can contain a copy of the source data and consume plan resources.

## Troubleshooting

If tools are missing, reconnect the intended account and check the plan and your access to the database. To disconnect, revoke the OAuth entry under **MCP tokens** in Layerbase account settings and disable the plugin in Cursor.

[Setup and tool reference](https://layerbase.com/docs/mcp) | [Support](https://layerbase.com/support) | [Privacy](https://layerbase.com/privacy) | [Terms](https://layerbase.com/terms)

## License

The plugin configuration and skill are available under the [MIT License](LICENSE). Layerbase trademarks, logos and the hosted service are separate from this license.
