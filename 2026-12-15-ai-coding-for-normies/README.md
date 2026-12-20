# 🦄 ai that works: AI Coding for Normies

> Agentic coding isn't just for senior engineers anymore. This week we walk through how non-engineers, the "normies", can use coding agents to build real software: picking the right tools, writing specs an agent can actually follow, and knowing when to trust (or distrust) the output. We cover the mental models, guardrails, and workflows that make AI coding approachable without needing a CS degree.

[Video](https://www.youtube.com/watch?v=Ruyvq86I-AE)

[![Prompting for Non-Engineers: Build Anything With AI Agents](https://img.youtube.com/vi/Ruyvq86I-AE/0.jpg)](https://www.youtube.com/watch?v=Ruyvq86I-AE)

Links:

- [Session Code](https://github.com/ai-that-works/ai-that-works/tree/main/2026-12-15-ai-coding-for-normies)

## Episode Highlights

## Key Takeaways

- **Use your brain during the iteration loop, not before it.** If you open Claude and type "make me a game," you get the same game everyone else gets. Ask for ten versions on one page, pick your favorite, then ask for ten more inspired by it (Dex's "design shotgun"). Vaibhav has the model show option one, two and three as sample code, plus a "neither" choice, then pastes all his answers back at once.
- **Talk to your agent instead of typing, and add screenshots.** Speaking is faster than typing, and rambly prompts full of vibes give the model plenty to work with. Vaibhav recommends the model's own built-in voice input over Whisperflow or Granola, because in the Codex app it kept every stutter and filler word, which lets the model tell where you're unsure.
- **You don't need a textbook, but you will pick up the vocabulary.** XQC never learned Git, but after his agents kept ending up with out-of-sync copies of the game, he figured out that version control is how they share one working copy. Like learning "dink" and "kitchen" in pickleball, the words show up as you go.
- **Don't tell the model how to swarm.** Say "you decide how to break up the work and how many agents to use," and nudge with "some of this can run in parallel" if it stays in one thread. More agents means more communication overhead. Vaibhav's rule for non-engineers: keep one main thread and push everything else into background agents so you can interrupt and re-steer.
- **Ask for small updates, and spend your time playing the thing.** Agents that report progress keep you in the loop without blocking every decision, though Vaibhav measured about 5.5% of his wall time going to sub-agent messages. Keep one persistent latest build running and split your attention: find what's broken, tell the agent what to change, and work through a review queue of decisions.
- **Keep a glossary of the words you and the model coin.** If the model invents "uniques" or "hubla," use that word consistently from then on instead of redefining it every time. A small on-screen glossary widget for your project reinforces the vocabulary for you and the model.

## Resources

- [Session Recording](https://www.youtube.com/watch?v=Ruyvq86I-AE)
- [Discord Community](https://boundaryml.com/discord)
- Sign up for the next session on [Luma](https://lu.ma/baml)

## Whiteboards
