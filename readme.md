# Jarvis MCP Example

This repository demonstrates the integration of an MCP (Model Context Protocol) server with Jarvis to automate content creation and management.

## Demo Video
[Watch the Loom Demo](https://www.loom.com/share/61c379835ce04fefa739e3342c517225)

## Summary
In this video, we explore how to set up and use an MCP server to connect Jarvis with various AI models (like Gemini 3 Flash and GPT-4). Key highlights include:
- **Server Setup:** Quickly connecting to an HTTP MCP server within the VS Code workspace and signing in via Google.
- **Tool Integration:** Once connected, Jarvis gains access to specialized tools for searching, exporting, and publishing educational content (exercises, lessons, etc.).
- **Content Operations:** Demonstrating how the agent can search for specific topics (e.g., "fräsen"), export exercise content as Markdown, and use that as a template to generate new content for other topics like n8n and low-code automations.
- **Workflow Automation:** Showing the potential for high-level prompts to handle multi-step tasks like creating 24 new questions in a similar style and linking them to existing subtopics.

## Key Tools
- `search_content`: Find metadata across topics.
- `get_content_as_markdown`: Export exercises and lessons.
- `create_content_from_markdown`: Generate new topics and material.
- `publish_content`: Make content live in Jarvis.
