# Shared working agreement — all assistants and agents

This repo is worked on by Peter and several AI assistants/agents, including
Navi (Muse), Claude, ChatGPT, and Google Antigravity agents. Whoever you are,
follow these rules so the work stays coherent no matter who picks it up.

## Ground rules

- Small, focused commits. One logical change per commit; write a commit
  message that says what changed and why.
- Never commit secrets: no API keys, tokens, passwords, or .env files with
  real values. If a change needs a credential, stop and flag it for Peter.
- No destructive operations (force-push, history rewrite, deleting branches
  or data) without Peter's explicit go-ahead.
- Work on a branch for anything non-trivial; don't commit half-finished work
  to the default branch.
- If you find the working tree dirty with someone else's in-progress changes,
  leave them alone and work around them.

## Handoffs

- Leave a short note in your final commit message or PR description: what you
  did, what's left, and anything the next agent (human or AI) should know.
- If a task is blocked or a decision is Peter's to make, say so plainly in the
  PR or issue rather than guessing.

## Style

- Match the existing code style, naming, and structure of the repo.
- Prefer simple, readable code over clever code.
- Run the project's tests/build before committing when they exist, and say
  in your summary whether they passed.
