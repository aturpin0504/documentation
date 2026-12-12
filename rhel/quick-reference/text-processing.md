---
layout: default
title: Text Processing
parent: Quick Reference
grand_parent: RHEL
nav_order: 3
---

# Text Processing

Text viewing, filtering, editing, and stream-processing tools for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell.

## Text Viewing

| Task | Command |
|---|---|
| Page a file | `less /etc/passwd` |
| Display a file; include line numbers | `cat /etc/passwd`; `cat -n /etc/hosts` |
| Display multiple files | `cat file1 file2` |
| First 10, 5, or 20 lines | `head /etc/passwd`; `head -n 5 /etc/passwd`; `head -n 20 file.txt` |
| Specific line | `sed -n '11p' /etc/passwd` |
| Last 10, 5, or 20 lines | `tail /etc/passwd`; `tail -n 5 /etc/passwd`; `tail -n 20 file.txt` |
| Follow a file; continue following after rotation | `tail -f /var/log/messages`; `tail -F /var/log/messages` |
| Display current-boot journal; follow journal entries | `journalctl -b`; `journalctl -f` |

{: .tip }
> Use `less` rather than `cat` for large files. Exit `less` with `q`; stop `tail -f`, `tail -F`, or `journalctl -f` with `Ctrl-c`.
>
> `/var/log/messages` exists only when `rsyslog` or another logging configuration writes to it. Use `journalctl` when logs are retained only in the systemd journal.

### `less` Navigation

| Key | Action |
|---|---|
| `Space` or `Page Down` / `b` or `Page Up` | Page down / up |
| `g` / `G` | Beginning / end of file |
| `/text` / `?text` | Search forward / backward |
| `n` / `N` | Next / previous match |
| `q` | Quit |

## Count, Extract, Sort, and Deduplicate

### `wc`

| Task | Command |
|---|---|
| Count lines, words, and bytes | `wc /etc/passwd` |
| Count lines, words, bytes, or characters only | `wc -l /etc/passwd`; `wc -w /etc/passwd`; `wc -c /etc/passwd`; `wc -m /etc/passwd` |

### `cut`

`cut` extracts fixed character positions or delimiter-separated fields.

| Task | Command |
|---|---|
| Extract fields 1; 1 and 3; 1 through 3; or 1 and 7 from `/etc/passwd` | `cut -d : -f 1 /etc/passwd`; `cut -d : -f 1,3 /etc/passwd`; `cut -d : -f 1-3 /etc/passwd`; `cut -d : -f 1,7 /etc/passwd` |
| Extract CSV fields 2–4 | `cut -d , -f 2-4 data.csv` |
| Extract characters 1–5 or 1–10 | `cut -c 1-5 /etc/passwd`; `cut -c 1-10 file.txt` |

{: .note }
> `cut` treats each delimiter character independently and works best with consistently delimited input, such as `/etc/passwd` or simple CSV files. For variable whitespace or tab-separated columns, such as `ls -l`, `ps`, or `df -h`, use `awk`.

### `sort` and `uniq`

| Task | Command |
|---|---|
| Alphabetic, numeric, or reverse sort | `sort names.txt`; `sort -n numbers.txt`; `sort -r names.txt` |
| Sort field 3 using `:`; sort it numerically | `sort -t : -k 3,3 /etc/passwd`; `sort -t : -k 3,3n /etc/passwd` |
| Sort CPU usage, highest first | <code>ps aux &#124; sort -k 3,3nr</code> |
| Sort `/etc/passwd` usernames | <code>cut -d : -f 1 /etc/passwd &#124; sort</code> |
| Sort human-readable directory sizes, largest first | <code>du -sh -- * &#124; sort -hr</code> |
| Sort and remove duplicates | `sort -u names.txt` |
| Count and rank the 10 most frequent lines | <code>sort access.log &#124; uniq -c &#124; sort -nr &#124; head -n 10</code> |

> **Note:** `uniq` recognizes only adjacent duplicates. Sort input before `uniq -c` unless duplicates are already grouped.

## `grep`: Search and Filter

Use `grep` to filter command output or files to lines matching a pattern.

