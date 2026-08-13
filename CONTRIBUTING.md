# Contributing

Thanks for your interest. These notes apply across the Diurn repositories.

## Reporting a data error

This is the most valuable kind of report we get.

If a MIC record or a market calendar is wrong, open an issue with:

- The MIC or calendar id, and the specific date or field
- What we say, and what is actually true
- **A source** — an exchange notice, a regulator's announcement, an official
  holiday schedule.

Note that ISO publishes the MIC registry on the second Monday of each month and
its changes take effect on the fourth Monday. A record that looks wrong may be a
pending change that is published but not yet in force.

## Code contributions

Open an issue before starting anything substantial, so you do not spend an
afternoon on something we were about to restructure.

Before opening a pull request:

- `cargo fmt` and `cargo clippy` clean for Rust; the repository's configured
  formatter and linter for Python and TypeScript
- Tests pass, and new behaviour comes with a test
- One logical change per pull request

Small fixes — typos, broken links, an obviously wrong constant — need no prior
discussion.

## Licensing

Contributions are dual-licensed MIT OR Apache-2.0, matching the repositories.
Submitting a pull request means you are fine with that.

## Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
