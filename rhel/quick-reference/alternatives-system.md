---
layout: default
title: Alternatives
parent: Quick Reference
grand_parent: RHEL
nav_order: 23
---

# Alternatives Management

Manage interchangeable command implementations with `alternatives`, including RHEL OpenJDK selection and Elastic Stack considerations.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Run system-wide alternatives, package, and service changes from the root shell after `sudo -i`.  
> **Content source:** Install packages from approved Satellite repositories. Do not assume direct internet access.  
> **Application policy:** Validate application compatibility, approved Java versions, and maintenance requirements before changing system-wide command selections.

## Overview

The `alternatives` system manages symbolic-link groups for commands with multiple installed implementations.

```text
/usr/bin/java → /etc/alternatives/java → selected Java implementation
```

An alternatives group can include:

- A **master link**, such as `/usr/bin/java`.
- One or more implementation targets.
- Optional **slave links** that change with the selected master.
- A selection mode:
  - **Auto mode:** Selects the highest-priority registered alternative.
  - **Manual mode:** Retains the administrator-selected alternative until changed or removed.

> **Important:** Alternatives affects command resolution through managed links. It does not automatically change application-specific runtime settings, service environments, application containers, or bundled runtimes.

## Inspect Alternatives

```bash
# List alternative groups
alternatives --get-selections

# Display one group's mode, links, targets, and priority
alternatives --display java

# Interactively select a target
alternatives --config java

# Show the selected command path
command -v java
readlink -f "$(command -v java)"

# Confirm active Java runtime
java -version
```

| Command | Purpose |
|---|---|
| `alternatives --get-selections` | List registered groups, selected targets, and mode. |
| `alternatives --display <name>` | Show master/slave links, available targets, priority, and mode. |
| `alternatives --config <name>` | Interactively choose a target. |
| `alternatives --set <name> <path>` | Select a target noninteractively. |
| `alternatives --auto <name>` | Return a group to automatic selection. |
| `alternatives --remove <name> <path>` | Remove one registered alternative. |
| `alternatives --remove-all <name>` | Remove an entire alternatives group. |
| `alternatives --install` | Create a custom alternatives group. |

> **Caution:** Do not manually replace links managed by `alternatives`, such as `/usr/bin/java` or `/etc/alternatives/java`. Use `alternatives` commands or the owning RPM package.

## Java Alternatives

Multiple RHEL OpenJDK versions can coexist. Use `alternatives` to select the system-wide command-line Java implementation.

### Inspect Installed Java Content

```bash
# Identify available and installed OpenJDK packages
dnf list --available 'java-*-openjdk*'
dnf list --installed 'java-*-openjdk*'

# Inspect registered Java alternatives
alternatives --display java
alternatives --config java

# Confirm current selection
java -version
command -v java
readlink -f "$(command -v java)"
```

Install an approved Java runtime or development kit when needed:

```bash
# Examples; use the approved major version
dnf install -y java-17-openjdk
dnf install -y java-21-openjdk

# Development tools, when required
dnf install -y java-17-openjdk-devel
dnf install -y java-21-openjdk-devel
```

> Package availability varies by RHEL release and enabled repositories. Confirm the approved package name and available major version on the host before installation.

### Select Java Interactively

```bash
alternatives --config java
java -version
```

### Select Java Noninteractively

Use the installed package family to locate the registered alternative, then set it.

```bash
# Example: select RHEL OpenJDK 17
PKG_NAME=java-17-openjdk

JAVA_TO_SELECT=$(
    alternatives --display java | \
    grep "family ${PKG_NAME}" | \
    cut -d' ' -f1
)

test -n "${JAVA_TO_SELECT}" || {
    echo "No Java alternative found for ${PKG_NAME}."
    exit 1
}

alternatives --set java "${JAVA_TO_SELECT}"
java -version
readlink -f "$(command -v java)"
```

Return to automatic selection:

```bash
alternatives --auto java
alternatives --display java
java -version
```

> **Caution:** System-wide Java selection can affect scripts, administrator sessions, build tools, and applications that use `/usr/bin/java` or inherit `JAVA_HOME`. Identify dependencies before changing the global selection.

## `JAVA_HOME`

`JAVA_HOME` identifies a Java installation directory. It is separate from the command selected by `alternatives`.

