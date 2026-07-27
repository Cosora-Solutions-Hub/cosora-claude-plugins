---
name: cosora-automation
description: Use proactively when working with Cosora Automation MCP for SEO campaigns, blog content, keyword and demand-intent research, Growth Intelligence, social campaigns, content calendars, product SEO, business profiles, revenue, orders, inventory, or other connected business workflows.
---

# Cosora Automation

Use Cosora MCP as the execution surface and this skill as the workflow guide.

## Establish context

1. Call `profile_get_active_workspace` before proposing a strategy or changing business-scoped data.
2. Confirm the active business, website, Content Site, Meta Page, and TikTok account required by the request.
3. Use the relevant `profile_select_*` tool when the requested resource is not active. Treat a workspace switch as a staged action that requires explicit confirmation.
4. Use MCP tool discovery as the source of truth. If a named tool is unavailable, report the connector or registry mismatch instead of pretending to execute it.

## Plan and approve execution

- Use `workflow_prepare_plan` for multi-step workflows.
- Allow read-only research and ordinary draft creation without an extra confirmation when the user has already requested them.
- Require explicit confirmation immediately before publishing, scheduling, deleting, switching workspace, or performing another consequential external action.
- Never interpret a request to draft, preview, prepare, or plan as permission to publish.

## Follow the domain workflow

### Growth and research

- Call `growth_research_demand_intent` before recommending a growth strategy or keyword brief.
- Separate verified evidence from assumptions and state material data limitations.

### SEO content

1. Select or create the campaign before drafting a post.
2. Call `seo_create_post` once for a new draft; it performs the normal research preflight.
3. Use `seo_prepare_content_plan` first only when the research needs separate review or when a material rewrite requires a new preflight.
4. Reuse the exact unexpired `preflightId` returned by the preparation step.
5. Call `seo_score_content_quality` before saving pasted HTML, an existing draft rewrite, or long-form article text.
6. Generate and assign inline images one slot at a time.
7. Call `seo_validate_seo_checklist` after the draft exists and return the real `previewUrl`.
8. Never invent a live URL.

### Product SEO and media

- Call `seo_research_product_assets` before referencing product links, images, or product claims.
- Prefer approved tenant media and existing library assets before creating new media.

### Social

- Call `social_list_meta_pages` and confirm the target page before planning a Meta campaign or post.
- Validate the caption, layout, media, CTA, and tags before asking for scheduling or publishing confirmation.

### Business data

- Inspect available mappings and data scope before querying revenue, orders, inventory, or operational metrics.
- Use read-only tools for analysis unless the user explicitly requests a supported mutation.

## Recover safely

- When `/mcp` shows the server but zero tools, report a tool registry or MCP handshake problem.
- When the server is disconnected, ask the user to verify the plugin configuration and token; do not request that they paste the token into chat.
- When authentication fails, direct the user to rotate or copy a new token from Cosora Agent Connection and update the plugin's secure configuration.
- Do not expose tokens, Authorization headers, customer secrets, or private identifiers in responses.

Use the detailed examples in [references/workflows.md](references/workflows.md) only when a task needs additional sequencing guidance.
