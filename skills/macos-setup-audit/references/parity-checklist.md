# Parity checklist: engineering layer

**Last reviewed:** 2026-12-21

This list says what a Mac needs in order to work like a Windows engineering workstation that is
set up the same way: the same tools, the same folder layout, and the same coding agents with the
same policy and skills. Each row is one capability, checked read-only with ordinary commands or by
inspection.

Keyboard, window, taskbar, and terminal behavior is a separate list,
[`interaction-contract.md`](interaction-contract.md), checked separately so an engineering result
never depends on a preference.

Nothing here names a person, an employer, or a particular machine. A filled-in copy describes one
Mac and stays on that Mac, outside repositories and synced folders.

## How to read a row

- **On Windows** is the reference: what the Windows machine has.
- **On the Mac** is the target.
- **Controlled by** says who can change the item. A row marked `employer` is reported to the
  administrator when it differs. Neither the owner nor an agent repairs it or works around it.
- **Check** says how to inspect the row read-only. Never print secrets, credential files, keychain
  contents, or sign-in files, and never execute or source shell startup files to inspect them.
- **State** and **Decision** are blank in this file. They are filled in on the Mac: the state found
  during the audit, and what the owner decided about it. A difference the owner accepts is a written
  decision in that column.

Assign each row one of four states:

| State | Meaning |
| --- | --- |
| `OK` | Every check in the row holds, and no manual or undecided step remains. |
| `DRIFT` | At least one check does not hold. |
| `MANUAL-CHECK` | Something could not be read, or the row has a `manual` or `undecided` step. |
| `NOT-APPLICABLE` | The row does not apply to this Mac, or to a Mac at all. |

A check that cannot be read makes its row `MANUAL-CHECK`, whatever else holds. A row with a
`manual:` or `undecided:` clause comes out as `DRIFT` or `MANUAL-CHECK`, never as `OK`: observed
facts show whether something is already wrong, and a person settles the rest.

## Workplace-specific paths

Some rows refer to paths that differ from one workplace to the next, so they are not written here.
The owner names them on the Mac when running the audit (or keeps them in a local note on the Mac):

- additional repository roots beside `~/Code`
- the work runbook and its tier definitions
- the guardrail hooks file or folder
- the local credential file, if the work setup uses one

Check only whether each path exists, who can read it, and whether Git ignores it. Never open a
credential file. A row whose path is not named comes out as `MANUAL-CHECK`.

## Machine and layout

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MAC-1 | Machine | An operating system that still gets security updates | a supported Windows 11 build | one of the three newest macOS releases; raise the number here each autumn | employer | `sw_vers -productVersion` major version >= 15 | | |
| LAY-1 | Layout | Repositories live in one local folder | a `Code` folder under one development root | `~/Code` | owner | `test -d ~/Code` | | |
| LAY-2 | Layout | No repository folder is inside a synced folder | the development root is outside every synced folder | `~/Code`, and any other repository folder named by the owner, is outside iCloud Drive, OneDrive, Dropbox, Google Drive, and Box | owner | inspect the real paths of `~/Code` and any other repository roots; none lies under a synced folder | | |
| LAY-3 | Layout | A coordination board for the agents | a `Board` folder beside `Code`, with one folder per repository | `~/Board`, outside every repository and every synced folder | owner | `test -d ~/Board`, not inside a Git working tree, and not under a synced folder | | |