```bash
# Example stable RHEL major-version Java path
JAVA_HOME=/usr/lib/jvm/java-17-openjdk

# Validate the Java executable and resolved target
test -x "${JAVA_HOME}/bin/java" && \
  readlink -f "${JAVA_HOME}/bin/java"

# Test a one-command environment override
JAVA_HOME=/usr/lib/jvm/java-17-openjdk \
  "${JAVA_HOME}/bin/java" -version
```

RHEL OpenJDK packages commonly provide stable major-version paths, such as:

```text
/usr/lib/jvm/java-17-openjdk
/usr/lib/jvm/java-21-openjdk
```

These paths can track package updates within the selected Java major version without requiring an application configuration change for each RPM version update.

> **Recommendation:** For applications requiring a specific Java major version, configure their application-specific Java path rather than relying on the global `alternatives` selection.

## Custom Alternatives

Create a custom alternatives group only when your organization owns the master link, targets, and lifecycle of all implementations.

```bash
# Register two application versions with priorities
alternatives --install \
  /usr/local/bin/mytool \
  mytool \
  /opt/mytool-1/bin/mytool \
  10

alternatives --install \
  /usr/local/bin/mytool \
  mytool \
  /opt/mytool-2/bin/mytool \
  20

# Inspect or select
alternatives --display mytool
alternatives --config mytool
alternatives --set mytool /opt/mytool-1/bin/mytool

# Return to automatic highest-priority selection
alternatives --auto mytool

# Remove a registered target or complete group
alternatives --remove mytool /opt/mytool-1/bin/mytool
alternatives --remove-all mytool
```

Use slave links when related commands must change together:

```bash
alternatives --install \
  /usr/local/bin/mytool \
  mytool \
  /opt/mytool-2/bin/mytool \
  20 \
  --slave /usr/local/bin/mytool-admin mytool-admin \
  /opt/mytool-2/bin/mytool-admin
```

> **Caution:** Do not create custom alternatives for RPM-owned commands, `/usr/bin` system commands, or application-managed runtimes unless the package or approved procedure specifically requires it. Use `/usr/local/bin` for locally managed command links.

## Elasticsearch and Java Alternatives

Elasticsearch includes a bundled OpenJDK, which Elastic recommends by default. If an approved requirement requires Elasticsearch to use the RHEL-managed JDK, set `ES_JAVA_HOME` to a stable approved Java-major path.

Do **not** derive `ES_JAVA_HOME` from the global `/usr/bin/java` alternatives selection. Doing so can change Elasticsearch's Java major version unexpectedly when an administrator changes system-wide Java.

### Validate the Approved JDK

```bash
# Example: RHEL OpenJDK 17
test -x /usr/lib/jvm/java-17-openjdk/bin/java && \
  readlink -f /usr/lib/jvm/java-17-openjdk/bin/java

/usr/lib/jvm/java-17-openjdk/bin/java -version
```

For an approved Java 21 deployment:

```bash
test -x /usr/lib/jvm/java-21-openjdk/bin/java && \
  readlink -f /usr/lib/jvm/java-21-openjdk/bin/java

/usr/lib/jvm/java-21-openjdk/bin/java -version
```

### Configure `ES_JAVA_HOME`

For RPM installations, configure environment settings in:

```text
/etc/sysconfig/elasticsearch
```

```bash
vi /etc/sysconfig/elasticsearch
```

Example for Java 17:

```bash
ES_JAVA_HOME=/usr/lib/jvm/java-17-openjdk
```

Example for Java 21:

```bash
ES_JAVA_HOME=/usr/lib/jvm/java-21-openjdk
```

Validate configuration and restart only during approved maintenance:

```bash
grep -E '^[[:space:]]*ES_JAVA_HOME=' /etc/sysconfig/elasticsearch

systemctl restart elasticsearch
systemctl status elasticsearch --no-pager

journalctl -u elasticsearch -b --no-pager -n 100
```

> **Elasticsearch Java guidance:**
>
> - Leave `ES_JAVA_HOME` unset to use Elasticsearch's bundled JDK when no requirement exists to use the RHEL JDK.
> - Use an approved supported Java LTS version when configuring `ES_JAVA_HOME`.
> - Pin `ES_JAVA_HOME` to the approved major-version path, such as `/usr/lib/jvm/java-17-openjdk`, rather than a fully versioned RPM directory.
> - Restart Elasticsearch after JDK package updates; a running JVM does not adopt an updated JDK automatically.
> - For multi-node clusters, use the approved rolling-maintenance procedure. Do not restart all nodes simultaneously.
> - Confirm Elastic Stack and plugin compatibility before changing Java versions.

