# template-moonbit-simple initialization

## CI and publication policy

Keep `.github/workflows/ci.yml`, `publish.yml.disabled`, and `flakehub-publish-rolling.yml.disabled` unchanged by default. Preserve existing triggers (do not replace `main`-push publication with tag triggers). Change workflows only for an explicit user request or demonstrated project requirement, keep `totto2727-org/monorepo` actions on `@main`, and retain this policy in the generated `AGENTS.md`.

## 1. Establish the project and environment

- Confirm repository name, module name, purpose, license, and publication targets (Mooncakes / FlakeHub) with the user.
- Enter `nix develop` from the copied repository root before running MoonBit commands. Review `.envrc` before running `direnv allow`.

## 2. Replace metadata and starter files

- Update `username/project`, repository URL, version, description, keywords, and license in `moon.mod` (keep `readme = "README.mbt.md"`).
- Replace `project` in `flake.nix` (package/overlay names and description) and `bin_name: "project"` in `src/moon.pkg`; review `LICENSE` and replace `src/main.mbt`.
- Retain `package.nix` and flake package/overlay outputs for a distributable CLI (remove them together with Nix install paths if not a CLI). Do not create `CLAUDE.md`.

## 3. Promote project documentation

- Customize `README_TEMPLATE.mbt.md` for end-user usage (`moonx <module>`), supported installation alternatives (`moonx`/`nix run`, `moon install`/`nix profile add`, declarative `flake.nix` overlay), and public API.
- Customize `AGENTS_TEMPLATE.md` keeping it slim (overview, non-obvious constraints, commands, and `specs/*.fsl` / `docs/` pointer for specifications).
- Replace the physical template docs while preserving the relative `README.md -> README.mbt.md` symlink:

```bash
rm README.mbt.md AGENTS.md
mv README_TEMPLATE.mbt.md README.mbt.md
mv AGENTS_TEMPLATE.md AGENTS.md
```

## 4. Configure optional publication

Keep both `*.disabled` workflows disabled until explicitly requested (delete any unwanted workflow), and pin third-party actions to audited commit SHAs before enabling:

- **Mooncakes (`publish.yml.disabled`)**: Register/log in via `moon register` / `moon login`, store base64-encoded `~/.moon/credentials.json` in `MOONCAKES_TOKEN`, verify `moon publish --dry-run`, protect `main`, and rename to `publish.yml`.
- **FlakeHub (`flakehub-publish-rolling.yml.disabled`)**: Verify public visibility and trusted org binding via [flakehub.com/new](https://flakehub.com/new), protect `main`, and rename to `flakehub-publish-rolling.yml`.

## 5. Validate and hand off

- Inside `nix develop`, run `moon check`, `moon test` (confirming executable `README.mbt.md` examples run), `moon package --list`, and `moon info` if public APIs changed.
- Keep Nix package builds outside normal CI. Review final docs for leftover placeholders and confirm `README.md -> README.mbt.md` before committing.