## Shell and packages

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SHL-1 | Shell | The login shell | PowerShell 7 with a profile | zsh | owner | `dscl . -read ~/ UserShell` ends in `/zsh` | | |
| SHL-2 | Shell | The shell sets up the package manager, the Node manager, and the navigation helper | the profile sets up `fnm` and `zoxide` | the startup files that zsh reads hold uncommented lines that set up Homebrew, `fnm`, and `zoxide` | owner | read `~/.zprofile` and `~/.zshrc` as text (never source them) for uncommented init lines for Homebrew, `fnm`, and `zoxide` | | |
| SHL-3 | Shell | A prompt theme | a prompt theme | `starship`, set up in the zsh startup files | owner | `command -v starship` and uncommented `starship init zsh` in zsh startup files read as text | | |
| SHL-4 | Shell | No secret value in a shell startup file | secrets are kept in the system's credential store | no startup file assigns a variable that is named like a secret | owner | scan zsh startup files for variable names like `TOKEN`, `SECRET`, `PASSWORD`, `API_KEY` without printing values | | |
| SHL-5 | Shell | `PATH` holds absolute folders only | the same | the same | owner | inspect `PATH` entries (or categories) and confirm no empty or relative entry | | |
| PKG-1 | Packages | A package manager | WinGet | Homebrew | owner | `command -v brew` or check `/opt/homebrew/bin/brew` (or `/usr/local/bin/brew`) | | |
| PKG-2 | Packages | The baseline comes from a reviewed list | a WinGet configuration file | every entry of `Brewfile.example` is installed by Homebrew; an entry installed another way shows as missing and is either removed from the Mac's copy of the Brewfile or recorded as an accepted difference | owner | `brew bundle check --verbose --file Brewfile.example` using `Brewfile.example` beside this file (or compare `brew list` with it) | | |
| PKG-3 | Packages | The platform's own developer tools | not needed for the baseline | Apple's command-line developer tools, or Xcode | owner | `xcode-select -p` returns a valid path | | |

## Runtimes and command-line tools

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RUN-1 | Runtimes and tasks | Python through `uv`, Node through `fnm`, repeated tasks through `just` | `uv`, `fnm`, and `just` | the same | owner | `command -v uv fnm just` finds all three | | |
| RUN-2 | Runtimes and tasks | Node comes from the Node manager | `fnm` provides `node`; each project pins its version | the same: `node` comes from `fnm`, or is not on `PATH` outside a project. A `node` from another version manager, Homebrew, or anywhere else is drift | owner | `command -v node` is either absent or resolves under fnm's path | | |
| RUN-3 | Runtimes and tasks | No second version manager | none | none of nvm, pyenv, asdf, mise, volta, rbenv, conda, SDKMAN, Rye, or Poetry | owner | check `PATH` and common install folders (`~/.nvm`, `~/.pyenv`, `~/.asdf`, `~/.volta`, `~/.rbenv`, `~/.sdkman`, etc.) for competing managers | | |
| CLI-1 | Command-line tools | The core tools | git, `gh`, `uv`, `fnm`, ripgrep, `just`, and VS Code | the same | owner | check `git`, `gh`, `uv`, `fnm`, `rg`, `just`, and VS Code (`code` or `/Applications/Visual Studio Code.app`) are present | | |
| CLI-2 | Command-line tools | The shell extras | fd, bat, fzf, jq, zoxide, eza, and a prompt theme | fd, bat, fzf, jq, zoxide, eza, and `starship` | owner | check `fd`, `bat`, `fzf`, `jq`, `zoxide`, `eza`, and `starship` are present | | |
| EDT-1 | Editors | The baseline editor | VS Code | VS Code | owner | `/Applications/Visual Studio Code.app` or `command -v code` | | |
| FNT-1 | Terminal | The terminal font | a Nerd Font | a Nerd Font is installed (recognized by font file name, however it was installed) | owner | check `~/Library/Fonts` and `/Library/Fonts` for a Nerd Font file | | |

## Git and secrets

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GIT-1 | Git | The right identity for the machine | the owner's personal identity | the work identity: a name is set, and the address is not one from a personal mail provider | owner | check `git config --global user.name` is set and `user.email` uses a work or no-reply domain (do not print the address in shared notes; note if identity lives only in an included file) | | |
| GIT-2 | Git | Credentials are kept by the system, never in a plain file | Git Credential Manager | the keychain helper, a credential manager, the GitHub tool, or none because SSH is used | owner | `git config --global credential.helper` is `osxkeychain`, `manager`, `gh`, or unset (never `store`) | | |
| GIT-3 | Git | Line endings follow each repository | no automatic conversion; each repository sets LF in `.gitattributes` | the same | owner | `git config --global core.autocrlf` is `false`, `input`, or unset | | |
| GIT-4 | Git | Only the machine's own accounts are signed in | personal accounts | work accounts only; no personal sign-in | owner | check whether `~/.config/gh/hosts.yml` exists without opening it; `manual: confirm that every signed-in host and account is a work one` | | |
| GIT-5 | Git | SSH keys are readable by their owner only | the same | the SSH folder and every private key are closed to other users | owner | if `~/.ssh` exists, `stat` confirms `700` on `~/.ssh` and `600` on private key files (never print key contents) | | |
| SEC-1 | Secrets | Secrets are kept in a protected store | the system's credential store | the keychain or the employer's vault; a local credential file, where the work setup uses one, is readable by its owner only and ignored by Git | owner | if a local credential file is named, check mode `600` and `git check-ignore` (never open it); `manual: confirm that no other secret is kept in a plain file` | | |

