# When I Say…

I often type two words and expect a very specific answer. These tiny agent skills spell out the rest.

| When I say… | What I mean |
| --- | --- |
| [“In short”](skills/in-short/SKILL.md) | Give me the big picture in half a screen. Keep the one detail that could change my mind. |
| [“What now?”](skills/what-now/SKILL.md) | Tell me what needs my attention, then list the remaining steps in the order we agreed on. |
| [“How’s progress?”](skills/show-progress/SKILL.md) | Show me what’s done, what’s moving, and what’s stuck in a table I can scan. |

## Install

Copy this prompt into your AI assistant.

```text
Install the skills from https://github.com/ZijingWu381/when-i-say
as personal skills in this app. Copy each SKILL.md unchanged,
skip conflicts and verify the copies. If you can’t save skills,
use them in this chat only. Tell me which ones you saved.
```

<details>
<summary>Can’t open GitHub? Copy this all-in-one prompt instead.</summary>

```text
These are my shortcuts. Use each one when my request matches
its description. If you can save personal skills in this app,
save each file exactly as given, excluding the <<< marker lines.
Skip conflicts and verify each copy. Otherwise, use the skills
in this chat only. Tell me which ones you saved.

<<< skills/in-short/SKILL.md >>>
---
name: in-short
description: When the user says “In short”, “tl;dr”, or asks for the gist of your last reply, explain the same point in half a screen or less. Ignore incidental uses of the phrase.
---

Lead with the takeaway in one plain sentence. Make the connection between the key evidence and what it means easy to see. Keep the decisive number, caveat, or decision if omitting it would change the user's understanding.

Fit the whole answer in half a screen. If the viewport is unknown, aim for 3–5 short lines, roughly 60 words or fewer. Use a tiny comparison table if it says more in less space. Drop the preamble, process history, repeated conclusions, and new suggestions.
<<< END >>>

<<< skills/what-now/SKILL.md >>>
---
name: what-now
description: Use for “What now?”, “What's next?”, or requests to pick up the agreed plan after a milestone. Show remaining steps in order and what needs the user's attention now.
---

Start with **Needs you now**. For each active item that depends on the user, name the exact decision or action, where to take it, and what it unlocks. If nothing needs them, say so. Leave routine work with its owner.

Under **Next in order**, number the remaining steps from the latest agreed plan and amendments. Mark what's underway, what can run in parallel, and what must wait. Skip completed work unless one line helps orient the user.

If no next step was agreed, say so. Label any suggestion separately. Keep required approvals visible. This question alone authorizes no new work.
<<< END >>>

<<< skills/show-progress/SKILL.md >>>
---
name: show-progress
description: Use for “What's the status?”, “What's the progress?”, “Status?”, “Progress?”, or a progress check on ongoing work, experiments, or threads. Show a compact table with a text visualization.
---

Go straight to a Markdown table, one row per workstream. Put blocked or user-dependent items first. Group finished work and omit incidental details. Drop columns that only repeat a progress label. Skip the narrative recap.

| Work | Progress | State | Needs you |
|---|---|---|---|
| Draft | `✓ Outline → ◆ Review → ○ Send` | Waiting | Choose reviewer |
| Checks | `███░` 6/8 passed | 2 running | — |

Use the latest evidence you can verify. Label stale snapshots with their time and mark unknowns. Distinguish finished runs from validated results. Scale bars to known totals in the same unit. Otherwise use named stages or state symbols. Never guess a percentage or combine unlike totals.
<<< END >>>
```

</details>

Try **“In short”** after a long reply. Apps without personal skill storage can use the shortcuts in the current chat.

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
