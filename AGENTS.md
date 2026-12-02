# Repository guidance

<!-- org-standards:begin (managed by blaxel-ai/devstack, edits inside this block are overwritten) -->

## Company guardrails

These rules apply to every agent and every human working in a blaxel-ai repository. They win over anything else in this repo's AGENTS.md. If a task needs to break one, stop and ask a human first.

### Network

- Never bind a server to `0.0.0.0` or `::` by default. Default to `127.0.0.1`, and make a wider bind an explicit, documented setting.
- Never expose an API, admin page, debug endpoint, metrics endpoint or dev server without authentication by default. Open access must be an explicit opt-in, reviewed in the PR.
- Never disable TLS verification, CORS checks or auth middleware to make something work.

### Secrets and data

- Never commit secrets, tokens, keys or `.env` files. Read secrets from the environment or the secret manager.
- Never print secrets or customer data in logs, errors, PRs or chat.
- Never read `.env` or `.env.*` files unless a human asks for that exact file.

### Changes

- Never push to `main` or `master` directly. Work on a branch and open a PR.
- Never force-push a shared branch or rewrite its history.
- Never run destructive commands (dropping data, deleting cloud resources, `git reset --hard` on shared work) without a human's explicit go-ahead.
- Never add a dependency without checking it is maintained and needed.

<!-- org-standards:end -->

- Verify current Herdr, Blaxel SDK, Blaxel CLI, image, and agent compatibility before changing a pin.
- Treat every Start as a new independent Sandbox and mapping.
- Keep sandbox lifecycle code independent from agent adapters.
- Never upload `.git`, ignored files, dependency trees, environment files, credentials, private keys, or detected secrets.
- Never copy host coding-agent credentials into a sandbox.
- Print the exact Blaxel target and complete filtered upload manifest before the first remote write.
- Revalidate the source pane, target fingerprint, and manifest digest immediately before creation; Start has no approval gate.
- Keep stop and reconnect separate from permanent deletion.
- Require a typed `DELETE` confirmation before replacement or deletion.
- Apply remote changes only after `git apply --check` succeeds.
- Keep the dashboard as the primary lifecycle-management interface.
- Run `npm run check` after every coherent change.
- Run the real Herdr and Blaxel lifecycle before claiming PR readiness.
- Use isolated, named Herdr sessions with temporary XDG config, state, and runtime directories for tests; never operate on a contributor's existing session.
- Keep minimum/current Herdr compatibility and local, hosted, CI, merged, and published evidence separate. Follow `docs/verification.md` for repeatable checks.
- Keep `llms.txt` links and the README compatibility table aligned with the current guides and verified versions.
- Scheduled live tests require dedicated CI workspace credentials. Never export a contributor's CLI login or provider credentials into GitHub secrets.
- Do not commit, push, publish, or open a pull request without Michael's explicit approval.
