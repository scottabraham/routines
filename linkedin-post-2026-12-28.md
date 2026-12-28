# LinkedIn Post: 28 December 2026

**Chosen story:** Critical JSON.parse flaw in Node.js 26 (CVE-2026-143945)

```
Every office has a Bob on the front desk.

Bob opens the post. He's done it for years. Never complains, never makes a fuss. Basically, nobody even thinks about Bob.

Then one day Lee sends in a very oddly folded letter. Bob opens it, and the whole building falls over.

That's more or less what just happened with Node.js 26.

The Bob in this story is JSON.parse. A critical bug was found in how it handles certain malformed input. Send it the wrong JSON and you can crash the process. Under specific conditions, you can even run code on the server.

And wrapping it in a try/catch won't save you. By the time the error is thrown, the memory is already corrupted.

The fix is in 26.15.1. If you're on an older version of 26, upgrade, then restart your running processes. That's the part people forget. Node 22 and 24 are reported as not affected.

I've been writing code for 25 years, and I still find this one humbling. We spend quite a lot of time worrying about the new, clever stuff. We rarely look twice at the one line we've all typed a thousand times.

So be nice to Bob. Keep him patched.

And keep an eye on Lee.

#NodeJS #JavaScript
```

**Sources:** [The Hacker News](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html) | [Mend](https://www.mend.io/blog/nodejs-cve-2026-143945-json-parse-rce/) | [HeroDevs](https://www.herodevs.com/blog-posts/cve-2026-143945-node-js-26-json-parse-rce-not-affected-24-22-20) | [Tanium](https://www.tanium.com/blog/nodejs-cve-2026-143945-json-parse-flaw)

Checked through search summaries of these reports. The full articles and the nodejs.org advisory were not opened.

## The five stories considered

1. [Trump will let the China AI chip export bill become law without signing it](https://www.usnews.com/news/politics/articles/2026-12-27/trump-says-he-will-let-export-control-bill-become-law-without-his-signature) (27 Dec)
2. **[Critical Node.js 26 JSON.parse flaw](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html) (17 Dec), chosen**
3. [TypeScript 7.1 released with content mappers and faster checks](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/) (17 Dec)
4. [npm to end direct publishing with bypass-2FA tokens on 28 February 2027](https://www.technology.org/2026/12/15/npm-bypass-2fa-tokens-direct-publishing-deadline-february-28-2027/) (14 Dec)
5. [DeepSeek trained V4.1-Flash on both Nvidia and Huawei chips](https://thenextweb.com/news/deepseek-huawei-nvidia-chips-v4-1-flash-1214) (14 Dec)
