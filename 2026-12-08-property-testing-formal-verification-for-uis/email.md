Hello {firstName},

This week's 🦄 ai that works session was about property testing for UIs. Oskar Wickström from Antithesis joined us to walk through Bombadil, an open source tool that clicks around your app at random and checks that the things you care about stay true. Dex's reaction after first pointing it at his own app: "completely different to anything I had ever used before."

The full recording is on [YouTube](https://www.youtube.com/watch?v=u5QP7pgu1QY), and the code is on [GitHub](https://github.com/ai-that-works/ai-that-works/tree/main/2026-12-08-property-testing-formal-verification-for-uis).

**Example-based UI tests only cover what you thought of.** A Playwright script that logs in, clicks the first three Hacker News posts and prints them is a fine happy-path check. It is also glued to CSS selectors, so it breaks when the markup changes, and it will never find the user who double-clicks checkout while a request is in flight. Keep those tests for "can customers still pay us?" and use something else for the huge space of sequences nobody wrote down.

**A property is a rule you state once, and the framework generates the cases.** Oskar's starter example is the round trip: for any value, `deserialize(serialize(foo))` should equal `foo`. You don't hand-write a `foo`, you say "any foo" and let the tool try thousands. When it finds a failure it shrinks the input to the smallest reproduction. A money-transfer property will find the floating point bug in your balances before a customer does. Fuzzing is the same idea with one property: "doesn't crash."

**Bombadil runs a loop with no LLM in it.** Extract the current state from the page, check your properties against it, pick an action (click, type, scroll) from the available ones, wait for the next state, repeat. Out of the box, with no spec at all, it flags things like HTTP 4xx/5xx responses, uncaught JavaScript exceptions and console errors. Point it at your staging URL today and see what it finds.

**You write the rules in TypeScript, using temporal logic.** Extractors read state from the page, and properties say things like "if I click Save, a loading spinner eventually appears." Dex had Claude write a spec with custom checks, including one that hunts for stray `[object Object]` text leaking into the page. When a property fails you get a violation, and `inspect` lets you scrub a timeline to the red mark and see exactly what happened.

**Random is surprisingly effective, but you can steer it.** Action generators take weights, so "fill out the form" can be ten times more likely than "click the Discord link" (which Bombadil loved clicking in the demo). You can also guard actions so that once you're on a form it only fills fields and submits. Oskar is working on a model that learns from past runs and rewards actions that reach new URLs or new state, which fixes the "stuck refilling the same form forever" problem.

**Speed is the feature.** Bombadil started at roughly one action per second and has been pushed way up since. Dex's framing: if your verification loop is slow, your software factory spends its time waiting instead of generating code. An agent loop that thinks before every click can't explore anywhere near as much of your app per minute.

**If you remember one thing from this session:**

Stop trying to enumerate every way a user can break your UI. Write down three things that must always be true (no console errors, no `[object Object]` on screen, every click on "Save" shows a spinner) and let a fast, dumb random walker hunt for the counterexamples. Today, run Bombadil against your dev server with the default spec and read the first violation it reports.

We don't have next week's session locked in yet. Keep an eye on [Luma](https://lu.ma/baml) and we'll announce it as soon as it's set.

If you have questions, reply to this email or hop into [Discord](https://boundaryml.com/discord). We read everything.

Happy coding 🧑‍💻

Vaibhav & Dex
