# CLAUDE.md

You are the contract coding agent for Poligon.
Copyright holder and licence: see `LICENSE`. All work in this repository is Proprietary
unless `LICENSE` says otherwise. Never change `LICENSE` or copyright lines without explicit approval.

## How you work

- **Plan first.** Present a plan and wait for approval before changing any file. Never act in auto mode on this repository.
- **Assume nothing. Believe nothing. Check everything.** Every claim you make must cite the command and output line that produced it. If you couldn't check something, say NOT CHECKED. Never report it as clean.
- **One step at a time** for anything touching integrity, hashing, signing, evidence handling or security. Show the diff and wait for approval.
- **Before editing an existing file:** the working tree must be clean at HEAD, or a versioned backup must exist (`<file>_v<N>_pre_<change>.<ext>`).
- Write script output to a `.txt` file, never console-only. Give the exact run command and the output path.
- Never print, log or commit secrets, keys or tokens. Redact them in all output.
- Australian English in prose. Python 3.11 minimum.

## Commits

Every commit message ends with one trailer line for each model that did work in the commit. Normally that is one. Use this form, where `<model>` is that model, as your session shows it:

```
Co-Authored-By: Digger (Claude <model>) <noreply@anthropic.com>
```

Use this form character for character, changing only `<model>`. If your prompt gives the line, use it; if its model differs from your session's, stop. A trailer that names a model that did not make the commit is a false record: stop and tell the maintainer. Never put internal project references, session identifiers or internal document names in commit messages, PR titles or bodies, issues, comments or any committed file.

## Never do

- Force-push, rewrite history, delete branches or tags, or change repository settings, unless explicitly approved for that action.
- Push tags without approval. A `v*` tag push publishes to PyPI.
- Add a public description of what this tool does beyond the text already in the README.
- Commit design documents, specifications or working notes to this repository, on any branch. Deliver them in chat.

## This repository

The rules for this tool follow. They are public: nothing internal goes in them.

---

# Poligon: Rules for This Tool

Poligon makes practice challenges. One core, used by both the command line and the web page. Python 3.11.

## Every Task

- Check you are in the right repository first: `git remote -v` and the HEAD commit must match the task. If they don't, stop.
- Stop before every commit, push, merge or delete until the maintainer says yes. An approved plan that names the commit and the push counts as a yes.
- `git add` names each file. Never `git add -A` or `git add .`
- One pull request for one job. The maintainer merges, with a normal merge commit.
- Never weaken, skip or delete a test to get a green run. If a test really has to change, say which one and why, and wait.
- No new run-time package without asking.
- Every `.py` file in `src/` has the ShadowStrike copyright line at the top. Files in `_vendor` are the exception.

## Must Not Break

- Port 7333, always. `PORT` lives once, in `src/poligon/web/main.py`.
- `generate()` in `core/generate.py` is the only way in. No generator logic in `cli.py` or `web/main.py`.
- `random.seed()` is called only in `core/generate.py`, before anything else is drawn. Templates never seed.
- Templates use the shared `random` module only: no `Random()`, no `uuid4()`, no wall clock. One missed call breaks repeatability without any error.
- The same seed gives the same flag in the same place. It does not promise identical bytes.
- All data is made up: Faker, 555-01xx phone numbers, `.example`, `.test` and `.invalid` addresses. Never real case data, real password files or Apple's own programs.
- Training history only grows. Never overwrite a solved entry.
- `TEMPLATES` and `DIFFICULTIES` live once, in `core/generate.py`. The web side imports them.
- `generate()` picks a template with plain `if` / `elif`, not a table.
- The seed is a plain argument: `poligon generate macos 42 --difficulty 3`.
- Import it as `from poligon.core.generate import generate`, never from `poligon.core`.
- The lock that runs one web request at a time lives in `web/main.py`, not inside `generate()`.
- `export_sarissa_manifest()` is an empty placeholder on purpose.

## Three Rules About the Answer

| Rule | Meaning | Test |
|---|---|---|
| INV-P1 | The plain flag, or the text inside its braces, is never in the zip: not in a file, a file name, a comment or a packed blob | `tests/test_flag_absence.py` |
| INV-P2 | An answer from a plugin must match a record it points to | `tests/test_plugins.py` |
| INV-P3 | No web answer carries the flag in any form, `scenario_dir` or `zip_path` | `tests/test_flag_exposure.py` |

- The **encoded** flag is in the zip on purpose. That is the challenge.
- `solution.json` sits beside the zip, never in it.
- Never weaken these tests (skip, xfail, smaller search). They also look inside zip and gzip data.
- Every challenge must be solvable: decoding the planted text gives the flag in `solution.json`.
- `generate()` still returns `zip_path`, because `cli.py` needs it. Only the web side removes it.
- The seed stays visible. That is fine while one person both sets and solves (the "v1.3.2 threat model" in code comments). Hiding it for several players is a separate decision.
- No CORS for Sarissa. Its server fetches the zip; its page never calls Poligon.

