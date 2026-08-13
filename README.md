# .github

Org-level defaults for [diurn-io](https://github.com/diurn-io).

Three different jobs live here, at three paths that are easy to confuse:

| Path | What it does |
|---|---|
| `profile/README.md` | Renders on the **org landing page**. A root `README.md` — this file — does not. |
| `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` | Community health defaults. GitHub serves these for any repo in the org that has no file of its own. |
| `.github/workflows/` | Reusable workflows. **Currently empty, deliberately.** |

## Why no shared workflows yet

Of the five public repos, three are Rust, one is Python, and one is TypeScript —
so the shared surface is narrower than it first looks, and it is a Rust-only
surface at that.

The plan is to write CI concretely in `diurn-mic-rs`, copy it to `diurn-cli-rs`,
and extract a reusable workflow when `diurn-rs` becomes the third copy. Building
the abstraction before a concrete instance exists means guessing at its shape.
