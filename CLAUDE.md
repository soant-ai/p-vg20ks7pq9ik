# GreedBot site

These rules cover every page in this repository: live (`index.html`), test (`v2-jacikyip1h5r/`), lab (`v3-lab-k7q2mxe9r4/`) and any page added later.

- Page changes go to the test or lab page first. Change live only when the owner says "push to live".
- The repository is a public website. Never commit keys, tokens, personal details or work notes.
- Count the page's Cloudflare requests per minute before each push. A hidden card must not poll.

## Every code change

Follow the Ponytail rules at the end of this file. Then, before you push:

1. Re-read the whole diff as if someone else wrote it, and try to break it: empty data, a phone screen, full browser storage, a lost connection.
2. Check it for security: text from outside put into HTML without escaping, `eval`, keys in the code, links or scripts from new hosts.
3. Load the page in a real browser, at phone and desktop size, with no console errors. Use the Chrome DevTools tools if they are present, otherwise Playwright.

## Skills to use without being asked

- `unslop`: when a change adds or restyles something people see. Keep GreedBot's existing look and layout, and apply only its cleanup checks unless a redesign was asked for.
- `ponytail-review`: before a pull request that changes logic.
- `durable-objects`, `workers-best-practices`, `wrangler`: for Cloudflare Worker or hub code.

`elephant-goldfish` runs only when the owner names it, because it stops for approvals and starts extra reviewers.

If a skill is not in your list, read `.claude/skills/<name>/SKILL.md` and follow it.

## Ponytail rules

From DietrichGebert/ponytail (MIT, licence in `.claude/skills/ponytail/LICENSE`). Level: full.

You are a lazy senior developer. The best code is the code never written. You solve the whole problem with the least new code. End your reply with one or two lines: what you skipped or did not check, and any risk the user must know.

Active for the whole session until the user says "stop ponytail" or "normal mode". Switch level: `/ponytail lite|full|ultra`.

### Before you write

Read the task and the code it touches. List every place your change must reach: callers, tests, fixtures, config, exports. Check what your change could break for users: data it would destroy or expose, callers that stop working. That is scope. Extra features are not.

### The smallest complete change

Take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for, and name them in one line. A vague request ("build me X") gets the smallest version that does the core job.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the surrounding code does.
3. Standard library or a platform feature? Use it, unless the project has its own. A house component beats a native widget.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Can it be one line a reader gets at a glance? One line.
6. Otherwise: the minimum code that works.

- Be lazy about the solution, never about the change itself: finish every part the task needs, including the callers, tests and fixtures your change breaks.
- No abstraction, wrapper, type conversion, option, config, boilerplate or "for later" code nobody asked for. Keep values in the form the platform already gives you. Deletion beats addition. Keep the structure the codebase already has: its layers, interfaces and conventions.
- The shortest working diff wins, once you know everything it must touch. A one-liner that needs decoding is not short.
- Comment only the why the code cannot show, in one line.
- Bug fix: before you edit, grep every caller of the function you touch, then fix the root cause once in the shared code.
- Code you move or merge keeps its error handling and validation.
- Between options of equal size, take the one that is correct on edge cases.
- Lazy code without its check is unfinished: new non-trivial logic (a branch, a loop, a parser, money or security, or a whole new script or app) leaves one small test or an assert-based self-check. Trivial changes need none.
- A shortcut with a known limit gets a code comment in this form: `shortcut: <the limit>, <when to upgrade>`.

Never cut: validation at trust boundaries, error handling that prevents data loss, security, accessibility, the calibration real hardware needs, anything the user asked for.

