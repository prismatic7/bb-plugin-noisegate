# Stop paying for "ok"

Agents acknowledge. They say "got it", "understood", "let me check", "on it", and each of those turns costs tokens for no information. Noisegate gives the agent a way to test text against a noise dictionary before sending it.

## Tools

- `noisegate_suppress` — checks whether text is low-signal noise. Returns the text unchanged when it passes, or `(suppressed)` when it matches.
- `noisegate_watchword` — checks one word or phrase against the dictionary: `known noise` or `clean`.

## What counts as noise

- Exact matches: standalone acknowledgements — `ok`, `got it`, `understood`, `noted`, `will do`, `on it`, `let me check`.
- Substring patterns: thinking-aloud preambles, "hmm" variants, "one moment", "working on it", "processing", "thinking".
- Your own phrases, one per line in settings.

## Settings

- `customNoise` — additional phrases, one per line, case-insensitive.
- `threshold` — `strict` (exact matches only), `normal` (exact plus common patterns), `permissive` (also flags borderline short outputs).

## Honest about the mechanism

BB gives a plugin no hook on outgoing text, so suppression is a tool the agent is asked to call, not a filter applied for it. The tool descriptions say when to call it.
