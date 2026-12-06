Hello {firstName},

This week's 🦄 ai that works session was about agentic backpressure at scale, and we got there through a spicy question: can you rewrite your whole codebase every quarter? Avery from the BAML team joined us to show how they keep agent-written code maintainable without reading every line.

The full recording is on [YouTube](https://www.youtube.com/watch?v=pg9lbGDUZUs), and the code is on [GitHub](https://github.com/ai-that-works/ai-that-works/tree/main/2026-12-01-agentic-backpressure-at-scale).

**Turn "this code feels better" into a number the agent can read.** Avery showed two chess engines that both pass every test. One stores the board as an array of strings and passes booleans around. The other uses real types. Everyone prefers the second one, but on its own the first looks fine in a code review. Cognitive complexity, cyclomatic complexity and nesting depth put numbers on that gut feeling, so the agent can check its own work instead of pinging you to say "this sucks, try again."

**Ship the metric as a tool, then tell the agent about it.** BAML now has a `baml code quality` command with per-function output and JSON for agents. Pointing a model at it dropped the worst cognitive score in a ported codebase from 7 to 3. One catch from the demo: the agent called the tool 7 times when the skill mentioned it and 0 times when it didn't. Agents don't discover tools on their own, so add a line to your skill like "check code quality as you go."

**Rewrites work when you port file by file.** Vaibhav's rule, borrowed from Jared's Bun tweets: do one-to-one ports, don't change the file architecture, and skim the code while the agent works. He ported BAML's Rust compiler to BAML this way. The ported code was as ugly as the original (a 502-line file with a giant lambda), but the metrics pointed straight at the worst spots, so cleanup started there instead of with a blind "improve this."

**Don't make the numbers hard gates.** Vaibhav's analogy is code coverage: 100% in a real company usually means something went wrong, and 40% can be right for the right codebase. Treat complexity numbers as directional. Pick metrics that match your codebase (a parser and a chess engine shouldn't share thresholds), and add custom rules like "penalize an open match arm on a string or int heavily."

**Ban the shortcuts agents love.** Avery's `cargo-stow` is a pre-commit check on the crate dependency graph, because left alone, agents invent new packages and wire them together however they like. You can also ban specific dependencies, like `anyhow` in Rust. Another surprise: when Vaibhav asked an agent to optimize his code, it got faster, then decided on its own that the speedup wasn't worth the complexity it had added.

**If you remember one thing from this session:**

Vibes don't scale, but you can approximate them. Find two versions of your own code where one is clearly better, work out which metrics move between them, and hand those metrics to the agent. Today, run a complexity tool on the messiest file in your repo and paste the output into your next prompt.

**Next session: Property Testing and Formal Verification for UIs, Tuesday (December 8th) at 10 AM PT**

Oskar Wickstrom from Antithesis walks through Bombadil, an open source property testing and formal verification system for UIs and front ends, a space most people consider impractical for formal methods. Sign up here: https://luma.com/formal-verification-for-uis

If you have questions, reply to this email or hop into [Discord](https://boundaryml.com/discord). We read everything.

Happy coding 🧑‍💻

Vaibhav & Dex
