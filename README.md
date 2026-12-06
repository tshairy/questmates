<p align="center"><img src="assets/questy-and-mate.svg" width="420" alt="Questy, a glossy blue bean-shaped mascot, standing beside a green sprout-headed mate"></p>

# QuestMates

**Goals hit different with your people.**

QuestMates is a streak-based accountability app: commit to a habit you want to make or break, invite a mate, and check in every day together. I designed and shipped it through prompt engineering in Lovable, with Claude as my planning and prompt-writing partner.

**[Try the live app](https://quest-mate-buddy.lovable.app/)** · [Case study on my portfolio](https://byshai.squarespace.com/projects/questmates)

> This repository is the product case study: the problem, decisions, prompts and design system. The application code lives in a private Lovable-synced repository.

## The problem

I'm good at setting goals and bad at keeping them alone. What finally worked was a friend and me holding each other accountable for eating clean, whole foods over Discord. Knowing someone was waiting on my update changed how I showed up. Most habit apps leave you alone with a checklist; QuestMates puts a real person on the other side of every goal.

## How it works

1. **Commit** to a quest of at least 7 days, framed as **making a habit** (daily push-ups) or **breaking one** (no phone after 11 PM). Both get equal weight, their own colour and their own wording ("days free" instead of "days done").
2. **Plan rest without losing the streak.** A calendar lets you mark pause days (up to 2 per 7 days). A paused day doesn't count and doesn't reset the streak; the quest just ends a day later, and your mate is notified.
3. **Invite a mate** with a share link. They can try the demo without an account.
4. **Check in daily, together.** Streaks, points and badges make progress feel like a quest.

## Version 2: a cast of its own

Version 1 looked like every AI-generated app: stock gradients and emojis everywhere. Version 2 replaced that with an identity:

- **Questy**, a glossy jelly-bean mascot drawn as layered SVG, with moods driven by your streak: sleepy at zero, waving at 1-6 days, hyped at 7+, wearing a crown at 30+, nervous when a check-in is at risk late in the day, celebrating after a check-in, and resting on pause days.
- **A sprout-headed mate** with its own features (closed happy eyes, leaf sprout, peach cheeks), so two people read as two characters.
- **"Talk to Questy"**: type "I skipped my walk" or "motivate me" and Questy answers in one or two playful, never-judgy sentences, with a mood animation and a synthesized sound to match.
- **No emojis in the UI.** One consistent line-icon set and a real logo mark derived from Questy's head.
- **Dark editorial theme:** `#0E0F14` background, Chivo for headlines, Work Sans for labels, Geist for body, sky `#7CC4FF`, sage `#9FD3B4`, blush `#FF9FB2`, amber `#FFB547`.

<p><img src="assets/logo-mark.svg" width="48" alt="QuestMates logo mark"></p>

## Prompt engineering, in practice

Every screen was a loop: **plan with Claude → write a precise prompt → build in Lovable → test → refine**. A few lessons that made the prompts work:

- **Describe constraints, not vibes.** "Arms must be the same short stubby length as the resting arm; never stretch an arm to reach" fixed what "make the high-five look natural" could not.
- **Name the data rules explicitly.** Pause days only worked once the prompt spelled out how they affect the streak, the end date and the mood logic everywhere.
- **Ask for fallbacks.** The AI chat ships with canned replies per mood in case the model call fails.
- **Know when to cut a feature.** After three rounds the high-five animation still looked wrong, so the mascots now simply stand side by side.

## Roadmap

AI-generated quests, richer streak rewards, and a freemium **QuestMates Plus** tier.

---

[Tasnim Shairy](https://github.com/tshairy) · Lovable · React · Prompt engineering · Product design
