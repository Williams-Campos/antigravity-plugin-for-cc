# Team skills

Skills bundled with agy-bridge so a fresh install has them. A team skill named in `skills` is read
from `~/.claude/skills/<name>/SKILL.md` when that exists (your own copy wins), and from here
otherwise.

| Skill | Source | License |
|---|---|---|
| [`ponytail`](ponytail/SKILL.md) | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (commit `96608e0`, `skills/ponytail/SKILL.md`), unmodified | [MIT](ponytail/LICENSE) |

`ponytail` is on by default: agy writes the smallest complete change, reuses what the codebase and
standard library already offer, and adds no abstraction nobody asked for.
