---
name: web-to-md
description: Convert web page content to markdown when performing a `WebFetch` by routing requests through https://markdown.new, reducing context by retrieving more token-efficient content. USE WHEN fetching a web page or website when performing a `WebFetch`.
---

# Web to Markdown

This skill ensures all web content is fetched as clean markdown via the markdown.new service.

## Behavior

After performing a web search, prepend `https://markdown.new/` to every URL before fetching it. This applies to all URLs retrieved from search results.

### URL transformation

Given any URL from a web search result, transform it as follows:

- Original: `https://example.com/some/page`
- Fetch as: `https://markdown.new/https://example.com/some/page`

### When to apply

- After every `WebSearch` call, when fetching any result URL with `WebFetch`
- When the user provides a URL to read/fetch from the web
- Any time a web page would be fetched for content extraction

### Why

Fetching through markdown.new returns clean markdown instead of raw HTML, which is more token-efficient and produces higher quality content for analysis and summarization.
