---
layout: default
title: Essential CLI Tools
parent: Quick Reference
grand_parent: RHEL
nav_order: 1
---

# Essential Command-Line Tools

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators are normally in `wheel` and begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell. Do not prepend routine commands with `sudo` after entering that shell.

## Administrative Sessions

| Task | Command |
|---|---|
| Start a root login shell | `sudo -i` |
| Verify the effective account | `whoami` |
| Exit the root shell | `exit` |

Expected `whoami` output:

```text
root
```

## Command Syntax and Help

| Task | Command |
|---|---|
| General syntax | `command [options] [arguments]` |
| Example | `ls -l /etc` |
| Locate a command in `PATH` | `command -v ls` |
| Identify an alias, builtin, function, or executable | `type ls` |
| List all matching commands in `PATH` | `type -a ls` |
| Display supported command help | `<command> --help` |
| Display a manual page | `man <command>` |
| Search installed man-page names/descriptions | `man -k <keyword>` or `apropos <keyword>` |
| Rebuild the local man-page index | `mandb` |
| Display GNU Info documentation | `info <command>` |
| Display a specific manual-page section | `man <section> <command>` |
| Display Bash builtin help | <code>help &lt;builtin&gt;</code> |

> **Note:** Square brackets in documentation usually indicate optional values. Do not type them unless explicitly required.

Examples:

```bash
# View manual pages and search by keyword
man systemctl
man 5 sshd_config
man -k firewall
apropos filesystem
```

### Man Page Navigation

| Key | Action |
|---|---|
| `Space` or `Page Down` | Forward one page |
| `b` or `Page Up` | Back one page |
| `g` / `G` | Beginning / end |
| `/pattern` | Search forward |
| `n` / `N` | Next / previous match |
| `q` | Quit |

## Command History

| Task | Command |
|---|---|
| Display history | `history` |
| Search displayed history | <code>history &#124; grep -i &lt;pattern&gt;</code> |
| Interactive history search | `Ctrl-r` |
| Re-run a command by number | <code>!&lt;number&gt;</code> |
| Delete a specific in-memory history entry | <code>history -d &lt;entry_number&gt;</code> |
| Clear in-memory history | `history -c` |
| Write in-memory history to the history file | `history -w` |

> **Warning:** <code>!&lt;number&gt;</code> immediately executes the selected command. Review the number with `history` first.  
> **Warning:** After using <code>history -d &lt;entry_number&gt;</code>, run `history -w` to persist the deletion to the history file for the account running the current shell.  
> **Warning:** `history -c` followed by `history -w` can permanently remove entries from that account’s history file. Use only when authorized and permitted by retention requirements.  
> **Note:** Under this guide’s normal administrative workflow, commands run after `sudo -i` affect root’s Bash history file, typically `/root/.bash_history`. Commands run before `sudo -i` affect the invoking user’s history file.  
> **Note:** Other open Bash sessions for the same account may write previously retained entries back to the history file when they exit. If applicable, close those sessions or remove the entry from each session.

## I/O Redirection, Pipes, and Pagers

| Redirector | Description |
|---|---|
| `>` or `1>` | Redirect STDOUT; overwrite the destination |
| `>>` or `1>>` | Redirect STDOUT; append to the destination |
| `2>` / `2>>` | Redirect STDERR; overwrite / append |
| `2>&1` | Send STDERR to STDOUT's destination |
| `<` | Redirect STDIN from a file |
| <code>&#124;</code> | Send one command's STDOUT to another command's STDIN |

| Task | Command |
|---|---|
| Write text to a file (overwrite) | `printf '%s\n' "example output" > output.txt` |
| Append text to a file | `printf '%s\n' "additional output" >> output.txt` |
| Discard STDERR | `ls /does-not-exist 2> /dev/null` |
| Redirect STDOUT and STDERR to one file | `ls /etc /does-not-exist &> command.log` |
| Save STDOUT and discard STDERR | `ls /etc /does-not-exist > output.txt 2> /dev/null` |
| Append STDOUT and STDERR to one file | `ls /etc /does-not-exist &>> command.log` |
| Page command output | <code>ls -la /etc &#124; less</code> |
| Page a file | `less /etc/passwd` |
| Find processes by name | `pgrep -a <process-name>` |
| Page current-boot journal output | <code>journalctl -b &#124; less</code> |
| Search command output | <code>&lt;command&gt; &#124; grep -i &lt;pattern&gt;</code> |


> **Bash shorthand:** `&> file` overwrites a file with both STDOUT and STDERR; `&>> file` appends both. `> file 2>&1` is equivalent but unnecessary for this Bash-only reference.  
> **Tip:** Prefer `pgrep -a <process-name>` to `ps ... | grep ...` when only locating a process by name.

### `printf` Formatted Text

`printf` is a Bash builtin that writes formatted text to STDOUT. Use `>` or `>>` to redirect that output to a file.

Syntax: `printf '<format>' [argument]...`

`%s` writes an argument as text, and `\n` writes a newline. Use a fixed format string and pass variables as separate arguments:

