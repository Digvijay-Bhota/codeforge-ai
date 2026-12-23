# docs/security/

This directory contains security policies and documentation for CodeForge AI.

- [Publication approval for generated changes](publication-approval.md): how generated changes are reviewed and approved before anything is pushed (CF-05).
- [OAuth codes and state in logs](oauth-logging.md): what the API and console log for sign-in callbacks, and what proxies in front of them must not log.
- [Agent tracing](agent-tracing.md): `CODEFORGE_OPENAI_TRACING`, what the Agents SDK exports to OpenAI's tracing service, and what is sent to the model regardless.

## Rules the code follows

- No secrets are committed to source control; `.env` is gitignored.
- A person with write access approves a GitHub task's plan before code is written, and the exact changes before anything is pushed.
- Repository tests run in a permitted container executor or not at all. The one exception is `host_unsafe`, which is accepted only when `APP_ENV` is explicitly `development` or `test`.
- GitHub access uses App tokens limited to one repository and the permissions the step needs.
- Nothing is merged or deployed automatically.

## Not covered yet

- A managed secret store.
- Rate limiting on the API.
