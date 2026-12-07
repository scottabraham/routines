# LinkedIn post – 2026-12-07
Source: NSA "Immediate Actions to Push Toward Post-Quantum" advisory (2 Dec 2026)
- https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html
- https://www.eweek.com/news/nsa-post-quantum-cryptography-migration/

---

Meet Tina. Tina keeps her diary locked in a drawer.

Her little brother Bob can't open it. So Bob does the sensible thing. He takes the whole drawer and puts it in the shed.

He doesn't need the key today. He just needs to wait until he's big enough to find one.

That's basically what security folks call "harvest now, decrypt later". Grab the encrypted data now. Crack it when the tools catch up.

This week the NSA told US national security systems to speed up their move to post-quantum encryption. Not next year. Now. It came out alongside AI labs reporting new findings about the maths behind some of this cryptography.

To be fair, nobody's saying encryption breaks overnight. The experts are pretty clear on that.

But here's the thing. From January 2027, new kit for those systems has to support the new standards. And the full switch-over runs to 2031.

That's a long tail. I've seen how long these things take.

I spent a chunk of 1999 checking two-digit years in code nobody wanted to own. The Millennium Bug didn't bite because people did the boring work early. Quietly. Without a round of applause.

This feels like that. Just with better tooling and fewer CRT monitors.

So if you've got crypto libraries buried deep in a codebase, now's a good time to find out where they are. Make sure you can swap them out without a rewrite. And yes — write tests around it first. Future you will be grateful.

And maybe check the shed. Bob's been busy.

Has anyone started looking at post-quantum in their own stack yet? Curious how far along people are.

#Security #SoftwareEngineering
