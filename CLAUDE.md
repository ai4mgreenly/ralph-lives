# ralph-lives

Always-on Google Chat agent. Polls for messages every 5 seconds, processes each through Claude, and sends the response back.

Self-contained Ruby script — no external dependencies beyond the google-apis-chat_v1 and googleauth gems.

## Environment

- `GOOGLE_CHAT_SPACE` — Google Chat space name (required)
- `GOOGLE_APPLICATION_CREDENTIALS` — path to service account key (default: `~/.secrets/ikigai-dev-1982.iam.gserviceaccount.com`)
- `GOOGLE_CHAT_USER` — service account email (default: `ikigai@logic-refinery.com`)

## Testing

Never run `./ralph-lives` — the human will always run it manually when testing.

## Skills

Knowledge modules live in `.claude/library/` (each a directory with `SKILL.md`). Skillsets in `.claude/skillsets/` group skills for a workflow.

- `/skillset NAME` — loads `.claude/skillsets/NAME.json`, preloading listed skills into context
- `/load NAME` — loads a single skill from `.claude/library/NAME/SKILL.md`
