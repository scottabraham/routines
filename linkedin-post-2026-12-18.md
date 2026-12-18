# LinkedIn Post — December 18, 2026

Meet Tina. Tina runs the front desk at a very nice office building.

Nobody gets past Tina. Badge, ID, name on the list. She's brilliant.

Then one day someone works out they can walk up, say "I've forgotten my badge," and Tina just... prints them a new one. For any name they like. Including the CEO.

That's basically what another critical Keycloak bug looks like this week. A reported account takeover flaw (CVSS 9.6) where someone could log in as any local user, realm admins included. No password. No MFA.

It's not the first one this year either. Back in August there was the reset-credentials bypass, CVE-2026-18963. Same idea. Different door.

I've been doing this since 2001. Back then "auth" was a hand-rolled login form, a users table and, if you were lucky, an MD5 hash. We thought we were clever.

We weren't.

So handing identity off to something like Keycloak is absolutely the right call. Please don't roll your own auth. Seriously.

But here's the part people forget. Handing it off isn't the same as forgetting about it.

Your identity provider is the front desk for everything you've built. If it's a version behind, so is every app sitting behind it.

So a few boring, unglamorous things:

Know which version you're running. Today, not "roughly".
Subscribe to the security advisories. Actually read them.
Have a way to patch quickly that doesn't need a three-week change board.
And write tests for the unhappy paths. The forgotten-password flow. The expired token. The "I'm definitely the admin, honest" request.

Tina's not the problem. Tina just needs someone checking her process now and then.

How quickly could your team patch your identity provider if it came to it? Hours? Days? Honestly curious.

#Security #SoftwareEngineering

---

*Note before posting: the December CVSS 9.6 Keycloak bug came from a daily tech digest and I couldn't confirm it against a primary source. Check the [Keycloak security advisories](https://github.com/keycloak/keycloak/security/advisories) first. If it doesn't hold up, change that paragraph to point at the August CVE-2026-18963 instead.*

*Sources: [The Neuron — Dec 18 digest](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-18-2026/) | [Dev News Digest — Dec 18](https://dev.to/magnus_ferm/dev-news-digest-18-dec-2026-0600-5fj2) | [The Hacker News — Keycloak password reset flaw (Aug)](https://thehackernews.com/2026/08/critical-keycloak-password-reset-flaw.html) | [Wiz — CVE-2026-18963](https://www.wiz.io/vulnerability-database/cve/cve-2026-18963)*

## Today's top 5 tech stories (Dec 18, 2026)

1. **Chip stocks surge.** The Philadelphia Semiconductor Index rose 15.2% over two sessions, its biggest two-day gain since 2002. ([The CODEW](https://www.thecodew.com/2026/12/daily-news-coverage-december-18-2026.html))
2. **Chinese giants pull back on memory orders.** Alibaba, ByteDance and Tencent are reportedly trying to cut their memory-chip commitments with Samsung and SK Hynix. ([Newsquawk](https://newsquawk.com/headlines/newsquawk-daily-european-equity-opening-news---18th-december-2026))
3. **Megaspeed blacklisting row.** Senators pressed Lutnick on delays in blacklisting Megaspeed, a firm accused of diverting Nvidia AI chips. ([Dev.to AI News](https://dev.to/trillioniar_s_14a3c313e14/ai-news-today-dec-18-the-keys-are-held-by-someone-else-3a79))
4. **Meta's Muse Realtime Voice.** Meta's speech-to-speech model is now in its API, with more than 200 voices. ([The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-18-2026/))
5. **Keycloak account takeover bug.** A reported CVSS 9.6 flaw. **Picked for the post.** ([Dev News Digest](https://dev.to/magnus_ferm/dev-news-digest-18-dec-2026-0600-5fj2))
