# AGENT.md — workstation-devops

> Personal + work workstation Ansible repo. See [CLAUDE.md](CLAUDE.md) for Claude Code policy.

## Architecture

```
site.yml                    ← main entry (profile detect + gated roles)
profile_detect.yml          ← profile setup / re-detect only
group_vars/all.yml          ← shared vars
group_vars/work.yml         ← work profile
group_vars/personal.yml     ← personal profile
~/.workstation_profile      ← persisted machine identity (work | personal)
roles/common/               ← directories, homebrew, repos, tagged dotfiles/shell/work tools
roles/work/                 ← work profile marker (+ future work-only tasks tagged `work`)
roles/personal/             ← personal profile marker (+ future home-only tasks tagged `home`)
scripts/install.sh          ← remote bootstrap
```

Bootstrap installs the toolchain; Ansible applies layout, packages, and clones per profile.

## Conventions

- Change behavior via **`group_vars/`**, not roles or `site.yml`, unless adding a capability.
- **`vars/config.yml` is deprecated** — do not add new keys there.
- Idempotent roles — safe to re-run `make apply`.
- `install.sh` bootstraps this repo on a new Mac; `managed_repos_common` in `all.yml` also lists it so `make apply` ensures the clone on every profile.
- **Packages are detect-first** — `make check` and the `homebrew` role satisfy tools via PATH or `/Applications` before requiring Homebrew. Work profile sets `homebrew_install_packages: false` (employer IT). MAS is off by default; enable only on `personal` with a signed-in Apple ID. `homebrew_upgrade: true` opts into `brew update && brew upgrade` (default off).
- **GitHub-release DMG apps** — `roles/mac_dmg_apps` installs apps from public release assets (catalog in `group_vars/all.yml`). Independent of Homebrew; see [docs/work/ai-spend-tracker.md](docs/work/ai-spend-tracker.md).
- **Brave profiles** — `dotfiles/brave-profiles/profiles.json` holds icons, colors, and NTP backgrounds. After UI changes: quit Brave, run `./scripts/brave-profiles-export.sh`, commit, then `make apply` on other machines.
- **Apple Notes (code snippets)** — `roles/macos_defaults` uses PlistBuddy on the Notes sandbox plist; `defaults write com.apple.Notes` does not work on modern sandboxed Notes. Apply quits Notes first.
- **Editor extensions** — lists in `dotfiles/editors/*.txt`; installed when `editors` tag is allowed. Work-only extensions require `work` tag. See [docs/editors.md](docs/editors.md).
- **Git / SSH / shell** — chezmoi (`dotfiles` tag) for git/SSH/gh/zprofile/Starship; `shell` tag for zshrc fragments. Work tooling (`work` tag): Teleport, kubelogin, KLAM, Vault. See [docs/tags.md](docs/tags.md). Prompt: [docs/shell-prompt.md](docs/shell-prompt.md).

## Key commands

| Command | Purpose |
| --------- | --------- |
| `make profile` | Detect or change `~/.workstation_profile` |
| `make dry-run` | Preview without writes |
| `make apply` | Apply configuration; tees output to `logs/apply-<timestamp>.log` |
| `make apply TAGS=dotfiles` | Chezmoi/dotfiles only |
| `make apply SKIP_TAGS=work` | Skip work-tagged tooling |
| `make apply EXTRA_VARS='-e workstation_tags_extra=[work]'` | Add work tools on any profile |
| `make test` | Regression tests + personal dry-run (see [docs/testing.md](docs/testing.md)) |
| `make triage` | Summarize latest apply log (`LOG=logs/apply-….log` to pick a file) |
| `make check` | Preflight against active profile |
| `make secrets-check` | Verify Keychain + local secret files |
| `make secrets-help` | Secret setup commands (passwords never in git) |

## Shell shortcuts (runtime)

Run `mytools` in any terminal to see all active shortcuts for the current profile.

These are installed into your shell by Ansible — they're available in any terminal after `make apply`, not inside this repo.

### AWS (work profile — KLAM)

| Alias | What it does |
| --------- | -------------------------------------------------- |
| `ces_sandbox` | Assume KLAM credentials for the sandbox environment |
| `ces_dev` | Assume KLAM credentials for the DEV environment |
| `ces_prd` | Assume KLAM credentials for the PROD environment |

To disconnect: `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE`  
Verify: `aws sts get-caller-identity`

Requires: KLAM installed (`make deps` will not install it — see [docs/work/klam.md](docs/work/klam.md)), IAM group membership, corp VPN at runtime.

### Vault (work profile)

| Command | What it does |
| --------- | -------------------------------------------------- |
| `vault_<cluster>` (e.g. `vault_test`) | Sets `VAULT_ADDR`/`VAULT_NAMESPACE`/`VAULT_CLUSTER`, unsets stale `VAULT_TOKEN`, runs `vl` (OIDC login) |
| `vault_mgmt` | Teleport `vault-mgmt-access` → local proxy on `:8222` + `vl` (OIDC login) |