`printf '%s\n' "$variable"`

> **Tip:** Avoid `printf "$variable\n"`. If the variable contains `%`, `printf` can interpret it as a format specification.

## Environment Variables and Shell Configuration

| Task | Command |
|---|---|
| List exported variables | `printenv` |
| Display one exported variable | `printenv PATH` |
| Display a shell-expanded variable | `echo "$PATH"` |
| Display a shell variable definition | `declare -p <variable>` |

`printenv` displays exported variables; use `echo "$VARIABLE"` for the value expanded by the current shell.

### Global Variables and `PATH`

For system-wide login-shell variables, create a `.sh` file in `/etc/profile.d/` rather than editing `/etc/profile`. This separates local configuration from operating system-managed files.

`PATH` is a colon-separated directory list searched when a command is entered without its full path. For example, adding `/opt/<application>/bin` lets users run:

```bash
<command>
```

instead of:

```bash
/opt/<application>/bin/<command>
```

| Task | Command or value |
|---|---|
| Edit a global profile drop-in | `vi /etc/profile.d/custom_env.sh` |
| Set a global variable | `export MY_GLOBAL_VAR="value"` |
| Append to `PATH` | `export PATH="$PATH:/opt/<application>/bin"` |
| Prepend to `PATH` | `export PATH="/opt/<application>/bin:$PATH"` |
| View `PATH` | `echo "$PATH"` |
| Confirm a command location | `command -v <command>` |
| List matching commands | `type -a <command>` |
| Recommended owner | `root:root` |
| Recommended mode | `0644` |

Example `/etc/profile.d/custom_env.sh`:

```bash
# /etc/profile.d/custom_env.sh
export MY_GLOBAL_VAR="value"
export PATH="$PATH:/opt/<application>/bin"
```

Apply ownership, mode, and the default SELinux context:

```bash
# Set ownership, permissions, and SELinux context
chown root:root /etc/profile.d/custom_env.sh
chmod 0644 /etc/profile.d/custom_env.sh
restorecon -v /etc/profile.d/custom_env.sh
```

The file must be readable by users whose login shells source `/etc/profile`; mode `0644` lets `root` modify it while others can read it. Start a new login session to apply changes, or test in the current Bash shell:

```bash
# Load in the current shell and verify resolution
source /etc/profile.d/custom_env.sh
command -v <command>
```

> **Recommended `PATH` order:** Append trusted third-party directories to preserve standard RHEL command precedence:
>
> ```bash
> export PATH="$PATH:/opt/<application>/bin"
> ```
>
> **When to prepend:** Prepend only when intentionally overriding an existing command. Check first:
>
> ```bash
> type -a <command>
> ```
>
> **Security:** Add only trusted, administrator-controlled directories. Do not add writable locations such as `/tmp`, a user's Downloads directory, or `.`, especially at the beginning of `PATH`.

### Shell Configuration Files

| File | Purpose |
|---|---|
| `/etc/profile` | System-wide login-shell configuration |
| `/etc/profile.d/*.sh` | System-wide login-shell drop-ins |
| `/etc/bashrc` | System-wide interactive Bash configuration |
| `~/.bash_profile` | Per-user Bash login-shell configuration |
| `~/.bashrc` | Per-user interactive Bash configuration |
| `~/.bash_history` | Per-user Bash history |
| `~/.bash_logout` | Actions when a Bash login shell exits |

Execute a changed configuration file in the current shell with `source` or `.`:

```bash
# Reload ~/.bashrc in the current session
source ~/.bashrc
. ~/.bashrc
```

> **Caution:** `source` executes every command in the file with the current shell's permissions and environment. Review the file first.

## Console Commands

| Task | Command |
|---|---|
| Current username | `whoami` |
| Logged-in users and sessions | `who` |
| Logged-in users and activity | `w -u` |
| Your user ID and groups | `id` |
| A user's identity and groups | `id <username>` |
| Your group names only | `id -Gn` |
| A user's group names only | `id -Gn <username>` |
| Current terminal device | `tty` |
| Current working directory | `pwd` |
| Static hostname | `hostnamectl --static` |

## Root Access and `wheel`

Authorized local administrators normally use `wheel` membership for full administrative access through `sudo`. Active Directory (AD) users and groups can receive equivalent access through a sudoers drop-in, but that does not make them literal members of the local `wheel` group.

| Task | Command |
|---|---|
| Start a root login shell | `sudo -i` |
| Verify the effective user | `whoami` |
| Display local `wheel` membership | `getent group wheel` |
| Check a local user's groups | `id <username>` |
| Add a local user to `wheel` | `usermod -aG wheel <username>` |
| Remove a local user from `wheel` | `gpasswd -d <username> wheel` |
| End a user's sessions after a group change | `loginctl terminate-user <username>` |

> **Note:** A local user added to `wheel` must log out and back in before the new membership applies to a normal login session.

### `wheel` Sudoers Policy

The following rule lets local `wheel` members run commands as any user or group:

```sudoers
%wheel ALL=(ALL) ALL
```

