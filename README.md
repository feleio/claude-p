# claude-p

A tiny non-interactive wrapper around the [Claude Code](https://docs.claude.com/en/docs/claude-code) CLI. It runs a prompt once and prints the response to stdout — handy for scripts, pipelines, and CI.

Equivalent to `claude -p "<prompt>"`, but exposed as its own command so you can drop it into shell pipelines without remembering the flag.

## Install

```bash
npm i -g claude-p
```

Requires the `claude` CLI to already be on your `PATH`.

## Usage

```bash
# one-shot prompt
claude-p "summarize this repo's README"

# pipe stdin in
cat error.log | claude-p "what's the root cause?"

# structured output for scripting
claude-p --output-format json "list the top 3 TODOs in this file" < src/app.ts
```

All flags are forwarded to `claude -p`, so anything that works there works here:

```bash
claude-p --model claude-opus-4-7 "explain this diff" < change.patch
```

## Why

`claude -p` already exists. This wrapper just gives it a dedicated command name so:

- It reads naturally in pipelines (`… | claude-p '…'`).
- You can alias / wrap it further without colliding with the interactive `claude` REPL.
- Scripts that shell out are more self-documenting.

## License

MIT
