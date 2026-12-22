# Defaults for all oposs repositories

GitHub shows the `CONTRIBUTING.md` and the issue templates from here in every public
oposs repository that has none of its own.

`.github/workflows/pr-gate.yml` closes pull requests from people who are not on the
guest list. The oposs and oetiker repositories call it at `@main`, so a change here
takes effect in all of them at once.
