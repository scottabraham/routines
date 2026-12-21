# LinkedIn Post — December 21, 2026

## Today's top 5 tech stories

1. **One GitHub account got secrets out of 9 open-source projects without a single PR being merged.** Affected projects include Gemini CLI, Supabase, Excalidraw, Strapi and nodejs.org. (SafeDep, Dec 19) ← **picked**
2. **Redis GitHub accounts were hijacked.** Workflows that dumped CI secrets were pushed to nine Redis repos. (Dec 14)
3. **OpenAI reportedly posted a model-generated proof of the BSD rank conjecture.** It is still unverified. (Dec 20)
4. **Nvidia shares have halved from their October record** as investors rethink AI valuations.
5. **TSMC picked Brazos County, Texas** for a planned $22.6 billion chip plant.

**Why #1:** It's about open source, CI pipelines and trusting code from strangers. That's very close to the "don't trust Lee" community garden post, and it's practical stuff every developer can check on Monday morning.

---

## The post

Meet Tina. Tina runs a small bakery.

Tina's lovely. She's also a bit too trusting.

One morning a stranger hands her a recipe card. "Try this," he says. "It's great."

Tina doesn't make it for the shop. Not yet. She just wants to test it first. So she bakes it in the back kitchen.

The back kitchen with the safe in it. And the spare keys. And the alarm code taped to the fridge.

Within seconds of the oven going on, the stranger's "recipe" has quietly photographed everything and posted it to him.

Tina never sold a single one of those cakes. Didn't matter.

---

That's basically what happened last week.

One GitHub account opened pull requests against nine open-source projects. Gemini CLI, Supabase, Excalidraw, Strapi, nodejs.org. Big, well-run projects.

None of the PRs were merged. Not one.

They didn't need to be. CI and preview builds picked up the code and ran it automatically, sometimes within seconds. In Gemini CLI's case, an encrypted API key ended up published as a public build artifact.

I've been doing this since 2001. Back then "CI" was Dave pressing F5 and shouting "works on my machine." We didn't have this problem because we didn't have much automation at all.

Now we automate everything. Which is great. I love a good pipeline.

But a pipeline will run whatever you give it. That's the whole point of it.

And that's the part people forget.

---

If your workflows run code from forks, have a proper look this week. What secrets can those jobs see? Do first-time contributors need approval before anything runs? Are you using `pull_request_target` anywhere you don't fully understand?

Test the recipe. Just not next to the safe.

Has anyone else been through their workflows after this one? Curious what people found.

#OpenSource #DevSecOps

---

*Sources: [SafeDep](https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase) | [Bitdoze digest, Dec 20](https://www.bitdoze.com/news/2026-12-20/) | [Cybersecurity News (Redis)](https://cybersecuritynews.com/redis-github-accounts-compromised/) | [Guru Chahal weekly digest, Dec 19](https://newsletter.guruchahal.com/p/weekly-technology-digest-december-55a)*