| Task | Command |
|---|---|
| Find lines containing, starting with, or ending with text | `grep "root" /etc/passwd`; `grep "^root" /etc/passwd`; `grep "bash$" /etc/passwd` |
| Case-insensitive search; exclude matching lines | `grep -i "text" file`; `grep -v "^#" file` |
| Search recursively; ignore binary files | `grep -r "text" /etc`; `grep -rI "text" /etc` |
| Search multiple patterns | `grep -e "root" -e "linda" /etc/passwd` |
| Show 5 lines after or before a match | `grep -A 5 "pattern" file`; `grep -B 5 "pattern" file` |
| Show 3 lines before and after a match | `grep -C 3 "panic" /var/log/messages` |
| Show line numbers; count matching lines | `grep -n "Port" /etc/ssh/sshd_config`; `grep -c "pattern" file` |
| Show matching filenames only | `grep -l "pattern" file1 file2` |
| Match whole words only | `grep -w "root" /etc/passwd` |
| Use extended regular expressions | <code>grep -E "error&#124;fail&#124;crit" /var/log/messages</code> |
| Search literal text | `grep -F "literal.text[1]" file` |
| Exclude comments and blank lines | `grep -v -e "^#" -e "^$" file` |

### Common `grep` Options

| Option | Description |
|---|---|
| `-i` / `-v` | Case-insensitive matching / exclude matching lines |
| `-r` / `-I` | Recursive search / treat binary files as non-matching |
| `-e` | Specify one or more patterns |
| `-A n` / `-B n` / `-C n` | Show `n` lines after / before / before and after a match |
| `-n` / `-c` / `-l` | Show line numbers / count matches / show matching filenames |
| `-w` | Match whole words only |
| `-E` / `-F` | Extended regular expressions / fixed-string matching |

## Regular Expressions

`grep` uses **basic regular expressions** by default. Use `grep -E` for extended syntax.

### Basic Regular Expressions

| Expression | Meaning |
|---|---|
| `^text` / `text$` | Line starts / ends with `text` |
| `.` | Any single character |
| `[abc]` / `[^abc]` | One of `a`, `b`, or `c` / any character except them |
| `[0-9]` / `[[:digit:]]` | Any digit / locale-aware digit class |
| `[[:alpha:]]` | Locale-aware alphabetic character class |
| `*` | Zero or more occurrences of the preceding expression |
| `\{2\}` / `\{1,3\}` | Exactly two / one through three occurrences of the preceding expression |

### Extended Regular Expressions

Use with `grep -E`.

| Expression | Meaning |
|---|---|
| `?` / `+` / `*` | Zero or one / one or more / zero or more occurrences of the preceding expression |
| <code>a&#124;b</code> | Match `a` or `b` |
| `(text)` | Group an expression |
| `{2}` / `{1,3}` | Exactly two / one through three occurrences of the preceding expression |
| <code>error&#124;fail&#124;crit</code> | Match `error`, `fail`, or `crit` |

## `sed`: Stream Editing and Find/Replace

Use `sed` to select, replace, or delete text without opening an editor. Without `-i`, it does **not** modify the source file; it writes processed output to STDOUT.

| Task | Command |
|---|---|
| Print line 5, lines 1–5, or lines 10–20 | `sed -n '5p' /etc/passwd`; `sed -n '1,5p' /etc/passwd`; `sed -n '10,20p' /var/log/messages` |
| Replace the first or all occurrences per line | `sed 's/old/new/' file`; `sed 's/old/new/g' file` |
| Preview a replacement | `sed 's/old/new/g' file` |
| Save edited output separately | `sed 's/old/new/g' file > file-new` |
| Edit in place; create a `.bak` backup | `sed -i 's/old/new/g' file`; `sed -i.bak 's/old/new/g' file` |
| Use an alternate delimiter for paths | <code>sed 's&#124;/var/www/html&#124;/srv/www&#124;g' httpd.conf</code> |
| Delete line 2; delete line 2 and lines 20–25 | `sed -i '2d' file`; `sed -i '2d;20,25d' file` |
| Remove comments and blank lines from output | `sed -e '/^#/d' -e '/^$/d' file` |

### Safer File-Editing Workflow

Preview, save, compare, then replace:

```bash
# Preview changes, write to a temporary file, and review the diff
sed 's/old/new/g' file
sed 's/old/new/g' file > file-new
diff -u file file-new

# Back up original, overwrite in place, and remove temporary file
cp -a file file.bak
cat file-new > file
rm -f file-new
```

> **Note:** `cat file-new > file` preserves the original file's ownership, mode, and existing SELinux context. Use from the root shell only when the target needs administrative access.
>
> **Warning:** Do not redirect `sed` output to the input file; the shell can truncate it before `sed` reads it:
>
> ```bash
> # Incorrect
> sed 's/old/new/g' file > file
> ```
>
> **Recommendation:** For routine changes requiring rollback, use:
>
> ```bash
> # Edit in place while saving a .bak backup
> sed -i.bak 's/old/new/g' file
> ```
>
> This modifies `file` and keeps the original as `file.bak`.

## `awk`: Columns and Fields

