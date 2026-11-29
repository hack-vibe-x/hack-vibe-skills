---
name: anti-ai-slop
description: Checks a design, page, UI, slide or piece of UI copy for "AI slop", the generic look and wording that makes work read as machine-made, and says what to fix. 60 signals in 8 categories (color, typography, layout, components, copy, motion, imagery, system), each with a severity. Use when the user asks to review, audit, critique or de-slop a design, landing page, component or copy, asks "does this look AI-generated?", wants a pre-ship design check, or says "AI 티 나는지 봐줘", "AI슬롭 점검", "디자인 AI 냄새 체크", "촌스러운 AI 디자인 고쳐줘". Also use while designing, to avoid these patterns in the first place.
license: Apache-2.0
---

# anti-ai-slop

A single checklist of 60 signals that make a design look AI-generated, grouped into 8 categories. Use it to check finished work or to steer work in progress. It replaces running several separate "taste" or "anti-slop" skills.

A signal is a heuristic, not a law. One signal alone rarely matters. The pattern matters: several together, or one critical signal, means nobody made a decision. If the user or the brand gave a clear reason for a pattern, note it and do not flag it.

## The 5 strongest signals

Look for these first. Details and how to spot each are in `quick-check.md`.

1. Indigo → violet → blue gradient (hero, buttons, headline text)
2. Centered single-column hero: small badge + big headline + subhead + two buttons
3. Three equal feature cards, each with an icon chip, a title and two lines of text
4. Superlative filler words: "Elevate", "seamless", "unlock", "supercharge"
5. Em-dash overuse and "not just X, but Y" sentences

## Severity

| Level | Meaning | Action |
|---|---|---|
| 🔴 critical | Reads as AI at a glance, or breaks accessibility | Fix before shipping |
| 🟠 high | Strong tell | Fix unless there is a stated reason to keep it |
| 🟡 medium | Weak tell on its own | Judge by context; fix if two or more cluster |

There are 6 critical, 29 high and 25 medium signals.

## Workflow

Pick the depth from what the user asked. If they did not say, start with the quick check and offer the full one.

1. **Look at the real thing.** Accept a URL, screenshot, code, a Figma description or plain copy. If a browser or screenshot tool is available and the work runs locally, render it and look at it. Do not judge a layout from code alone when you can see it.
2. **Quick check (about 5 minutes).** Go through the 5 strongest signals in `quick-check.md`.
3. **Full check (about 15 minutes).** Read `checklist.md` and go through all 8 categories. Only mark a signal as present when you can point to where.
4. **Report** in the format below.
5. **Fix, if asked.** Change the flagged items. Fix 🔴 first, then 🟠. After fixing, re-run the quick check so the fix did not introduce another signal (replacing an indigo gradient with a purple one is not a fix).

## Report format

```
## Verdict
<Clean | Minor tells | Reads as AI | Must fix>  (🔴 n · 🟠 n · 🟡 n)

## Found
| ID | Where | What you see | Severity |
|----|-------|--------------|----------|

## Fix first
1. <the change, concrete: what to replace it with, not just "remove it">
...

## Kept on purpose
<signals present but justified, with the reason>
```

Verdict rule: any 🔴 → "Must fix". No 🔴 but three or more 🟠 → "Reads as AI". One or two 🟠, or only 🟡 → "Minor tells". Nothing → "Clean".

Write the report in the user's language. Keep signal IDs (`COL-1`) as they are so the user can look them up.

## How to fix well

- Replace with a decision, not with the next default. Ask what this product, audience or brand would do that no other product would.
- Prefer removing over restyling. Most signals are decoration with no job; deleting the element is often the fix.
- Use real content: real product screens, real numbers, real names, real photos, or leave the space out.
- Do not swap one tell for a sibling tell (gradient → glow, three cards → bento grid, "Elevate" → "Supercharge").

## Files

- `quick-check.md`: the 5 strongest signals and how to spot them
- `checklist.md`: all 60 signals with IDs, reasons and severity
