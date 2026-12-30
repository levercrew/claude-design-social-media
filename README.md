# Claude Design to social media: make carousels with Claude and schedule them with the PostNext MCP

Use Claude for the whole path of a social media post: plan it, design the slides in Claude Design, save drafts in PostNext and schedule them after you approve. This repo has one Claude skill, five prompts, the limits for each network and an example week plan.

It works for Instagram, LinkedIn, X, Threads and TikTok. Nothing is published until you say yes.

[Get the skill](skills/design-to-postnext/SKILL.md) | [Read our full guide](https://www.levercrew.com/blog/automate-social-media-with-claude/) | [Example week plan](examples/week-plan.csv) | [Español](README.es.md)

## How it works

| Step | Who | Tool | Result |
|---|---|---|---|
| 1. Plan | You | Your brief and one source file | One point for each post |
| 2. Write | Claude | Chat | The slide text, to correct before the design |
| 3. Design | Claude | Claude Design | One artboard for each slide |
| 4. Export | You or Claude | Share, then Export | PNG files in order |
| 5. Draft | Claude | PostNext MCP | One draft for each network |
| 6. Approve | You | Chat | A yes for the text and the time |
| 7. Publish | PostNext | Its schedule | The post, and a status report |

## Set up in 5 minutes

You need a Claude account and a PostNext account. PostNext's MCP server works on every plan. The Free plan has 1 social account and 10 posts a month, and drafts do not count.

**1. Connect PostNext.** In Claude, open the [PostNext page in Claude's directory](https://claude.ai/directory/postnext) and connect it. In Claude Code, run this command, then type `/mcp` and sign in:

```bash
claude mcp add --transport http --scope user postnext https://mcp.postnext.io/api
```

**2. Add the skill.** In Claude Code:

```bash
npx skills add levercrew/claude-design-social-media
```

In the Claude app, download the folder `skills/design-to-postnext`, make a ZIP file and upload it where your account shows skills. Steps: [how to install a Claude skill](https://www.levercrew.com/claude-skills/how-to-install/).

**3. Set the permissions.** In Claude's connector settings, set the PostNext tools that schedule, cancel and delete to **Always ask**. If you do not have that option, use **Needs approval** in Manual mode.

Then ask: "Make a carousel for LinkedIn and Instagram from this article, and save it as drafts."

## Five prompts to copy

They work with or without the skill. To try them, use the example company in our [test files](https://github.com/levercrew/claude-marketing-prompts/tree/main/test-files/en).

### 1. Plan one week

~~~text
Read the attached brand brief and article. Give me five posts for next week in a table:
day, network, the question a buyer asks, the format, the one point and the line in the
files that proves it. Use each buyer question at most twice. Write MISSING where the
files have no proof.
~~~

### 2. Write the slides

~~~text
Write the text for a carousel of 6 slides from row 1 of the plan. Slide 1 is the
question, 10 words at most. Slides 2 to 5 have one idea each, 20 words at most. Slide 6
has one action. Use only facts from the attached files. Do not design anything yet.
~~~

### 3. Design the carousel

~~~text
Design these 6 slides in Claude Design with our design system. One artboard for each
slide, 1080 x 1350 px. Use the text exactly as it is. Headings at least 72 px, body text
at least 32 px, 80 px of margin. Then look at each slide and correct cut or crowded text
before you show me.
~~~

### 4. Save the drafts

~~~text
Save this carousel in PostNext as two drafts, one for Instagram and one for LinkedIn.
Write a different text for each network and alt text for every slide. Show me both
texts, the accounts and a time for Tuesday morning, Madrid time. Do not schedule
anything until I say yes.
~~~

### 5. Check the week

~~~text
Check in PostNext if this week’s posts were published. Give me a table with network,
time, status and the reason for any error. For Instagram and X, add the numbers PostNext
has. Then name one thing to repeat next week and why. Do not explain a number without a
cause in the data.
~~~

## Limits for each network

| Network | Characters | Images in one post | Alt text characters | Slide size we use |
|---|---|---|---|---|
| Instagram | 2,200 | 20 | 1,000 | 1080 x 1350 px |
| LinkedIn | 3,000 | 20 | 300 | 1080 x 1350 px |
| X | 280, or 25,000 with a paid account | 20 | 1,000 | 1080 x 1350 px |
| Threads | 500 | 20 | 1,000 | 1080 x 1350 px |
| TikTok | 2,200 | 10 | Not stated | 1080 x 1920 px |

These are the limits of the PostNext MCP server on 30 December 2026. The slide sizes are our working sizes.

## Know this before you start

- **LinkedIn:** posts go to your personal profile, not to a company page. You get a post with several images, not a PDF document.
- **TikTok:** posts go to your TikTok inbox by default, and you publish them there.
- **Facebook Pages:** not in the MCP server. Use the PostNext app.
- **Publish now:** there is no such tool. Schedule a few minutes ahead.
- **Uploads:** some AI apps block the upload address. Then add the files at [app.postnext.io/my-assets](https://app.postnext.io/my-assets).
- **AI labels:** Instagram, X and Threads have an AI label that you can turn on in the draft.

## Questions

### Can Claude post to Instagram by itself?

Only through a tool that you connect, such as a scheduler with an MCP server. With PostNext, Claude saves a draft first. A person confirms the text and the time, and PostNext publishes.

### Can Claude Design make an Instagram carousel?

Yes. Ask for one artboard for each slide and give the size. Claude Design exports PNG, PDF, HTML and ZIP files. It works best with a design system, because each slide then uses the same fonts and colours.

### Do I need Claude Code?

No. The PostNext connector and Claude Design both work in the Claude app. Claude Code helps when you want the files to go to PostNext without a manual upload.

## What we checked

We read the tool names and limits from the PostNext MCP server on 30 December 2026, and the export formats from [Anthropic's guide to Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design). This skill is version 1. If a step fails in your setup, [open an issue](https://github.com/levercrew/claude-design-social-media/issues).

## About

This repo is kept by [LeverCrew](https://www.levercrew.com/), an AI marketing agency for sales and marketing teams, based in Barcelona and Madrid. We make [content with AI](https://www.levercrew.com/ai-content/) this way. One of our founders runs PostNext. LeverCrew is not part of Anthropic. Contact: info@levercrew.com

## Licence

Free to use, change and share, also at work: [MIT licence](LICENSE). Product names and trademarks belong to their owners.
