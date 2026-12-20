# username/project

Replace this line with a one-sentence summary of what the MoonBit project provides.

## Scope and commands

- Run commands from the repository root inside `nix develop`.
- `moon check`: Type-check the module.
- `moon test`: Run tests, including executable `README.mbt.md` examples.
- `moon info`: Regenerate package interface files after public API changes.
- `moon run src`: Run the command-line application from source.
- `moon package --list`: Inspect files included in the published Mooncakes package.
- `nix build .#project` / `nix run .`: Build or run the optional Nix package independently (keep outside normal MoonBit validation).

## Principles and constraints

- Keep requirements, state transitions, invariants, and protocol specifications in `specs/*.fsl` (FSL) or `docs/`, not in `AGENTS.md`.
- Keep `AGENTS.md` canonical; do not create `CLAUDE.md`.
- Keep `README.mbt.md` as the physical README and `README.md -> README.mbt.md` as a relative symlink; never replace the symlink with a separate file.
- Keep `package.nix` minimal using `moon-nix`'s `buildProject`, and retain flake package/overlay outputs while distributed as a CLI.
- Update `moon.mod` when module metadata or dependencies change, and run `nix flake update` when Nix inputs change.
- Keep CI and publication workflows unchanged unless explicitly requested; publication runs on pushes to `main`. Keep `publish.yml.disabled` and `flakehub-publish-rolling.yml.disabled` disabled until configured and third-party actions are pinned to audited commit SHAs.
