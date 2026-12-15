# 🦄 ai that works: Property Testing and Formal Verification for UIs

> We've gone deep many times on back pressure and how to give great feedback to your agents. For UIs, though, things get a little trickier. Oskar Wickstrom from Antithesis walks through designing the OSS project Bombadil, a formal verification / property testing system for UIs and front ends, an area which is widely regarded as impossible or impractical for formal verification.

[Video](https://www.youtube.com/watch?v=u5QP7pgu1QY)

[![100x Faster UI Testing? Property-Based Testing with Bombadil (Antithesis)](https://img.youtube.com/vi/u5QP7pgu1QY/0.jpg)](https://www.youtube.com/watch?v=u5QP7pgu1QY)

Links:

- [Session Code](https://github.com/ai-that-works/ai-that-works/tree/main/2026-12-08-property-testing-formal-verification-for-uis)

## Episode Highlights

## Key Takeaways

- **Example-based UI tests only cover what you thought of.** A Playwright script that clicks the first three Hacker News posts is a fine happy-path check, but it is tied to CSS selectors and will never find the user who double-clicks checkout while a request is in flight. Keep it for "can customers still pay us?" and use something else for the huge space of sequences nobody wrote down.
- **A property is a rule you state once, and the framework generates the cases.** The classic example is the round trip: for any `foo`, `deserialize(serialize(foo))` should equal `foo`. When a case fails, the tool shrinks it to the smallest reproduction. Fuzzing is the same idea with one property, "doesn't crash."
- **Bombadil runs a loop with no LLM in it.** It extracts state from the page, checks your properties, picks an action like a click or scroll, waits for the next state, and repeats. With no spec at all it already flags HTTP 4xx/5xx responses, uncaught JavaScript exceptions and console errors.
- **You write the rules in TypeScript using temporal logic.** Extractors read state from the page and properties say things like "after I click Save, a loading spinner eventually appears." One custom extractor hunted for stray `[object Object]` text, and when a property fails `inspect` lets you scrub a timeline to the red mark.
- **Random is surprisingly effective, but you can steer it.** Action generators take weights, so filling out a form can be ten times more likely than clicking the Discord link. Oskar is also working on a model that learns from past runs and rewards actions that reach new URLs or state.
- **Speed is the feature.** Bombadil started at about one action per second and is far faster now. If your verification loop is slow, your software factory waits instead of generating code, and an agent that thinks before every click can't explore nearly as much of your app per minute.

## Resources

- [Session Recording](https://www.youtube.com/watch?v=u5QP7pgu1QY)
- [Discord Community](https://boundaryml.com/discord)
- Sign up for the next session on [Luma](https://lu.ma/baml)

## Whiteboards
