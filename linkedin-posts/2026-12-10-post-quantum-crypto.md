# LinkedIn post — 2026-12-10

## Top 5 trending tech stories (week of 10 Dec 2026)
1. NSA tells national security systems to "immediately accelerate" the move to post-quantum cryptography (2 Dec) — https://siliconangle.com/2026/12/02/nsa-urges-faster-post-quantum-cryptography-rollouts-amid-ai-advances/
2. Microsoft To Do is being retired on 30 June 2027, with no direct replacement for personal accounts — https://thurrott.com/cloud/344071/microsoft-will-retire-its-to-do-app-on-in-june-2027
3. AI heads to orbit: SpaceX plans fuel-cell-powered data centre at Starbase — https://www.techrepublic.com/article/this-week-in-tech-ai-heads-to-orbit-and-the-nsa-pushes-for-quantum-safe-encryption/
4. Nvidia under scrutiny over suspected chip smuggling by customers — https://www.techmeme.com/?partner=gb
5. Spotify Wrapped 2026 rolls out, with versions for artists and creators — https://www.techmeme.com/?partner=gb

**Picked:** #1, the NSA post-quantum push. It's about inventorying what you depend on and fixing things before they break, which is basically Y2K all over again. That fits Scott's voice really well.

---

## Post

Back in 1999 I worked with a guy called Dave.

Dave's job, for about six months, was basically to find every place a date was stored as two digits. Every database. Every report. Every dodgy little VB6 app someone in accounts had written and then left the company.

Nobody thanked Dave. On 1 January 2000, nothing happened. Which was the whole point.

I've been thinking about Dave this week.

On 2 December the NSA told operators of US national security systems to "immediately accelerate" their move to post-quantum cryptography. It came after some new AI-driven cryptography research got a lot of people nervous.

To be clear, nobody's saying encryption breaks tomorrow. The official line is "not an immediate and widespread threat."

But look at the first thing on their list. It isn't "buy a quantum-safe widget." It's: inventory your cryptographic algorithms and their dependencies.

Find out what you've actually got.

And honestly? That's the hard bit. It always has been.

Somewhere in your stack there's an RSA key that was generated in 2014. It lives in a config file nobody's opened since. It's used by a service that three people understand, and two of them have left.

That's Dave's two-digit year. Just wearing a different hat.

So if you're wondering where to start, you don't need a quantum physicist. Start with a spreadsheet and a bit of curiosity. Where do you encrypt? What signs your tokens? Which libraries do you pull in, and which crypto do they use?

The deadlines feel far off. 2030. 2031. But Y2K felt far off in 1997 too.

The people who prevent problems rarely get a round of applause. Be a Dave anyway.

Has anyone actually started a crypto inventory yet? I'm curious how folks are tackling it.

#PostQuantum #SoftwareEngineering
