# verify-browser-login-before-dispatch

**Version:** v0.1.0 · **Last updated:** 2026-12-05

A small skill for anyone who dispatches work to a browser: **verify the target window is logged in to the site the task needs — before you dispatch it.**

## Use when

- Before you dispatch any task that needs a logged-in browser session.
- When a dispatched task landed on a login page and you are deciding whether to retry.
- When the same work has already been sent once and you are checking whether it is safe to send again.

## The problem

A dispatch to a window that cannot run the task wastes the round: the update never arrives, or the browser opens a login page and the work stops there. In real cases this happened seven times in one day — updates sent to windows that were still under the user's control, or whose tasks had already ended, never arrived. And on the evening of 2026-12-02, the same upload task was dispatched twice that evening and landed on a login page both times (runs starting 22:54 and 23:53): a login check at 23:46 had confirmed the intended computer browser logged in, but the dispatch still landed in a different, logged-out environment — the check was right; the dispatch landed elsewhere. A retry without a fresh check on the exact window that will run the task can burn another round and leave the work stuck where nobody is watching.

## The fix

Three habits, in order:

1. **Check the login before you dispatch.** Read the latest login record for the site and the exact browser environment, and treat each environment as separate — a login in one window says nothing about another. When no fresh record exists, ask the browser to open the site and report whether it shows the logged-in home page or a login page. Dispatch only when the check shows a logged-in session in the target window.
2. **Hold the work when the window is logged out.** Record the site, the environment, and the time; route the work to an environment that is logged in when one is known; ask the user to restore the login when no environment is logged in and the login needs a person to act. Record the hold in the status file so a later round does not send the same work to the same logged-out window.
3. **Stop after one logged-out landing.** When a dispatched task lands on a login page, stop at once, record the landing, and do not dispatch the same work again to the same window — and do not switch environments and retry without a fresh login check. Re-check after the login is restored and dispatch only after the fresh check passes.

## Example

On the evening of 2026-12-02, an upload task starts at 22:54 and lands on a login page; it starts again at 23:53 and lands on a login page again. A login check at 23:46 had confirmed the intended computer browser logged in, but the dispatch landed in a different, logged-out environment — the check was right; the dispatch landed elsewhere. With the check in place, the dispatcher verifies the exact window that will run the task, holds the work when that window shows a login page, records the site, the environment, and the time, and dispatches only after a fresh check on that same window passes.

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r verify-browser-login-before-dispatch ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (where Codex's own installer puts skills):

```sh
mkdir -p ~/.codex/skills/
cp -r verify-browser-login-before-dispatch ~/.codex/skills/
```

OpenAI's docs also list `~/.agents/skills/` as the user skills folder for Codex; Codex reads the installer folder above too. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `verify-browser-login-before-dispatch` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first. No skills directory path could be verified for Muse, so no path is given here.

## Contents

- `verify-browser-login-before-dispatch/SKILL.md` — the skill itself.

## Scope

- For: dispatching work that needs a logged-in browser session, especially when the work goes to a window whose login state is not freshly confirmed.
- Not for: recovering a lost login itself, or for work that does not need a browser — use a login recovery task first, then dispatch.

## Origin

Distilled from repeated real misses: on 2026-11-25 seven updates never arrived because the target windows were still under the user's control or their tasks had already ended. On the evening of 2026-12-02, the same upload task was dispatched twice that evening and landed on a login page both times (runs starting 22:54 and 23:53), even though a login check at 23:46 had confirmed the intended computer browser logged in — the check was right; the dispatch landed elsewhere. After the second landing the dispatch was held and recorded instead of being sent a third time. The method — check the login for the exact site and window first, hold and record when logged out, stop after one logged-out landing — is the fix written down for those misses. Written down as a skill on 2026-12-03 by the daily skill-review loop.

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
