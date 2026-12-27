# Copied plugins

Cloud sessions do not install the plugins listed in `.claude/settings.json`, so the parts used here are copied into the repository. Each copy was read before it was added.

| Copy | From | Commit | Licence |
| --- | --- | --- | --- |
| `skills/ponytail`, `skills/ponytail-review`, and the coding rules in `CLAUDE.md` | DietrichGebert/ponytail | c01848810e995f356b91dfcf5d1d24fa8c5dda67 | MIT |
| `skills/unslop` | heydamir/unslop, by Damir Sokolovsky | 86c7e48a902b3ebab404a79489efdf16ae068773 | CC-BY-4.0 |
| `vendor/egm` | google/elephant-goldfish-model | b60338cdfbccfd2783ada25473513f3b2a20ac5f | Apache-2.0 |
| `skills/durable-objects`, `skills/workers-best-practices`, `skills/wrangler` | cloudflare/skills | cbf893b954222276bf1af57e5f23379231e0efb9 | Apache-2.0 |

Changed here: in `vendor/egm/skills`, the plugin folder variable became `.claude/vendor/egm`, and tests and icons were left out. `skills/elephant-goldfish` is ours and only points to that folder.

To update one, read the new version first, copy it over, and change the commit here and in `.claude/settings.json`.
