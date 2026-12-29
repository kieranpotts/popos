# Pop_OS!

A personal backup of Pop!_OS ("Cosmic" desktop) configuration, for migrating to
or restoring on a new machine.

This is a data/config archive, not application code. There is no build, test,
or lint tooling.

## Project structure

- [**run/**](./run/) — Scripts that become targets for `make`.
.
- [**src/**](./src/)** — Archives and other exports.

## Tools

- **`make export`** — Back up the current machine's Pop!_OS / Cosmic desktop
  config into the `src/` directory. Overwrites existing backups in `src/`. For
  options, run `./run/export --help`.

- **`make import`** — Restore this repository's backups onto the current
  machine. Changes the machine's desktop config. For options, run
  `./run/import --help`.

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Do not symlink `~/.config/cosmic` directly to the archive in this
  repository. Always export/import via the tarball.

- When updating a settings file, regenerate it fresh with `make export`, rather
  than hand-editing it.

- Edit `src/environment.d/cosmic-startup-workspaces.conf` to change the
  startup app list. Don't hardcode it in `src/cosmic-startup-workspaces.sh`,
  and don't assume an existing entry matches the current machine without
  checking `cos-cli info` first.

- `cos-cli` is third-party and unaffiliated with System76. And it has no tagged
  releases. `run/import` pins it to a specific commit (`COS_CLI_REV`) rather
  than floating on `main`. Bump that rev deliberately, not automatically.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-31: Unix Shells and POSIX Standards**](https://kieranpotts.com/standards/031/AGENTS.md)
- [**TS-30: YAML**](https://kieranpotts.com/standards/030/AGENTS.md)