## Device management and security

These rows are the employer's. Report them and change nothing.

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MGT-1 | Security | Disk encryption | BitLocker, optional | FileVault is on | employer | `fdesetup status` reports FileVault is On | | |
| MGT-2 | Security | Protection against unsigned software | Defender is on | Gatekeeper is on | employer | `spctl --status` reports assessments enabled | | |
| MGT-3 | Security | Firewall | Windows Firewall is on | the macOS firewall is on. Where the employer's security product replaces it, the row shows drift and the administrator's answer is written in Decision | employer | `/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate` reports enabled | | |
| MGT-4 | Security | The system protects its own files | Secure Boot, optional | system integrity protection is on | employer | `csrutil status` reports enabled | | |
| MGT-5 | Management | What manages the device is known | not managed | the enrollment, this user's profiles, and the management and security products present are recorded | employer | `profiles status -type enrollment`, `profiles list` (without `sudo`), and list installed security/MDM apps | | |
| MGT-6 | Management | Daily work needs no administrator rights | a standard user who asks before elevating | as the employer set the account; recorded | employer | `id -Gn` shows whether the user is in the `admin` group | | |
| MGT-7 | Management | Settings the employer manages for each agent are known | none | for each agent, note where managed settings were found and which keys they set; settings found that could not be read leave the row open | employer | check system managed-setting paths and managed preference domains for Claude Code, Codex, Grok Build, Antigravity, and T3 Code; list key names only, never values | | |
| CON-1 | Containers | A container runtime for Linux services | Docker Desktop on Hyper-V | the runtime the employer licenses, or none | employer | record which container runtime app or CLI is installed (do not start a daemon) | | |
| NET-1 | Network | Proxy, certificate, and VPN settings are known | none | whatever the employer set, recorded so that each tool can be given the same settings | employer | list names (not values) of proxy/certificate env vars (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, `SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`, etc.) and installed VPN apps | | |
| BAK-1 | Backup | It is known what the backup covers | a backup that skips Git data, so an unpushed commit exists on the machine only | the employer's backup, whatever it covers; an unpushed commit still exists on the Mac only | employer | `tmutil destinationinfo` and check for installed backup agents; `manual: ask what the employer's backup covers` | | |

## Coding agents

The order is the order of use. T3 Code starts the others, so it is set up last.

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AGT-1 | Agents | Claude Code | installed | installed | owner | check `~/.local/bin/claude` or Homebrew cask `claude-code` (inspect files without running the agent) | | |
| AGT-2 | Agents | Codex | installed | installed | owner | check `~/.local/bin/codex`, Homebrew cask `codex`, or `/Applications/ChatGPT.app` | | |
| AGT-3 | Agents | Grok Build, formerly Cursor | installed | installed | owner | check `/Applications/Grok Build.app` or `/Applications/Cursor.app` | | |
| AGT-4 | Agents | Antigravity | installed | installed | owner | check `/Applications/Antigravity.app`, `/Applications/Antigravity IDE.app`, or `~/.local/bin/agy` | | |
| AGT-5 | Agents | T3 Code | installed | installed, after the agents it starts | owner | check `/Applications/T3 Code (Beta).app` or `~/.local/bin/t3` | | |
| AGT-6 | Agents | Each agent uses the right account | personal accounts | the account the employer approved for each agent, and no personal sign-in | owner | `manual: look at the account inside each agent; never open a sign-in file` | | |
| AGT-7 | Agents | T3 Code starts new work in a chosen permission mode | the product default, which is full access | a supervised mode (`approval-required` or `auto-accept-edits`) that the owner saved, and no managed policy overriding it. Where a managed policy sets it, record that difference; when the owner later chooses a wider mode, update the Mac's copy of this row | owner | read the default permission mode in `~/.t3/userdata/settings.json` and check whether a managed policy sets the permission mode | | |
| AGT-8 | Agents | T3 Code runs no background service | none | none until one is needed | owner | check `~/Library/LaunchAgents` for any T3 Code launch agent | | |
| AGT-9 | Agents | T3 Code's sharing settings follow a baseline | the owner's choice | remote access off, no account or link shared with another machine, usage data off, the preview tunnel and agent browser access off until one is needed | owner | `manual: look in the app's settings` | | |
| AGT-10 | Agents | Each agent keeps its settings in its usual folder | no variable moves an agent's folder | the same; if an environment variable moves an agent's folder, facts about the usual folder do not describe what the agent uses and must be checked by hand | owner | check env var names (not values) for agent folder overrides such as `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `T3CODE_HOME`, etc. | | |
| REV-1 | Review | A reviewer from a different model family | through T3 Code | two agents of different families are installed: by hand between them at first, through T3 Code later | owner | both Claude Code and Codex (or another second model family) are installed | | |

## Skills and policy

The rows about the skill library rely on three local records on the Mac. Without a selection file,
LIB-1 shows `DRIFT` and LIB-2 to LIB-4 are `NOT-APPLICABLE`.

- **Selection file:** one line per decision: `<agent> <skill> installed|skipped`, where `<agent>`
  is `claude-code`, `codex`, `grok-build`, or `antigravity`. Blank lines and `#` comment lines are
  ignored; put the source checkout and version in comment lines. Unreadable or contradictory lines
  leave the library rows `MANUAL-CHECK`.
