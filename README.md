# AI coding prompt library

Tested prompts for everyday software work with AI coding agents (Claude Code, Codex, Gemini CLI, Copilot, Cursor and similar). Each prompt is short, names the checks the agent must run, and limits the scope of the change.

## Index

| Prompt | File |
|--------|------|
| Plan before building | [prompts/plan-first.md](prompts/plan-first.md) |
| Fix a bug from a symptom | [prompts/fix-bug.md](prompts/fix-bug.md) |
| Small safe refactor | [prompts/refactor.md](prompts/refactor.md) |
| Explain unfamiliar code | [prompts/explain.md](prompts/explain.md) |
| Write tests for existing code | [prompts/add-tests.md](prompts/add-tests.md) |
| Pre-launch review | [prompts/pre-launch.md](prompts/pre-launch.md) |

## Principles behind every prompt

1. **One outcome per prompt.** Two goals in one message means one gets done badly.
2. **State the check.** "Run the tests and paste the result" turns guesses into evidence.
3. **Fence the scope.** "Change only files under `src/billing`."
4. **Ask for a plan when the change is bigger than one file.**
5. **Use placeholders** (`<like this>`) and fill them every time; vague prompts give vague code.

## Contributing

Open a PR with a prompt you have used at least five times with good results, and one sentence on when it fails.

## Credits

Collected while building [Ninja Builder](https://ninjabuilder.app), a desktop app for Mac, Windows and Linux that runs your existing AI subscription with built-in agents, playbooks and skills. Many of these prompts ship there as playbooks.

## License

MIT
