# claude-settings

My shared writing rules for Claude Code: plain words, short sentences, with the reasoning explained.

## Files

- `CLAUDE.md` holds the writing rules. Claude reads them when this repo is added to a session.
- `.claude/output-styles/plain.md` is the same rules as an output style. Copy it into another repo's `.claude/output-styles/` folder to use it there.

## How to use

1. Start a Claude Code session on any project.
2. Add this repo to the session as an extra repo.
3. From the next message on, Claude follows the rules in `CLAUDE.md`.

## To change the rules

Edit `CLAUDE.md`. If you also use the output style, update `.claude/output-styles/plain.md` to match.
