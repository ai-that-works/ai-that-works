Hello {firstName},

This week's 🦄 ai that works session was about AI coding for people who don't write code for a living. Vaibhav and Dex watched clips of the streamer XQC building a video game with coding agents, then broke down what he's doing right and what they would change. Dex's opening disclaimer: nobody likes being called a normie, so if you're watching and you're not an engineer, you're in the right place. If you are an engineer, you're probably still in the right place.

The full recording is on [YouTube](https://www.youtube.com/watch?v=Ruyvq86I-AE), and the code is on [GitHub](https://github.com/ai-that-works/ai-that-works/tree/main/2026-12-15-ai-coding-for-normies).

**Use your brain during the iteration loop, not before it.** If you open Claude and type "make me a game," you get the same game everyone else gets. The fix is not to write a perfect spec up front. Ask the model for ten versions of the thing on one page, pick the one you like, then ask for ten more inspired by it. Dex calls this a "design shotgun." Vaibhav does the same with code: he has the model show option one, two and three as sample code he can diff, plus a "neither" choice, then pastes his answers back in all at once.

**Talk to your agent instead of typing.** You can speak far faster than you type, and long, rambly prompts full of vibes ("Christopher Nolan, vampires") give the model plenty to work with. Vaibhav's advice for non-engineers is to use the model's own built-in voice input instead of tools like Whisperflow or Granola. He tested it live in the Codex app and it kept every stutter and filler word. That's a feature, because the model can tell where you're unsure and explain things at the right level. Pair it with screenshots. Dropping an image into the chat is a faster way to say "like this" than hunting for the right technical word.

**You don't need to read a textbook, but you will pick up the vocabulary.** XQC never learned Git, but after an agent kept running into out-of-sync copies of his game, he figured out that version control is how they all share one working copy. Vaibhav compared it to learning pickleball words like "dink" and "kitchen" by playing. Your job is to describe what you want as clearly as you can. The words show up as you go.

**Don't tell the model how to swarm.** XQC kept asking for "swarms" and watched CPU load to decide how many agents to run. Dex's take: tell the agent "you decide how to break up the work and how many agents to use," and if it's doing everything in one thread, nudge it with "some of this can run in parallel." More agents means more communication overhead, the same way ten people on a project lose track of what everyone else is doing. Vaibhav's rule for non-engineers is simpler: keep one main thread and push everything else into background agents, so you can interrupt and re-steer at any moment.

**Ask for small updates, not a big reveal an hour later.** XQC told his agents to keep him posted as they worked. He wants to be in the loop without blocking on every decision. Vaibhav measured his own agent sessions and found about 5.5% of wall time went to sub-agents messaging the parent, so there's a real cost to chattiness. For a non-engineer playing with a game, that trade is worth it.

**Spend your time playing the thing and breaking it.** Vaibhav's biggest suggestion for XQC: keep one persistent latest build of the game running, and split your attention into three jobs. Find what's wrong, tell the agent what to change, and work through a backlog of decisions the model keeps proposing. Make a small review queue (A, B, C, D, E) instead of answering in chat. Dex added a caveat: question fatigue is real, so sometimes it's better to let the model proceed on its recommendation and re-steer a few minutes later. Vaibhav also suggests a glossary of the words you and the model coin for your project, so you stop redefining "uniques" every time.

**If you remember one thing from this session:**

You don't have to be an expert to get great results from coding agents, but you do have to bring taste. Talk to the model by voice, ask for several options instead of one, and spend your attention using what it built and finding what's broken. Today, take whatever you're building, ask your agent for five visual or code options for the next decision, pick one, and ask for five more based on it.

We don't have next week's session locked in yet. Keep an eye on [Luma](https://lu.ma/baml) and we'll announce it as soon as it's set.

If you have questions, reply to this email or hop into [Discord](https://boundaryml.com/discord). We read everything.

Happy coding 🧑‍💻

Vaibhav & Dex
