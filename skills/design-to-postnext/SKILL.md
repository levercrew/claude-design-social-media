---
name: design-to-postnext
description: Plan a social media carousel or image post, design it in Claude Design, and save it as drafts in PostNext through its MCP server. Schedules only after a person confirms the text and the time. Use when someone asks to make, design, draft or schedule posts for Instagram, LinkedIn, X, Threads or TikTok with Claude and PostNext.
---

# Design a post in Claude Design and schedule it with PostNext

Work in six steps. Never skip step 5.

## 1. Read the brief

Ask only for what is missing:

- Who is the post for, and which question do they ask before they buy?
- What is the one point of the post?
- Which file proves it? Use only facts from that file.
- Which networks, and which day?

If a fact is missing, write [MISSING: what you need]. Do not invent numbers, reviews or customers.

## 2. Write the slides as text first

- Slide 1: the question or the result, 10 words at most.
- Slides 2 to 6: one idea on each slide, 20 words at most.
- Last slide: one action.

Show the text and wait for changes. Text is faster to correct than a design.

## 3. Design the slides in Claude Design

- Use the person's design system if they have one. If not, ask for two colours, one font and a logo.
- One artboard for each slide, 1080 x 1350 px (4:5). For TikTok photos, use 1080 x 1920 px.
- Body text at least 32 px, headings at least 72 px. Keep 80 px of margin on every side.
- Use the approved text word for word.
- Look at every slide before you show it: no cut text, no text over a busy photo, the same position for the logo.

## 4. Export and save the files

- Export each slide as PNG from Share, then Export. Name the files 01.png, 02.png and so on.
- Send each file to PostNext with `request_asset_upload` (up to 50 MB for each file). It returns an address, and the file goes there with an HTTP PUT.
- If the app you work in blocks that address, ask the person to upload the files at https://app.postnext.io/my-assets and give you the links.
- In ChatGPT, use `import_chat_file` for files attached to the chat.

## 5. Save drafts and stop

1. Call `list_connected_accounts`. If a network has two accounts, ask which one.
2. Call `create_post_draft` once for each network. Write a different text for each network.
3. Put the images in `media` in slide order, each with alt text that says what the slide shows.
4. If the pictures are made with AI and look real, turn on the AI label where the network has one: `instagramOptions.aiGenerated`, `xMadeWithAi`, `threadsOptions.madeWithAi`.
5. Show the final text, the account and the proposed time with the time zone. Ask for a yes. Then wait.

A draft is never published on its own.

## 6. Schedule and check

- After the yes, call `schedule_post` with a time and a time zone. PostNext has no "publish now" tool, so schedule a few minutes ahead.
- After the posting time, call `get_publish_status` and report each network.
- If the person changes the text after the yes, update the draft and ask again.

## Limits for each network

| Network | `platform` | Characters | Images in one post | Alt text |
|---|---|---|---|---|
| Instagram | `instagram` | 2,200 | 20 | 1,000 |
| LinkedIn | `linkedin` | 3,000 | 20 | 300 |
| X | `twitter` | 280 (25,000 with a paid account) | 20 | 1,000 |
| Threads | `threads` | 500 | 20 | 1,000 |
| TikTok | `tiktok` | 2,200 | 10 | Not stated |

- LinkedIn gets a post with several images, not a PDF document. Posts go to the personal profile, not to a company page.
- TikTok posts go to the TikTok inbox by default, and the person publishes them there.
- Read from PostNext's MCP server and docs on 30 December 2026. If the server refuses something, trust the server.