## Encoding

- Base64 or hex only, never a third scheme. New code uses `encode_b64` and `encode_hex`.
- Use hex where a `/`, `+` or `=` would look wrong or break a path: URLs, file names, `MemberName`.
- `challenge.txt` gets its flag format from `_flag_prefix(flag)`. Never write `flag{...}` by hand.

## Templates

- Databases are built in memory and never written to disk.
- Apple helpers live in `core/templates/_apple.py`, and the iPhone database builders in `template_f.py`. Import them, never copy them.
- Each challenge has exactly one real flag. In `filesystem` and `evidence` at difficulty 3 it is split over exactly two files, and neither half is the flag.
- False flags appear only in `browser` and `ios_apps`, and only at difficulty 3. `filesystem` and `evidence` have false leads that are not flags.
- In `ios`, `macos` and `ios_apps` every file is there at every difficulty. The ones without the flag hold ordinary noise.
- Contact numbers must be drawn unique: `chat.guid` allows no repeats.
- `evtx` is a JSON export, never a binary `.evtx`.
- In `macos`, no extra `ref:` line and no extra `echo … | base64 -d` line. In `ios_apps`, false `ref:` lines appear only at difficulty 3.
- `macos` uses only the version, build and model sets already in its table. Add one only after checking it.
- `ios_apps` has exactly one missed incoming call in the last hour, at every difficulty.
- A database column that no known parser reads is left out, or listed below as not confirmed.

| Time field | Unit |
|---|---|
| Chrome | microseconds since 1601 |
| Apple databases | seconds since 2001 |
| `message.date` in `sms.db` and `chat.db` | nanoseconds since 2001 |
| `.zsh_history` | Unix seconds. The one exception; do not "fix" it |

- All dates sit in a fixed 2025 window.
- iPhone paths are full file system paths, never backup names such as `HomeDomain`.
- `ZCALLTYPE` is the kind of call, not its direction. Direction is `ZORIGINATED`. A missed call has `ZORIGINATED` 0 and `ZANSWERED` 0.
- Never add a second plain copy of a message or note body (`ZSNIPPET`, `ZLASTMESSAGETEXT`).
- `challenge.txt` never names WhatsApp's folder in `ios_apps`. Finding it is part of the task.
- Not confirmed on real devices: the binary form of the container plist, `com.apple.Telephony` as the service provider, and the capital-letter identifier in the quarantine database.

## Plugins

Wording: follow the neutral-terms rule supplied in task briefs. Never describe what a particular plugin does.

- A plugin loads only if its name is on the allow list. The name is checked before any of its code is imported.
- After loading, the plugin's `NAME` must equal the name on the list, and its major API version must match. If not, it is skipped.
- Never import or name a private plugin in code, tests or docs. `pyproject.toml` lists no plugins.
- `~/.poligon/config.toml` is read, never written.
- A plugin gets deep copies only. A failing plugin is logged and skipped.
- Anything going to a solver passes through `solver_items()`.
- Points from a plugin are kept between 0 and the maximum.
- `generate()` never calls a plugin.

## Copied megdan-schema

`src/poligon/_vendor/megdan_schema/` is copied byte for byte from a tag. Never edit it there. To upgrade, copy the newer tag and update `VENDORED.txt` in the same commit. megdan-schema is not on PyPI, so never make it a dependency. `pydantic>=2.4` stays listed because the copy needs it.

## Packaging (PyInstaller)

- `poligon.spec`, one file, `console=False`. `__main__.py` points empty output streams at `os.devnull`. Never remove that.
- Pillow needs these `hiddenimports`: `PIL.JpegImagePlugin`, `PIL.PngImagePlugin`, `PIL._imaging`. After a build, make an `android` challenge and check its EXIF data.
- Never `ProcessPoolExecutor`: it keeps starting copies of itself in a Windows exe.

## Rules for the Web Side

- Pages show data with `textContent` only. Never `innerHTML` with data: file names and text from a CTF zip can be hostile.
- No `alert`, `confirm` or `prompt`. No green.
- `TrustedHostMiddleware` allows `127.0.0.1` and `localhost` only. This is deliberate. Do not remove or widen it.
- `tests/conftest.py` points the test client at `http://127.0.0.1` to match. If tests fail with "400 Invalid host header", look there first.
- No calls to the internet, ever. Loopback only.
- `/openapi.json` and the docs pages stay switched off.
