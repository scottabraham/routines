# LinkedIn Post: 25 December 2026

```
Bob runs a small workshop at the bottom of his garden.

It's just for him, so he never bothered with a lock. Who's going to break into a shed?

Then one day he props the door open so a mate can pop in and see what he's working on. And he forgets to close it.

You remember Lee? Lee noticed.

Lee didn't touch the half-finished bookcase. He went straight for the keys hanging on the wall. House, car, office.

That's basically what's happening with Vite right now.

There's a critical bug in the dev server (CVE-2026-140097). If yours is exposed to the network, an attacker can run code on it. No login needed.

And they're not after your code. They're after your keys. Claude Code and Codex logins, cloud credentials, SSH keys, .env files.

I've been writing code since 2001. Back then, a dev machine mostly just had code on it. Now it holds the keys to pretty much everything.

The fix has been out since November. So update Vite, and check whether you've got the host setting switched on. If your dev server was exposed, change your keys too. Patching shuts the door, but it doesn't get them back from Lee.

We've always locked the front door to production. The shed needs a lock as well.
```

## Before posting

- Fixed versions: 6.4.6, 7.3.8, 8.1.7, 8.2.5 and 8.3.7. Some reports say the 8.2 fix on npm is 8.2.6, and no fix is listed for Vite 4 or 5.
- Facts come from search summaries of the articles below. The full pages were blocked by this environment's network settings.

Sources: [Censys](https://censys.com/advisory/cve-2026-140097/) | [Help Net Security](https://helpnetsecurity.com/2026/12/15/cve-2026-140097-vite-dev-server-vulnerability-exploited) | [CSO](https://csoonline.com/article/4260355/hackers-exploit-vite-flaw-to-steal-claude-code-codex-and-antigravity-credentials.html) | [StepSecurity](https://www.stepsecurity.io/blog/vite-cve-2026-140097-dev-server-rce)

## Top 5 considered

1. **Vite flaw used to steal AI coding logins (picked)**: closest to Scott's React and TypeScript work, and practical for his network
2. [TypeScript 7.1 ships with its new API](https://visualstudiomagazine.com/articles/2026/12/23/typescript-7-1-ships-with-the-api-that-7-0-left-out.aspx)
3. [METR test: Anthropic's monitors stopped about 15% of simulated rogue agent launches](https://aiweekly.co/ai-news-today/edition/2026-12-24)
4. [Congress passes chip export control legislation](https://www.techmeme.com/river)
5. [Dutch court orders Meta to stop selling its smart glasses in the Netherlands](https://specterworks.substack.com/p/the-morning-brief-2026-12-24)
