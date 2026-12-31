---
title: "Do post-AI humans dream of LLM sheep?"
date: 2026-12-31
slug: post-ai-humans-llm-sheep
status: published
---

I've been having a bunch of incoherent thoughts around LLMs in my line of work (software engineering) and the inability to make them coherent has been eating at my soul. Inwardly, I think I am just in a suspended burnout that won't fully resolve one way or another.

I've been fairly lucky in that I started my software career before the AI times. I come from a non-CS background so even the fact that I get to work and make money as a software engineer is, I guess, cool. This happened because of two reasons: One, I used to tinker a lot on the side even when my primary 9to5 was writing prose for blogs in an attempt to lure traffic towards the SaaS products I was working for. But more importantly, Two, every SWE job I've had was an opportunity to learn things on the job, apply the learnings, test, fail, learn, ad infinitum.

Two hasnt changed per se. But the stuff I learnt was close to the metal so to speak. I wrote code to get the product to do things, and in that process discovered all the various ways people think about software (as a way to solve real and perceived problems). Folks like me did not just learn the nuances of a programming language (or the lack of it), but other big words too. Like abstraction, architecture, maintainability and so on. When something did not work as expected -- despite the code saying it should -- it was a good _learning_ lesson when you found out the "why". In an agentic world, you _could_ potentially learn, yes, but it's not the default. You would learn nothing if either the AI fixed it on its own or if you instructed it to "just fix it" without consciously choosing to have the AI explain the why, the what and the how. And today, with abundant intelligence (till the misanthropes and closed-AI folks decide to pull the rug), there's a constant din of _when_ (as in, "when will this be deployed?") that makes very little time for the whats, whys, and hows.

--

SWE draws its lineage from math and mathematicians are fond of finding general solutions. There's a beauty to levelling up the abstraction (often to the point of obscurity, but I digress). This is true of software engineers as well. When agentic AI grew up and made writing code obsolete, our abstraction levers turned to workflow management (_software factories_, but that's such a pathetic term) -- ie, how do you go from a Jira/Linear ticket to a testable preview deployment with zero human intervention but maximum verifiability? Skills? Scripts? ICM? Formal verification?

Of course, all of this is _also_ built with the help of (or completely by) LLMs. I was having one of those days but I dislike it when the scriptable parts of it are written in Javascript or Python with lots of untyped (or weakly-typed) imperative nonsense. So I ended up ideating, with AI of course, on how these kinds of workflow management problems are approached in declarative, well-typed, inspectable way. That chat led me to discovering (or was it rediscovering?) Haskell Arrows. The condensed version of that story is that you get to write a program that describes the workflow and guarantees the invariants and types and you wouldnt have to _run_ the program to ascertain or validate those guarantees.

Selling a team on ML-like approaches to domain modelling, runtime safety guarantees and "make impossible states impossible" was hard enough. Now, it's almost impossible. In a token-subsidy world where writing and rewriting code has become cheap, who cares if the script is declarative, well-typed, safe etc because all of those ideas were (largely) to make code human-readable and prevent impossible states -- and almost no one reads the code now!

We can now make architectural bets before lunch, and if it fails over the middle of the week, have a new one in place by Friday. Oh, you were on a vacation? Spin up your agent to know what the new arch looks like.

--

Software used to be a commodity to crank out in large organizations. Smaller organizations, startups specifically, did not have the luxury of enough people to work on the factory floor or the luxury of several layers of bureaucracy between the user and the engineer. _Craft_ really meant something in these smaller orgs and had a direct impact on the long-term success of the org[^1]. With AI writing not just code but entire software on its own from a single prompt, commoditization is now possible everywhere. And we're living through it. We'll see more and more of software feeling less and less well-crafted. It wont be as bad as an Indian bank's website experience but it has all the potential now to get there in a few short cycles of iteration. The hobbyist programs, however, will look so well done because the hobbyist really did spend a lot of time ironing out every little wrinkle. I mean, there's a difference between the (software) factory worker and an artisan (even when they're both the same human).

That's one thing I've been trying to do all month long: to find analogies that can help sense-make of this new world.

When I was young, the front door to our house was being hollowed out by termites, so my father sought a carpenter to make a new door. The plain door was ready but the carpenter had planned to carve a beautiful design on the door. As I watched him work, I witnessed for the first time in my life what passion towards your craft meant. The carpenter was in a flow-state all throughout. He obsessed over every little corner, every little curvature, every small cut. He would measure fifteen times before making a cut. He was one with the door at some point.

These days, I think to myself, _What if that man had a box that could do all of this, and he only had to talk to the box?_

Would he rejoice now that he could just express his ideas and have a box execute them to near-perfection? Despite the iteration and occasional, frustrating things the box did, would he like it? Or would he lament that he did not get to feel the cut or craft the design by hand (and tools)? What about _fixing_ an existing door or something instead of rebuilding a new one from scratch? Would he miss the ability to troubleshoot and learn something about another door and employ a better judgement about what needed to be done than the box? Or would he not care because the box, whatever it did, fixed the issue for now and he got paid?

I think it's a shitty analogy. But one small anecdotally-verified solace is that the same person can find the box helpful and deceitful, useless and utilitarian, and other polar pairs you can think of. In true software-engineering fashion, _it depends_. It depends on what I'm working on, on how much hands-on-ness I want to feel about something, on how much rigour and depth I want to learn (on the job) and so on.

--

I've grown more productive in these few weeks if productivity was a mere measure of how many tickets were worked on and how many features were built. But I often end the day feeling not one bit content. I miss the satisfaction one derives out of employing ones experience, expertise, wisdom and occasional smartness in finding out the root-cause of a bug, or crafting an elegant solution, and retiring at the end of the day with that feeling. I think it's because that exercise was nourishment to the soul, and everything else to the intellect. It meant we used our faculties to a fruitful result. I bet Yegges of our times feel good. But dictating shit into a textbox and claiming "I wrote this", especially in such advanced stages of model reasoning, feels so vainglorious. It's so much less precise, succinct, elegant or crafty as coming up with a nice little function.

Which is perhaps why I will [still be as close to the metal as possible](/will-read-code).

[^1]: The business folks will come at me for this. There is not enough study to back up the claim that _craft_ has a direct connection to the long-term success of an org. But the industry has enough studies to prove that technical debt and bad architecture can bring down a product.
