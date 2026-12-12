---
name: verify-browser-login-before-dispatch
description: Verify the target browser window is logged in to the site a task needs before dispatching it.
---

# Verify browser login before dispatching work

## Check login state for the site and window

- Read the latest login record for the site and the exact browser environment before you dispatch any task that needs a logged in session.

- Treat each browser environment as separate and never assume a login in one window means a login in another window.

- Ask the browser to open the site and report whether it shows the logged in home page or a login page when no fresh record exists for that site and environment.

- Dispatch the work only when the check shows a logged in session in the target window.

## Hold the work when the window is logged out

- Hold the execution task and record the site, the environment and the time when the check shows a login page.

- Route the work to an environment that is logged in when one is known and the work can run there.

- Ask the user to restore the login when no environment is logged in and the login needs a person to act.

- Record the hold in the status file so a later round does not dispatch the same work to the same logged out window.

## Stop after one logged out landing

- Stop the task at once when a dispatched task lands on a login page and record that landing in the status file.

- Do not dispatch the same work again to the same window and do not switch environments and retry without a fresh login check.

- Re-check the login state after the login is restored and dispatch only after the fresh check passes.

- Check the status file again at the next round instead of dispatching a waiting task early when its login is still unrestored.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Hold a task until the daily login round confirms the site is logged in when the work is not urgent.

- Use the device browser when the cloud browser is logged out and the user is at the computer and the work needs that login.

- Split a logged out task into a login recovery task and an execution task so the execution task is dispatched only after recovery is confirmed.