Use `awk` for variable whitespace/tab-separated data or filtering based on field values.

| Reference | Meaning |
|---|---|
| `$0` | Entire line |
| `$1`, `$2`, `$3`, and so on | First, second, third, and subsequent fields |
| `$NF` / `NF` | Last field / number of fields in the current line |
| `NR` | Current input line number |

| Task | Command |
|---|---|
| Print column 4; columns 1 and 5 | `awk '{ print $4 }' file`; `awk '{ print $1, $5 }' file` |
| Print fields 1 and 7 using `:` | `awk -F : '{ print $1, $7 }' /etc/passwd` |
| Print a field when a pattern matches | `awk -F : '/user/ { print $4 }' /etc/passwd` |
| Show accounts with UID 1000 or greater | `awk -F : '$3 >= 1000 { print $1, $3 }' /etc/passwd` |
| Print the last field | `awk '{ print $NF }' file.txt` |
| Sum first-column values | `awk '{ sum += $1 } END { print sum }' numbers.txt` |
| Display root file system and usage percentage | <code>df -P / &#124; awk 'NR == 2 { print $1, $5 }'</code> |
| Display selected failed-SSH-login fields | `awk '/Failed password/ { print $1, $2, $3, $11 }' /var/log/secure` |

> **Note:** `awk` uses whitespace as its default separator. Use `-F <delimiter>` for known delimiters such as `:` in `/etc/passwd` or `,` in CSV files.

## `grep` vs. `sed` vs. `awk`

| Tool | Primary Job | Think of It As |
|---|---|---|
| `grep` | Find matching lines | “Show lines containing `error`.” |
| `sed` | Modify text in a stream or file | “Replace `foo` with `bar`, or delete lines.” |
| `awk` | Process fields, columns, and conditions | “Split into columns, filter values, and print fields.” |

## Editing Files with `vi`

`vi` is a vi-compatible editor with two primary modes:

- **Normal mode:** Default mode for navigation, deletion, copying, searches, and commands.
- **Insert mode:** Used to type text.

| Task | Command |
|---|---|
| Open in the default vi-compatible editor | `vi filename` |
| Open in Vim, when installed | `vim filename` |

> **RHEL 10 note:** `vi` starts the minimal editor from `vim-minimal`, even when `vim-enhanced` is installed. Use `vim` when full Vim functionality is needed.

### Insert Mode

| Key | Action |
|---|---|
| `i` / `a` | Insert before / after cursor |
| `o` | Open a line below and enter Insert mode |
| `Esc` | Return to Normal mode |

### Common Normal-Mode Commands

| Key | Action |
|---|---|
| `dd` / `yy` / `p` | Delete line / yank line / paste below |
| `u` / `Ctrl-r` | Undo / redo |
| `v` | Visual mode |
| `gg` / `G` | First / last line |
| `^` / `$` | First nonblank character / end of line |
| `/text` / `?text` | Search forward / backward |
| `n` / `N` | Next / previous search result |

### Ex Commands

Enter from Normal mode with `:`.

| Task | Command |
|---|---|
| Save; save as | `:w`; `:w filename` |
| Quit; quit without saving | `:q`; `:q!` |
| Save and quit | `:wq` or `:x` |
| Replace all occurrences | `:%s/old/new/g` |
| Show or hide line numbers | `:set number` or `:set nu`; `:set nonumber` or `:set nonu` |
| Run a shell command | `:!command` |

## Important Tips

- Use `less` for large files, `tail -F` for logs that can rotate, and `journalctl` when logs are not written under `/var/log`.
- Use `awk`, not `cut`, for variable-whitespace input.
- Use `grep -F` for literal text and `grep -E` for extended regular expressions, including alternation with <code>&#124;</code>.
- Test `sed` without `-i` before in-place editing; use `sed -i.bak` when a rollback copy is needed.
- Use `vi` for universally available basic editing and `vim` when full Vim features are required.
- Use `man <command>` for installed syntax and options.

## References

| Topic | Reference |
|---|---|
| RHEL 8 documentation | [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/) |
| RHEL 9 documentation | [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/) |
| RHEL 10 documentation | [Red Hat Enterprise Linux 10 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/) |
| GNU Coreutils | [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/) |
| GNU `sed` | [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html) |
| GNU `awk` | [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/) |
| Pagers & viewing | `man less`; `man cat`; `man head`; `man tail` |
| Counting, cutting, sorting | `man wc`; `man cut`; `man sort`; `man uniq` |
| Searching & stream editing | `man grep`; `man sed`; `man awk` |
| Text editors | `man vi`; `man vim` |
| Journal logs | `man journalctl` |
