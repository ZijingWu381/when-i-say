# When I Say…

I often type two words and expect a very specific answer. These tiny agent skills spell out the rest.

| When I say… | What I mean |
| --- | --- |
| [“In short”](skills/in-short/SKILL.md) | Give me the big picture in half a screen. Keep the one detail that could change my mind. |
| [“What now?”](skills/what-now/SKILL.md) | Tell me what needs my attention, then list the remaining steps in the order we agreed on. |
| [“How’s progress?”](skills/show-progress/SKILL.md) | Show me what’s done, what’s moving, and what’s stuck in a table I can scan. |
| [“So … right?”](skills/so-right/SKILL.md) | Check my interpretation. Keep what holds and correct the smallest mistaken step. |
| [“What about X?”](skills/what-about/SKILL.md) | Change one thing, keep my other constraints, and tell me if the answer changes. |
| [“Where exactly?”](skills/where-exactly/SKILL.md) | Take me to the exact line, figure panel, or control and show me what to look for. |
| [“Are you sure?”](skills/are-you-sure/SKILL.md) | Recheck the original evidence and tell me what held up or changed. |
| [“Give me the prompt”](skills/give-me-the-prompt/SKILL.md) | Give me one block I can paste into a fresh chat without explaining everything again. |

## Install

**If your assistant can read this private repo**, paste this prompt.

```text
Install all eight skills from the skills/ folder of
https://github.com/ZijingWu381/when-i-say as personal skills.
Copy each SKILL.md unchanged, skip conflicts and verify the copies.
If you lack access, ask for the all-in-one prompt. If you can’t save
skills, use them in this chat only. Tell me what you saved.
```

<details>
<summary><strong>No repo access?</strong> Copy this all-in-one prompt instead.</summary>

```text
Use these eight shortcuts when my request matches a description.
If this app supports personal skills, save each file exactly as given,
excluding the <<< marker lines. Keep existing skills intact, verify
each copy and tell me what you saved. If you can’t save skills,
use them in this chat only.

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

<<< skills/so-right/SKILL.md >>>
---
name: so-right
description: Use for “So … right?”, “Does that mean …?”, or “对吧？” when the user is testing their own interpretation. Skip casual agreement.
---

Give a verdict on the exact claim first. If it’s partly right, keep what holds and correct the smallest mistaken step in the user’s wording. Show the decisive fact, condition, or counterexample.

If the evidence leaves it open, name what would settle it. Keep the answer as short as the correction allows.
<<< END >>>

<<< skills/what-about/SKILL.md >>>
---
name: what-about
description: Use for follow-ups like “What about X?”, “How about Y?”, or “X 呢？” that change one part of the previous question.
---

Carry forward the goal, constraints, and criteria. Work out what X replaces or adds. Lead with whether the answer changes, then give the reason. If a comparison was underway, use the same units and show X alongside the relevant baseline.

Flag any assumption that breaks. Ask only if different readings would change the answer. Treat a proposed alternative as a question unless the user asks to switch.
<<< END >>>

<<< skills/where-exactly/SKILL.md >>>
---
name: where-exactly
description: Use for “Where exactly?”, “Path?”, “哪里？” or requests to locate a specific claim, file, figure, result, or control from context.
---

Lead with a verified link or location. Pinpoint the decisive lines, page and panel, labeled plot element, or menu path. Add a short excerpt or landmark so the user can recognize it immediately.

If the answer combined sources, map each part to its location and label the inference. If you can’t verify a location, say what you could check. Never invent a path or citation.
<<< END >>>

<<< skills/are-you-sure/SKILL.md >>>
---
name: are-you-sure
description: Use for “Are you sure?”, “Check again”, “你确定吗？” or a challenge to a previous answer that calls for verification.
---

Isolate the disputed claim and the user’s objection. Reopen the primary evidence or redo the calculation. Test the strongest plausible reason the answer could be wrong.

Lead with what held up, changed, or remains unresolved. Show the decisive evidence and where to find it. If you were wrong, identify the error and correct its consequences. If you couldn’t recheck, say so.
<<< END >>>

<<< skills/give-me-the-prompt/SKILL.md >>>
---
name: give-me-the-prompt
description: Use for “Give me the prompt”, “给我完整的提示词”, or a request for a paste-ready instruction another assistant can use without this conversation.
---

Return one complete, copyable block in the user’s voice. State the task, essential context, decisions already made, constraints, and desired output. Include the latest revisions in full and respect any length limit.

Name required inputs and flag anything the recipient won’t have. Omit private details that aren’t needed. Preserve approval boundaries. Stop at drafting unless the user also asks you to act.
<<< END >>>
```

</details>

Try **“In short”** after a long reply, then **“Give me the prompt”** to take the same task to another chat.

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
