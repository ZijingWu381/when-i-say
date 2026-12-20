# When I Say…

I often type two words and expect a very specific answer. These tiny agent skills spell out the rest.

| When I say… | What I mean |
| --- | --- |
| [“In short”](skills/in-short/SKILL.md) | Give me the big picture in half a screen. Keep the one detail that could change my mind. |
| [“What now?”](skills/what-now/SKILL.md) | Tell me what needs my attention, then list the remaining steps in the order we agreed on. |
| [“How’s progress?”](skills/show-progress/SKILL.md) | Show me what’s done, what’s moving, and what’s stuck in a table I can scan. |

## One project, three replies

**In short**

> The new page loaded twice as fast in one test, but the browser had already cached it. We still don’t know what first-time visitors will see.

**What now?**

> **Needs you now** — Pick a cover, blue or tan.
>
> **Next in order**
> 1. Finish the last two link checks while you choose.
> 2. Add the cover and test the page with an empty cache.
> 3. Send you the preview for review.

**How’s progress?**

| Work | Progress | Needs you |
| --- | --- | --- |
| Cover | `○ Pick → ○ Add` | Choose blue or tan |
| Links | `██████░░` 6/8 passed | — |
| Layout | `████████` 3/3 sizes checked | — |

## Make it yours

Copy any folder under [skills](skills/) into [`~/.agents/skills/`](https://developers.openai.com/codex/skills/) for personal use in Codex. Try the phrase in a chat or call the skill by name, like `$what-now`.

To add a phrase, copy [In short](skills/in-short/SKILL.md) into `skills/your-phrase/SKILL.md`. Set `name` to the folder name, put the phrase in `description`, and describe the answer you want every time.
