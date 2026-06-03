---
title: "Building Clean Feed"
description: "My first real side project — ten days of building, a month of actually using it, and what I learned along the way."
date: 2026-06-01
tags: ["projects", "engineering"]
---

At some point last January, I got tired enough to do something about it.

The problem was the feed. I spend a decent amount of time on X and YouTube, and both had started feeling the same way: the algorithm was doing too much. Short-form videos injected between posts I actually wanted to see. Trending topics I had no connection to. Accounts I never chose, surfaced because I once clicked something adjacent. The incentive structure for these platforms is transparent—engagement, time on site—and they've gotten very good at optimizing for it. What they haven't optimized for is you.

What I wanted was simple: just the posts, in chronological order, from the people I actually follow. Nothing else.

The obvious solution was to stop scrolling. The more interesting solution was to build something.

I had never touched frontend before. My background is in data and ML, where the output is a model or a number, not a page someone looks at and clicks on. I had a vague memory of HTML from years ago, knew JavaScript existed, and that was about it. Whatever I built was going to be a learning project whether I framed it that way or not.

The first version came together on a single afternoon in late January. Embarrassingly simple: a Node.js script that scraped public tweet data through Nitter, an open-source Twitter front-end, and rendered the results as a plain HTML page. It worked for about two hours before I realized Nitter was too unreliable to build on. By the end of that same day, I had pivoted to the Twitter API v2 directly. That single decision introduced me to two things that would shape almost everything that followed: API keys, and API costs.

Once I understood that every request to fetch tweets had a real dollar figure attached to it, a lot of design choices became obvious. Client-side caching so the same posts weren't re-fetched on every refresh. A cost-aware third-party service (twitterapi.io) that was cheaper than the official API for my use case. A 24-hour time window instead of fetching everything. Constraints have a way of producing cleaner design.

What I didn't anticipate was how quickly the next ten days turned into a genuine sprint. Once the core thing worked, there was always one more obviously useful thing to add. A streaming API so the feed loaded accounts one at a time instead of making you wait for all of them. IndexedDB storage so posts persisted between sessions without hitting the API. A visible "read line" separating new posts from already-seen ones. Pull-to-refresh. Swipe-up gestures. YouTube support via RSS. Self-thread grouping so consecutive tweets from the same person collapsed into one item. An app logo and header. Inline video playback.

The scope crept, but in a direction that felt earned rather than arbitrary. Each addition came directly from using the thing and finding it slightly annoying.

That feedback loop turned out to be the most interesting part of the whole experience. When you build something you actually use, the cycle between "I just shipped this" and "I can already see what's wrong with it" compresses to hours. No product manager, no sprint planning, no user research—just an honest reaction to whether the thing in your hand is annoying or not. It's a surprisingly fast way to converge on something decent.

I used Clean Feed for about a month. It did what I wanted: a quiet, chronological list of posts from Karpathy, Naval, 3Blue1Brown, Wait But Why, and a few others—no recommendations, no injected videos, no trending tabs. Just the signal I had explicitly chosen.

I stopped using it when X rolled out an updated Following timeline that, for the first time in a while, actually delivered a clean chronological feed without the noise. Once the platform fixed the thing I had built a workaround for, the workaround became redundant. That's a fine outcome. You build the solution that exists in the gap, and when the gap closes, you move on.

Clean Feed didn't change my life. It was a small tool that solved a small, personal problem. But it was the first side project I ever took from idea to deployment to genuine daily use—and that turned out to matter more than what the tool actually did. Most side projects die somewhere between the first working prototype and the second week of your own disinterest. This one survived long enough to teach me something real: about APIs, about how browsers store data, about serverless functions, about what a single-page app actually looks like without a framework holding your hand.

None of that is deep expertise. But it's the kind of understanding you only get by shipping something that you actually depend on.

If you've been sitting on an idea for something small and personal, and the thing stopping you is that you've never built for the front end before: the distance between "I don't know how to do this" and "this is working on my phone" is shorter than it looks. It took me about ten days.
