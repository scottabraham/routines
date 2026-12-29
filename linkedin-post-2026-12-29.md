# LinkedIn Post: 29 December 2026

```
Picture a village tool shed.

Everyone shares. Bob leaves his ladder. Tina leaves her good drill. You pop in, borrow what you need, and get on with your day.

Now, most of us have learned to be a bit careful about who we borrow from. We check the ladder. We definitely check anything Lee has dropped off.

But who checks the shed?

Basically, that's what happened to Ansible Galaxy, the public registry where people share Ansible automation content.

A security firm called Lava says someone broke into the registry itself on 7 December. Not one dodgy package. The shed. Lava says it spotted the break-in on 26 December, which is nearly three weeks later.

The site has been taken offline while the team investigates.

There is some good news. StepSecurity went through 1,026 collection versions published in that window and found no malicious changes. They're also clear that it isn't an all-clear, and the root cause hasn't been published yet.

If you use Galaxy, it's worth a few minutes today:

1. Find out what your pipelines have pulled from it since 7 December.
2. If you ever signed in with GitHub, revoke that access and rotate your publishing tokens.
3. Hang on to the copies you already have until we know more.

I've been doing this for 25 years. I remember when your dependencies arrived on a CD-ROM and you knew exactly what was in the box, because you were holding it.

I wouldn't go back. Sharing code is one of the best things about this job.

But we spend a lot of time asking "do I trust this package?" and not quite as much asking "do I trust the place it came from?"

And spare a thought for the folks fixing this between Christmas and New Year. Somebody's turkey sandwich went uneaten.

Pin your versions. Keep your own copies. Know what you borrowed.

And still don't trust Lee.

#OpenSource #DevOps
```

## Why this one

It's about dependencies and trust, which is close to Scott's day job and to his community garden analogy.

## The five stories considered

1. **Ansible Galaxy registry breach (chosen)**: [StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure), [Lava Security](https://lava.security/blog/ansible-galaxy-compromise)
2. **US chip export bill to become law without Trump's signature**: [NBC News](https://www.nbcnews.com/politics/white-house/trump-wont-sign-ai-chip-export-bill-unanimously-passed-cong-rcna616142)
3. **Mistral warns Vibe users of possible code exposure**: [IT-Connect](https://www.it-connect.tech/mistral-ai-cyberattack-may-have-exposed-vibe-users-code-and-secrets/)
4. **Waymo gets Pennsylvania's first driverless approval**: [PhillyVoice](https://www.phillyvoice.com/penndot-gives-waymo-approval-driverless-operations-philly/)
5. **Cloudflare's $8.6bn+ compute deal with an unnamed AI company** (announced 14 December): [Cloudflare](https://cloudflare.net/news/news-details/2026/Cloudflare-Announces-8-6-Billion-Agreement-with-Leading-AI-Company/default.aspx)

## Check before posting

- The story is moving. Check whether Galaxy is back online and whether Red Hat has published a root cause.
- Facts came from search summaries of these pages. The original articles could not be opened from this session.