### Elasticsearch Verification

```bash
# Confirm service state and recent startup logs
systemctl status elasticsearch --no-pager
journalctl -u elasticsearch -b --no-pager -n 100

# Review configured runtime override
grep -E '^[[:space:]]*ES_JAVA_HOME=' /etc/sysconfig/elasticsearch

# Inspect running Elasticsearch process details
pgrep -a -f 'org.elasticsearch.bootstrap.Elasticsearch'

# Confirm configured Java binary exists
test -x "${ES_JAVA_HOME}/bin/java"
```

> **Note:** A shell's `JAVA_HOME` and global Java `alternatives` selection do not prove which JDK the Elasticsearch service uses. Verify `/etc/sysconfig/elasticsearch`, service logs, and the approved application-maintenance record.

## Kibana and Alternatives

Kibana does not use Java and has no `ES_JAVA_HOME` equivalent. Kibana runs on Node.js, and supported Kibana packages include the required Node.js runtime.

For standard Kibana RPM deployments:

- Do **not** set `JAVA_HOME` or `ES_JAVA_HOME` for Kibana.
- Do **not** manage Kibana's Node.js runtime through RHEL `alternatives`.
- Do **not** substitute a separately maintained system Node.js runtime for the package-provided runtime.
- Keep Kibana at the compatible Elastic Stack version used by Elasticsearch.

```bash
# Kibana service status and logs
systemctl status kibana --no-pager
journalctl -u kibana -b --no-pager -n 100

# Inspect installed package version
rpm -q kibana

# Confirm Elasticsearch package version on a colocated node, when applicable
rpm -q elasticsearch
```

> **Version alignment:** Use the same Elastic Stack version across Elasticsearch and Kibana unless following a documented temporary upgrade sequence.

## Troubleshooting

```bash
# Inspect alternatives state
alternatives --get-selections
alternatives --display java
alternatives --config java

# Validate active Java command
command -v java
readlink -f "$(command -v java)"
java -version

# Locate Java homes
ls -ld /usr/lib/jvm/java-*-openjdk*
find /usr/lib/jvm -maxdepth 3 -type f -name java -print

# Verify Elasticsearch JDK configuration
grep -E '^[[:space:]]*ES_JAVA_HOME=' /etc/sysconfig/elasticsearch
systemctl status elasticsearch --no-pager
journalctl -u elasticsearch -b --no-pager -n 100

# Verify Kibana service
systemctl status kibana --no-pager
journalctl -u kibana -b --no-pager -n 100
```

## Important Tips

- Use `alternatives` only for managed command-link selection; it does not automatically configure application runtimes.
- Do not manually overwrite alternatives-managed symbolic links.
- Confirm installed targets with `alternatives --display <name>` before using `--set`.
- Use application-specific runtime paths when an application must remain on a specific Java major version.
- Prefer Elasticsearch's bundled JDK unless an approved requirement calls for the RHEL-managed JDK.
- When using the RHEL JDK for Elasticsearch, set `ES_JAVA_HOME` to a stable major-version path and restart Elasticsearch after JDK updates.
- Do not tie Elasticsearch's Java runtime to the global `java` alternatives selection.
- Kibana requires neither Java nor `ES_JAVA_HOME`; do not manage its bundled Node.js runtime through alternatives.
- Test Java, Elasticsearch, and Kibana changes during approved maintenance and retain a known-good configuration for rollback.

## References

- [Red Hat build of OpenJDK 17: Configuring OpenJDK on RHEL](https://docs.redhat.com/en/documentation/red_hat_build_of_openjdk/17/html-single/configuring_red_hat_build_of_openjdk_17_on_rhel/index)
- [Red Hat build of OpenJDK 17: Installing OpenJDK on RHEL](https://docs.redhat.com/en/documentation/red_hat_build_of_openjdk/17/html/installing_and_using_red_hat_build_of_openjdk_17_on_rhel/installing-openjdk-on-rhel_openjdk)
- [Elastic: Install Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/current/install-elasticsearch.html)
- [Elastic: Configure Elasticsearch](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/configure-elasticsearch)
- [Elastic: Install Kibana](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-kibana)
- `man alternatives`
- `man java`
- `man systemctl`
- `man journalctl`
