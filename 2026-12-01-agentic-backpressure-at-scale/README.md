# 🦄 ai that works: Agentic Backpressure at Scale

> When swarms of coding agents are shipping more code than any human can read, how do you keep the codebase on track? Reviewing every diff stops being an option, so the answer has to be built into the system. We go beyond the basics of agentic backpressure to look at deterministic feedback loops like types, tests, linters and CI, how to design them so agents catch their own mistakes, and how to tell when your backpressure is too weak.

[Video](https://www.youtube.com/watch?v=pg9lbGDUZUs)

[![AI Agents Can Rewrite Entire Codebases… But Can They Write GOOD Code?](https://img.youtube.com/vi/pg9lbGDUZUs/0.jpg)](https://www.youtube.com/watch?v=pg9lbGDUZUs)

Links:

- [Session Code](https://github.com/ai-that-works/ai-that-works/tree/main/2026-12-01-agentic-backpressure-at-scale)

## Episode Highlights

## Key Takeaways

- **Turn "this code feels better" into a number the agent can read.** Two chess engines can both pass every test while one uses a string array and booleans and the other uses real types. Cognitive complexity, cyclomatic complexity and nesting depth put numbers on that gut feeling, so the agent checks its own work instead of asking you.
- **Ship the metric as a tool, then tell the agent about it.** BAML's `baml code quality` command gives per-function output plus JSON for agents, and it dropped the worst cognitive score in a ported codebase from 7 to 3. The agent called it 7 times when the skill mentioned it and 0 times when it didn't, so add a line like "check code quality as you go."
- **Rewrites work when you port file by file.** Do one-to-one ports, don't change file architecture, and skim the code while the agent works. The ported compiler was as ugly as the Rust original, but the metrics pointed at the worst spots first, like a 502-line file with a giant lambda.
- **Don't make the numbers hard gates.** Like code coverage, 100% usually means something went wrong and 40% can be right. Pick metrics for your codebase, and add custom rules like penalizing an open `match` arm on a string or int.
- **Ban the shortcuts agents love.** `cargo-stow` is a pre-commit check on the crate dependency graph, because agents invent new packages on their own. You can also ban dependencies like `anyhow`, and when asked to optimize, one agent decided on its own the speedup wasn't worth the added complexity.

## Resources

- [Session Recording](https://www.youtube.com/watch?v=pg9lbGDUZUs)
- [Discord Community](https://boundaryml.com/discord)
- Sign up for the next session on [Luma](https://lu.ma/baml)

## Whiteboards