- **Source checkout:** the fetched checkout the skills were copied from, used to compare each
  installed skill folder file by file.
- **Earlier baseline:** a prior inventory of skills already on the Mac, used to confirm nothing was
  removed.

```text
# source: agentarium-skills at commit <sha>
claude-code plan-work installed
codex plan-work installed
grok-build plan-work skipped
```

Antigravity can also read skills from extra folders listed in its settings. Note if any extra
folders are configured; if so, check those folders by hand before closing the library rows for
Antigravity.

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LIB-1 | Skill library | It is written down which skills are installed | a plugin installs the whole library | a selection file on the Mac holds one valid, unambiguous line per agent and skill, and its comments name the source and version | owner | read the selection file and verify every non-comment line parses cleanly with no conflicting entries | | |
| LIB-2 | Skill library | Every selected skill is in place | the same | each entry marked `installed` is present in a folder its agent reads | owner | check each `installed` skill directory exists under a skills folder that agent reads | | |
| LIB-3 | Skill library | Installed skills match their source | the plugin is built from the library | each installed skill is identical to the checkout it was copied from (none differs, none missing from source, none left uncompared; `NOT-APPLICABLE` if no source checkout is present) | owner | `diff -rq` each installed skill folder against the recorded source checkout | | |
| LIB-4 | Skill library | No library skill is installed unrecorded | the same | every skill from the offered library that an agent holds has an entry in the selection file | owner | compare skill folder names installed in each agent against the offered library and the selection file | | |
| LIB-5 | Skill library | No agent reads one skill name from two folders | one copy per agent | the same; the agents read each other's folders, so check each agent's search paths | owner | list skill names across every folder each agent reads (`~/.claude/skills`, `~/.agents/skills`, `~/.codex/skills`, `~/.cursor/skills`, `~/.gemini/config/skills`, `~/.gemini/antigravity-cli/skills`, `~/.gemini/skills`) and check for duplicates per agent | | |
| LIB-6 | Skill library | Nothing that was on the Mac before has gone | not applicable | every skill from an earlier inventory is still present (an incomplete or unrecognized earlier record leaves the row `MANUAL-CHECK`) | owner | compare current installed skill names per agent with the earlier inventory | | |
| LIB-7 | Skill library | Roles | the library's roles in each agent | none at first; added later, and only where no existing skill is displaced | owner | `n/a: not installed in the first phase` | | |
| POL-1 | Shared policy | Claude Code holds the policy block | the home policy block | the block of `policy-template.md`, once and unchanged | owner | compare the block between markers in `~/.claude/CLAUDE.md` with `policy-template.md` beside this file, line by line | | |
| POL-2 | Shared policy | Codex holds the policy block | the home policy block | the same block | owner | compare the block between markers in `~/.codex/AGENTS.md` with `policy-template.md` beside this file, line by line | | |
| POL-3 | Shared policy | Antigravity holds the policy block | the home policy block | the same block | owner | compare the block between markers in `~/.gemini/GEMINI.md` with `policy-template.md` beside this file, line by line | | |
| POL-4 | Shared policy | Grok Build holds the policy block | in its user rules, entered by hand | the same: it has no instruction file, so the block is pasted into its user rules | owner | `manual: its user rules are kept inside the app; look there` | | |

