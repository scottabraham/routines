# LinkedIn post — 2026-11-30

**Source story:** Anthropic's account of how the Claude Code team reviews code: risk tiers and approval caps (InfoQ, Nov 2026) — https://infoq.com/news/2026/11/claude-code-review

---

Back in 2003 I worked somewhere with a rule. Every change needed two sign-offs. Every single one.

A typo in a tooltip? Two sign-offs.

So Tina would fix the typo. Then she'd wait for Bob. Bob was "in a meeting." Bob was always in a meeting. Then she'd wait for Dave, who approved everything without reading it. Honestly, Dave would have approved a picture of a cat.

Three days for a tooltip.

Meanwhile the scary stuff, the payment code, the database migrations, got exactly the same treatment. Two sign-offs. One from Dave.

I was reminded of all this reading how Anthropic's Claude Code team now handles reviews. Basically, they've tiered it by risk.

Docs changes, or stuff behind a feature flag? No human approval needed. Medium risk? One person. High risk? Two.

Automated bug and security reviews run first, and their findings have to be dealt with before anything merges. Then they track the boring-but-important stuff. Reverts. Incidents. Time spent waiting.

And apparently most PRs go out with at most one human involved, with no rise in reverts.

Now, I'm a TDD person. I'll always say the tests are your first reviewer. But this is the bit that gets me.

The process isn't about how many people look at a change. It's about where human attention actually matters.

Tina didn't need two people to check her tooltip. She needed one good person on the payment code.

Review was never meant to be a ritual. It's meant to be a safety net, and you put the net where people might fall.

How does your team decide what gets a second pair of eyes? Any old-timers still recovering from a Dave?

#CodeReview #SoftwareEngineering