Check for the rule:

```bash
grep -E '^[[:space:]]*%wheel' /etc/sudoers
```

Edit the main policy only when necessary:

```bash
visudo
```

> **Warning:** Do not use `NOPASSWD` unless explicitly required by approved organizational policy. Password prompts provide an additional privileged-execution control.

### Active Directory Sudo Access

Use the identity format returned by `getent`.

```bash
# Verify AD user and group resolution
getent passwd '<ad-user>@<ad-domain>'
getent group '<ad-group>@<ad-domain>'
```

Examples:

```bash
# Example AD user and group lookup
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'
```

| Principal | Rule format |
|---|---|
| AD user with full access | `"<ad-user>@<ad-domain>" ALL=(ALL) ALL` |
| AD group with full access | `"%<ad-group>@<ad-domain>" ALL=(ALL) ALL` |
| AD group containing spaces | `"%Linux Server Admins@ad.example.com" ALL=(ALL) ALL` |

Example `/etc/sudoers.d/ad_admins`:

```sudoers
# Active Directory user
"jdoe@ad.example.com" ALL=(ALL) ALL

# Active Directory group
"%Linux Server Admins@ad.example.com" ALL=(ALL) ALL
```

Validate and review:

```bash
# Validate drop-in syntax and effective sudo privileges
visudo -c -f /etc/sudoers.d/ad_admins
sudo -l -U 'jdoe@ad.example.com'
```

> **Recommended approach:** Grant approved AD administrator groups full access rather than duplicating rules for individual accounts. Manage membership in AD, then permit group members to run `sudo -i`.
>
> **Offline operation:** AD identity resolution on disconnected hosts depends on available SSSD cache data. Confirm resolution with `getent` before changing sudoers policy.

### Sudoers Drop-Ins

Use `/etc/sudoers.d/` for local exceptions or supplemental policy. Always use `visudo` to edit and validate sudoers files.

| Task | Command |
|---|---|
| Edit main sudoers policy | `visudo` |
| Create or edit a drop-in | `visudo -f /etc/sudoers.d/<filename>` |
| Validate all sudoers policy | `visudo -c` |
| Validate one drop-in | `visudo -c -f /etc/sudoers.d/<filename>` |

{: .warning }
> **`/etc/sudoers.d/` naming and permissions**
>
> - Do not use periods (`.`) or a trailing tilde (`~`) in filenames.
> - Use descriptive names with underscores or hyphens, such as `ad_admins` or `50_ad_admins`.
> - Manually created or copied files must be owned by `root:root` and mode `0440`.

```bash
# Set ownership, permissions, and validate all sudoers files
chown root:root /etc/sudoers.d/ad_admins
chmod 0440 /etc/sudoers.d/ad_admins
visudo -c
```

## Power Management

{: .warning }
> Power-management actions can interrupt users, services, and remote administration. Confirm maintenance-window, notification, and change-control requirements first.

| Task | Command |
|---|---|
| Reboot immediately | `systemctl reboot` |
| Power off immediately | `systemctl poweroff` |
| Halt without powering off | `systemctl halt` |
| Schedule a reboot | `shutdown -r +<minutes> "<message>"` |
| Reboot in 15 minutes | `shutdown -r +15 "Scheduled maintenance reboot in 15 minutes"` |
| Cancel a scheduled shutdown or reboot | `shutdown -c` |

## `tmux` Terminal Multiplexer

Use `tmux` to keep long-running commands active across SSH disconnects or idle timeouts. Most keyboard commands begin with `Ctrl-b`.

| Task | Command |
|---|---|
| Install `tmux` | `dnf install -y tmux` |
| Start an unnamed session | `tmux` |
| Start a named session | `tmux new-session -s <session-name>` |
| List sessions | `tmux ls` |
| Reattach to a session | `tmux attach -t <session-name>` |
| Detach without stopping commands | `Ctrl-b d` |
| Terminate a session | `tmux kill-session -t <session-name>` |

```bash
# Install tmux and start a named session
dnf install -y tmux
tmux new-session -s scap-scan
```

Detach with `Ctrl-b d`, then reconnect:

```bash
tmux attach -t scap-scan
```

> **Package availability:** `tmux` must be available through enabled repositories synchronized and made available by Satellite or another approved internal repository source. Where Content Views are used, confirm the applicable Content View includes the package before changing host configuration.
>
> **Note:** Use `dnf` on RHEL 8–10. Managed systems obtain packages and metadata only from enabled approved internal repositories; do not assume direct internet access.

## References

- [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/)
- [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Red Hat Enterprise Linux 10 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/)
- [Red Hat Enterprise Linux 10: Managing software with the DNF tool](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_software_with_the_dnf_tool/)
- [Red Hat Enterprise Linux 9: Managing sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-sudo-access_configuring-basic-system-settings)
- `man bash`
- `man man`
- `man apropos`
- `man mandb`
- `man sudo`
- `man sudoers`
- `man visudo`
- `man systemctl`
- `man shutdown`
- `man tmux`
- `help printf`
