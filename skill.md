---
name: service-stories
description: Use when working with Service Stories data or building an integration with it - listing companies, finding completed service tickets, reading stories (blog and social posts written from those tickets), starting story generation, or publishing stories to a website such as WordPress.
metadata:
  version: "1.0"
---

# Service Stories

Service Stories turns completed service jobs into content. A **ticket** is a completed job. A **story** is a post written from a ticket for one channel, such as a blog. A **company** is what the app calls a workspace. An **agency** can access its customer companies with one API key.

## Two ways to use it

- **MCP server**, for working with the data from an AI tool: `https://api.servicestories.com/api/mcp`. See https://docs.servicestories.com/connect-ai-tools.
- **REST API**, for writing code: `https://api.servicestories.com/api/developer/v1`. See https://docs.servicestories.com/quickstart.

Both need an API key in the `x-developer-api-key` header. Keys start with `ss_api_` and come from support@servicestories.com. Keep the key on a server: never put it in browser code or a repository.

## Get a story ready to publish

1. List companies (`GET /companies` or `list_companies`) and note the company ID (`cmp_`).
2. List its tickets (`GET /service-tickets?companyId=...` or `list_service_tickets`). Filter with `hasStories`, `dateFrom`, `dateTo` or `q`.
3. If the ticket has no stories, start generation (`POST /service-tickets/{id}/generate-stories` or `generate_stories`).
4. Check the ticket about every 30 seconds until `generationStatus` is no longer `generating`.
5. List the ticket's stories (`GET /service-stories?companyId=...&ticketId=...&platform=blog` or `list_service_stories`), then get the full story by its ID (`sty_`).
6. For a blog story, publish `title`, `contentHtml`, `featuredImage`, `slug`, `seoTitle`, `metaDescription` and `structuredData`. `contentHtml` has no `<h1>`.

## Rules

- `companyId` is required to list tickets and stories, so work through one company at a time.
- Generation uses the company's plan allowance. Generate only when asked, and don't start it again for a ticket that is still generating.
- Starting generation needs a key created by someone with the Editor role or higher.
- Lists return up to 100 items a page. Use `page` and `totalPages`.
- Each key can make 120 requests a minute.
- `404` also means the key can't access that company. `402` means the company's subscription has expired.
- The API can't create or edit companies, tickets or stories, and can't publish a story for you.
