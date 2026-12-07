---
layout: default
title: Notepad++
permalink: /notepad-plus-plus/
---

# Notepad++

Notepad++ regular-expression procedures for editing command and documentation files.

> **Scope:** Procedures use Notepad++ **Replace** with **Search Mode: Regular expression**.

## Remove Comment Lines

Remove all lines beginning with `#`, including their trailing line breaks.

1. Press `Ctrl + Home` to move to the beginning of the document.
2. Press `Ctrl + H` to open **Replace**.
3. Enter:

   | Field | Value |
   |---|---|
   | **Find what** | `^#.*\R` |
   | **Replace with** | Leave empty |
   | **Search Mode** | `Regular expression` |

4. Select **Replace All**.

> **Note:** This matches comment lines whose first character is `#`. It does not remove comments preceded by spaces or tabs.

## Remove `sudo` from the Beginning of Lines

Use one of the following procedures depending on whether leading indentation should remain.

### Preserve Leading Indentation

Use this option to remove `sudo` while keeping existing leading spaces or tabs.

1. Press `Ctrl + Home`.
2. Press `Ctrl + H`.
3. Enter:

   | Field | Value |
   |---|---|
   | **Find what** | `^(\s*)sudo\b\s*` |
   | **Replace with** | `\1` |
   | **Search Mode** | `Regular expression` |

4. Select **Replace All**.

How it works:

- `^` matches the beginning of the line.
- `(\s*)` captures leading spaces or tabs as group `1`.
- `sudo\b` matches `sudo` as a complete word.
- The final `\s*` removes spaces after `sudo`.
- `\1` restores the original indentation.

Example:

```text
    sudo dnf update
```

Becomes:

```text
    dnf update
```

### Remove `sudo` and Leading Indentation

Use this option to remove `sudo`, spaces or tabs before it, and spaces after it so the remaining command starts at the left margin.

1. Press `Ctrl + Home`.
2. Press `Ctrl + H`.
3. Enter:

   | Field | Value |
   |---|---|
   | **Find what** | `^\s*sudo\b\s*` |
   | **Replace with** | Leave empty |
   | **Search Mode** | `Regular expression` |

4. Select **Replace All**.

How it works:

- `^` matches the beginning of the line.
- `\s*` matches leading spaces or tabs without capturing them.
- `sudo\b` matches `sudo` as a complete word.
- The final `\s*` removes spaces after `sudo`.
- An empty replacement removes all matched content.

Example:

```text
    sudo dnf update
```

Becomes:

```text
dnf update
```

## Safety Note

Both `sudo` patterns use the `^` anchor, so they affect `sudo` only when it is the first command on a line. They do not match `sudo` in the middle of a command or in a comment, for example:

```text
# Run with sudo when required
echo "sudo is not needed in this root shell"
```
