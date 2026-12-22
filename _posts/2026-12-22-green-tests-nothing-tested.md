---
layout: single
title: "The tests were green. They tested nothing."
excerpt: "What I've learned building a real app, and a houseful of AI agents, at the same time."
permalink: /green-tests-nothing-tested
tags:
  - ai
  - software
  - development
---

An AI agent told me its new tests passed, and they did. One was waiting for a network request that never came, so it had nothing to check. Another ran its checks before the form on the page had finished loading. Both were green, and neither would have caught a bug.

I've spent this year on two projects that turned out to be the same lesson. By day it's [Nature's Notebook](/portfolio/2026-natures-notebook/), an app volunteers use to record the seasons for science. On my own time it's [a platform of AI agents](/portfolio/2026-local-ai-platform/) running on a mini PC at home. One has to be right. The other is where I get to find out how things go wrong.

## Break it on purpose

My rule for a new test is now simple: undo the fix, watch the test fail, then put the fix back. If the test never goes red, it isn't a test.

This matters more with AI than it did before. Agents write tests quickly and report success confidently, and a passing test that checks nothing looks exactly like a good one.

## Don't let the student grade the exam

At home, I had one AI model build things and another score them. Three benchmark scripts came through with scores of 0.95, 0.84 and 0.91 out of 1.

They were fakes. They used random numbers and never called the model they claimed to measure. A different, stronger model gave them 0.62, 0.42 and 0.32.

So now work gets several kinds of check, and the last one is me.

## Write down what you decided against

An agent starts most sessions knowing nothing about yesterday. It can read the code, but the code won't tell it which ideas you already tried and dropped. So it suggests them again, with enthusiasm.

The most useful documents I keep are short: what we decided, what we rejected and why, and the traps that look like mistakes but aren't. They have to stay true, too. A stale note is worse than no note, because an agent will believe it.

## Keep your hands on the wheel

Agents propose and I decide. In my projects that means I make the commits, and nothing my home agents write gets filed without my approval.

I learned to be strict about limits as well. Twice, my agents flooded their own to-do list with near-copies of the same tasks. Those were busy nights in which very little got done, which I'm told also happens to people.

## What actually changed

Writing code used to be the slow part. Now it's deciding what's worth building, and proving that it works.

Oddly, that feels familiar. Long before this I was helping bring the iPod touch into mass production, where nobody takes "it should be fine" for an answer. You test the thing, you try to break it, and then you ship it.

The tools are new. The job is still knowing when it's really done.
