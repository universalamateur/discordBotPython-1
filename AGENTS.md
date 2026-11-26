# AGENTS.md

## Repository guidance

main.py is the bot entry point. keep_alive.py handles service uptime. Dependencies are declared in pyproject.toml.

## Verification

Use python3 -m py_compile main.py keep_alive.py. Test Discord interactions with mocks or an explicitly authorized test server. Keep bot tokens out of the repository.