Cluster list lives in `group_vars/work.local.yml` (gitignored) — each entry generates a `vault_<label>` alias. `vl` is [adobe-security-tooling/vaultlogin](https://github.com/adobe-security-tooling/vaultlogin), installed and pinned by `roles/vault_tools`.

### Teleport (work profile)

| Command | What it does |
| --------- | -------------------------------------------------- |
| `t` | Interactive fzf cluster/node picker via `tsh` |
| `tshl` | Teleport SSH helper |
| `vssh` | SSH via Teleport with `--request-reason="Vault admin"` |

Requires: `tsh` and `fzf` on PATH, `TELEPORT_LOGIN` set (= LDAP username).

### Personal AWS (personal profile)

No shortcuts and no default `AWS_PROFILE`. The only laptop profile is the break-glass SSO
profile `specterrealm-management` (platform-bootstrap `make op-*`, ADR-011), chosen explicitly
each time; never for day-to-day work or from AI tools. See
[docs/home/aws-break-glass.md](docs/home/aws-break-glass.md). The old `platform-bootstrap` and
`cvmtb` key profiles are retired ([platform-aws.md](docs/home/platform-aws.md),
[cvmtb-aws.md](docs/home/cvmtb-aws.md)).

### Prompt (Starship)

Git branch, AWS profile, gcloud account, and Vault cluster (`VAULT_CLUSTER`) render in the prompt when `starship` is on PATH. Work machines do not brew-install it (detect-first). See [docs/shell-prompt.md](docs/shell-prompt.md).

## Gotchas

- **`make dry-run` must not write** — chezmoi/repos/directories respect `dry_run`.
- **Check mode must tell the truth** — the full playbook runs on every workstation, check mode first (README, "Keeping a workstation in sync"). A read-only probe (`brew list`, `command -v`, `git status`, `chezmoi diff`) gets `changed_when: false` and `check_mode: false`, so it runs under `--check` and feeds the later gates. A "(dry-run)" display for an install done by `command`/`shell` (which check mode skips) keys off `workstation_preview` (`group_vars/all.yml`: `dry_run` or `--check`); displays for file/template/blockinfile tasks stay on `dry_run`, since check mode already shows their diff. A task that reports `changed` when nothing changed, or fails only in check mode, is a bug. `make test` runs a full `--check` pass.
- **`~/.zshrc` blocks use `create: true`** (no `mode`, so an existing file keeps its permissions): a new Mac has no `~/.zshrc`, and without it the first run and every check run fail.
- **`make test` before apply changes** — catches undefined personal chezmoi vars and broken shell/vault zsh templates before they touch `~/.zshrc`. Failed applies: `make triage` on `logs/apply-*.log`.
- **Profile required** — `make apply` passes `-e workstation_profile=…` when `~/.workstation_profile` exists; first run needs `make profile` or an explicit `-e`.
- **Work chezmoi identity** — first work run: `make apply EXTRA_VARS='-e work_username=YOUR_LDAP -e work_email=you@work.example'`. Stored in `~/.config/chezmoi/chezmoi.yaml` and reused on later runs (including `TAGS=shell`). CLI `-e work_username=…` still overrides. Older chezmoi configs with a legacy username key are migrated on read.
- **Work local overrides** — employer URLs/repos in `group_vars/work.local.yml` (gitignored; copy from `work.local.yml.example`).
- **Secrets** — Keychain for MCP tokens; `make secrets-check`. See [docs/secrets-keychain.md](docs/secrets-keychain.md).
- **Personal AWS config** — `roles/personal` owns `~/.aws/config` via template, driven by `personal_aws_profiles` / `personal_aws_sso_sessions` in `group_vars/personal.yml` (SSO only, no static keys). Do not run `aws configure` or `aws configure sso`; they rewrite the file. Apply alone with `--tags aws` (see [docs/tags.md](docs/tags.md)). `~/.aws/credentials` is not managed.
- **SSH host keys** — `repos` role runs `ssh-keyscan` before cloning.

## Work profile (CES Vault)

- Onboarding wiki: Vault Engineer Onboarding (internal)
- Docs: [docs/work/](docs/work/) — roadmap, manual setup, planned `roles/work/` imports
- **kubelogin v0.1.9 only** (Ethos); bastion aliases `scb`/`bcp`/`bcp2` deprecated — use Teleport
- **KLAM** needs IAM groups before profiles work; **TELEPORT_LOGIN** = LDAP username (not email)
- **Corp VPN** for internal Git/Jenkins/Vault at runtime
- **jira-cli / confluence-cli** — `roles/atlassian_cli` clones + builds from source (not pip/brew); PAT setup is manual. See [docs/work/atlassian-cli.md](docs/work/atlassian-cli.md).

## Migration

Legacy `~/Projects` layout: [docs/migration.md](docs/migration.md).  
CES Vault tooling was imported from the deleted `workstation-ces_vault` repo; see [docs/work/ces-vault-roadmap.md](docs/work/ces-vault-roadmap.md) for history.