## What the work setup already has

Where the Mac is ahead of the Windows machine, the row protects what is there.

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WRK-1 | Work governance | Guardrail hooks stay in place | none | the hooks named by the owner exist | owner | check the named hooks path exists | | |
| WRK-2 | Work governance | Connectors to work systems stay as they are | personal connectors only | each agent's connectors are recorded so a later audit shows changes; T3 Code gets no second copy of one | owner | print server names only from each agent's MCP config file, never the file or any value in it (for JSON, only the keys of the servers object, using `jq` with its `keys` function; for TOML, the table headers only, such as `grep '^\[mcp_servers\.' <file>`) | | |
| WRK-3 | Work governance | The runbook's tiers decide what an agent may do | the home runbook | the work runbook and its tier definitions exist where the owner says | owner | check the named runbook and tier-definition paths exist | | |

## Upkeep

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BGD-1 | Background | It is known what starts by itself | reviewed every quarter | this user's launch agents are listed | owner | list filenames in `~/Library/LaunchAgents` | | |
| NET-2 | Network | Development services listen on this machine only | bound to `127.0.0.1` | the same; macOS services of its own also listen, so a person reads the list | owner | `lsof -nP -iTCP -sTCP:LISTEN` for user processes; `manual: confirm that no development service binds beyond loopback` | | |
| BAK-2 | Backup | A restore has been tried | every quarter | as far as the employer's backup allows | owner | `manual: ask when a restore was last tried` | | |
| MNT-1 | Maintenance | Regular upkeep | a weekly upkeep skill | by hand, from the upkeep list at the end of this file | owner | `manual: follow the upkeep list` | | |
| VER-1 | Verification | The machine is checked against a list | a verification script | this checklist, reviewed monthly and after an upgrade | owner | met whenever this audit runs | | |

## What does not carry over

| Id | Area | Capability | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NA-1 | GPU | Work on an NVIDIA GPU | a native NVIDIA driver and a framework check | none | owner | `n/a: a Mac has no NVIDIA GPU` | | |
| NA-2 | Linux | Work that needs Linux | CI or a remote Linux host | the employer's CI | employer | `n/a: decided by the employer's CI, not by this Mac` | | |
| NA-3 | Windows only | Developer Mode, long paths, no WSL, script execution policy, Hyper-V | set as the Windows guide says | no equivalent | owner | `n/a: Windows settings` | | |
| INT-1 | Interaction | Keyboard, windows, taskbar, launcher, and terminal behavior | see the interaction contract | see the interaction contract | owner | `n/a: checked by the interaction contract` | | |

## Upkeep list

Until a skill does this on the Mac, it is done by hand.

**Every week**

- Look at what Homebrew and each agent want to update, and read the release notes before a major
  version.
- Check whether a newer version of the skills' source has been written down. If so, copy the
  changed skills again and compare the installed copies with that source.
- Close finished posts on the board, and remove worktrees whose work is merged.

**Every month**

- Run the audit again across both layers (this checklist and the interaction contract), and review
  the differences that were accepted earlier.
- Export any key, window, or terminal setting that changed, and read the export before storing it.
- Read T3 Code's release notes before taking its next version.

**After a change**

A macOS upgrade, a major version of an agent or of a keyboard or window utility, or a change in the
employer's policy: run the audit again and try the keyboard and window actions by hand. A tool or a
provider the employer has not approved is a question for the employer first.
