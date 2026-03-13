---
name: sensitive-guard
description: >
  Install and configure a pre-commit hook that automatically detects and anonymizes
  sensitive data (API keys, emails, tokens, passwords, PII) before every git commit.
  Technology-agnostic: works with Node.js, Python, Ruby, Go, Java, PHP, or shell-only projects.
  Invoke with /sensitive-guard to start the full installation wizard.
  Invoke with /sensitive-guard scan to run a one-shot scan on the current working tree.
  Invoke with /sensitive-guard status to inspect the current hook configuration.
argument-hint: "[install|scan|status|uninstall] [--mode block|anonymize|warn]"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# sensitive-guard

You are implementing `sensitive-guard`, a pre-commit hook system that prevents sensitive data
from being committed to any git repository. Follow every section of these instructions precisely
and in order.

## 1. Parse Arguments

$ARGUMENTS may contain:
- A command: `install` (default if omitted), `scan`, `status`, `uninstall`
- A flag: `--mode block|anonymize|warn` (overrides config if provided)

If no argument is given, treat it as `install`.

## 2. Prerequisites

### 2.1 Git repository

Run: `git rev-parse --show-toplevel`

If it fails, the directory is not a git repository. Ask the user:
> "This directory is not a git repository. Initialize it now with `git init`? (y/n)"
Wait for confirmation before proceeding.

Store the repo root path. All relative paths in this skill are relative to it.

### 2.2 Existing hook

Check if `.git/hooks/pre-commit` already exists and is non-empty.
If it does, read its content and warn the user:
> "A pre-commit hook already exists. sensitive-guard will append to it. Continue? (y/n)"

---

## 3. Detect Project Runtime

Inspect the repo root for the following indicator files, in order of priority.
Use the FIRST match found. If multiple runtimes exist, prefer the one in the root.

| Priority | Indicator file(s)                          | Runtime    | Runner file           |
|----------|--------------------------------------------|------------|-----------------------|
| 1        | `package.json`                             | nodejs     | `runner.mjs`          |
| 2        | `pyproject.toml`, `setup.py`, `Pipfile`, `requirements.txt` | python | `runner.py` |
| 3        | `Gemfile`                                  | ruby       | `runner.rb`           |
| 4        | `go.mod`                                   | go         | `runner.go` (compiled)|
| 5        | `pom.xml`, `build.gradle`, `build.gradle.kts` | java    | `runner.java` (via java source launcher) |
| 6        | `composer.json`                            | php        | `runner.php`          |
| 7        | *(none matched)*                           | shell      | `runner.sh`           |

Save the detected runtime as `$RUNTIME`.

For `go` and `java` runtimes, check if the compiler is available:
- Go: `go version`
- Java: `java --version` (requires Java 11+ for source launcher)

If not available, fall back to `shell` runtime and warn the user.

---

## 4. Determine Runner Executable

| Runtime | Command to invoke runner                              |
|---------|-------------------------------------------------------|
| nodejs  | `node .sensitive-guard/runner.mjs`                   |
| python  | `python3 .sensitive-guard/runner.py`                 |
| ruby    | `ruby .sensitive-guard/runner.rb`                    |
| go      | `go run .sensitive-guard/runner.go` *(or compiled)*  |
| java    | `java .sensitive-guard/runner.java`                  |
| php     | `php .sensitive-guard/runner.php`                    |
| shell   | `sh .sensitive-guard/runner.sh`                      |

---

## 5. File Structure to Create

Create the following files. Do NOT overwrite files that already exist unless
the user runs `install --force`.

```
<repo-root>/
├── .git/hooks/pre-commit          # Universal shell entry point
├── .sensitive-guard/
│   ├── config.json                # User-editable configuration
│   ├── runner.<ext>               # Runtime-specific scanner & anonymizer
│   └── audit/                     # Created at runtime, never committed
│       └── .gitkeep               # Ensures directory exists
└── .gitignore                     # Modified: add .sensitive-guard/audit/
```

---

## 6. Create `.git/hooks/pre-commit`

Write this exact content. Use `chmod 755` after writing.

```sh
#!/usr/bin/env sh
# sensitive-guard pre-commit hook
# https://github.com/sensitive-guard
set -e
REPO_ROOT="$(git rev-parse --show-toplevel)"
<RUNNER_COMMAND>
exit $?
```

Replace `<RUNNER_COMMAND>` with the runtime-specific command from Section 4,
using `"$REPO_ROOT"` as the base path. Example for nodejs:
```sh
node "$REPO_ROOT/.sensitive-guard/runner.mjs"
```

If a pre-commit hook already existed, prepend the existing content BEFORE
the sensitive-guard block, separated by a blank line.

---

## 7. Create `.sensitive-guard/config.json`

This is the user-facing configuration file. Format: JSON (readable by all runtimes).

```json
{
  "_comment": "sensitive-guard configuration. See https://github.com/sensitive-guard for docs.",
  "version": "1.0",
  "enabled": true,
  "mode": "anonymize",
  "audit": {
    "enabled": true,
    "directory": ".sensitive-guard/audit",
    "logLevel": "metadata"
  },
  "include": [
    "**/*.{js,mjs,cjs,jsx,ts,tsx}",
    "**/*.{py,rb,go,java,php,sh}",
    "**/*.{json,yaml,yml,toml,ini,cfg}",
    "**/*.env",
    "**/*.env.*",
    "**/*.config.*",
    "**/*.conf",
    "**/*.properties",
    "**/*.xml",
    "**/*.plist"
  ],
  "exclude": [
    "node_modules/**",
    "vendor/**",
    "dist/**",
    "build/**",
    "target/**",
    ".git/**",
    ".sensitive-guard/audit/**",
    "**/*.test.*",
    "**/*.spec.*",
    "**/*_test.*",
    "**/*_spec.*",
    "**/*.lock",
    "**/*.sum",
    "package-lock.json",
    "yarn.lock",
    "poetry.lock",
    "Gemfile.lock"
  ],
  "maxFileSizeKb": 1024,
  "patterns": {
    "email": {
      "enabled": true,
      "description": "Email addresses"
    },
    "apiKey": {
      "enabled": true,
      "description": "Generic API keys (32+ char alphanumeric strings in assignments)"
    },
    "awsKey": {
      "enabled": true,
      "description": "AWS access key IDs (AKIA...)"
    },
    "bearerToken": {
      "enabled": true,
      "description": "Authorization: Bearer tokens"
    },
    "privateKey": {
      "enabled": true,
      "description": "PEM private keys"
    },
    "password": {
      "enabled": true,
      "description": "Hardcoded password/secret assignments"
    },
    "creditCard": {
      "enabled": true,
      "description": "Credit card numbers (Luhn-format 16-digit)"
    },
    "ipAddress": {
      "enabled": false,
      "description": "IPv4 addresses (disabled by default: many are legitimate)"
    },
    "customerName": {
      "enabled": false,
      "description": "Full names in data files (disabled by default: too many false positives)"
    }
  },
  "whitelist": [
    "example@example.com",
    "test@test.com",
    "user@domain.com",
    "noreply@example.com",
    "no-reply@example.com",
    "admin@example.com"
  ],
  "customPatterns": []
}
```

Explain to the user that:
- `mode: "block"` stops the commit if sensitive data is found (strict).
- `mode: "anonymize"` replaces data automatically and allows the commit (default).
- `mode: "warn"` only prints a warning but does not block or modify (permissive).
- `customPatterns` accepts `{ "name", "regex", "placeholder", "description" }` objects.

---

## 8. Pattern Specifications (Runtime-Agnostic)

These are the exact regex patterns the runner must implement, regardless of runtime.
See [patterns.md](patterns.md) for the complete catalog with test cases.

| Pattern name  | Regex (PCRE-compatible)                                         | Placeholder                        |
|---------------|-----------------------------------------------------------------|------------------------------------|
| email         | `\b[A-Za-z0-9._%+\-]+@[A-Za-z0-9.\-]+\.[A-Za-z]{2,}\b`       | `user_<hash4>@***REDACTED***.com`  |
| apiKey        | `(?:api[_\-]?key\|secret\|token)\s*[:=]\s*["'\`]([A-Za-z0-9\-_]{20,})["'\`]` | `***REDACTED_API_KEY***` |
| awsKey        | `\bAKIA[0-9A-Z]{16}\b`                                         | `***REDACTED_AWS_KEY***`           |
| bearerToken   | `Bearer\s+[A-Za-z0-9\-._~+/]+=*`                              | `Bearer ***REDACTED_TOKEN***`      |
| privateKey    | `-----BEGIN (?:RSA )?PRIVATE KEY-----[\s\S]*?-----END (?:RSA )?PRIVATE KEY-----` | `***REDACTED_PRIVATE_KEY***` |
| password      | `(?:password\|passwd\|pwd)\s*[:=]\s*["'\`][^"'\`\n]{4,}["'\`]` | `<key>= "***REDACTED***"`         |
| creditCard    | `\b(?:\d{4}[\s\-]?){3}\d{4}\b`                                 | `***REDACTED_CC***`                |
| ipAddress     | `\b(?:\d{1,3}\.){3}\d{1,3}\b`                                  | `***REDACTED_IP***`                |

**Hash function** for placeholders that include `<hash4>`:
A deterministic, non-cryptographic 4-character base-36 hash of the matched value.
This ensures the same input always produces the same placeholder (e.g., `user_k4j2`),
enabling cross-file references without exposing the original value.

**Important regex caveats for the runner implementation:**
- All patterns must use global matching (find ALL occurrences, not just the first).
- Patterns with global flag in stateful engines (JavaScript, Ruby) MUST reset state between files.
- For JSON files: parse → scan string values only → re-serialize with original indentation.
- For YAML/TOML files: parse → scan string values only → re-serialize.
- For .env files: split by newline → scan only the VALUE portion (after the first `=`).
- For all other text files: scan the raw content as a string.

---

## 9. Runner Implementation

Implement the runner for `$RUNTIME` following the architecture below.
See [adapters.md](adapters.md) for the complete per-runtime implementation spec.

### 9.1 Architecture (all runtimes)

```
main()
  ├── read_config()             # Load .sensitive-guard/config.json
  ├── get_staged_files()        # git diff --cached --name-only --diff-filter=ACMR
  ├── filter_files()            # Apply include/exclude glob patterns
  └── for each file:
        ├── read_file()
        ├── scan(content)       → List<Detection>
        ├── anonymize(content, detections) → modified_content
        ├── write_file(modified_content)   # Only if detections > 0
        ├── git_add(file)                  # Re-stage the anonymized version
        └── audit_log(file, detections)    # If audit.enabled
  ├── report_results()
  └── exit(1) if mode=="block" and detections > 0 else exit(0)
```

### 9.2 Detection object

Each detection must carry:
```
{
  patternName: string,   // e.g. "email"
  match: string,         // The matched value (INTERNAL USE ONLY — never log this)
  index: integer,        // Byte offset in the file content string
  lineNumber: integer,   // 1-based line number
  description: string    // Human-readable description of the pattern
}
```

### 9.3 Anonymizer algorithm

Replace detections in **reverse order of index** to avoid index drift:
1. Sort detections by `index` descending.
2. For each detection, compute `placeholder`.
3. Replace `content[index : index + len(match)]` with `placeholder`.
4. Return modified content.

### 9.4 Audit log entry format

Each entry is a JSON object on a single line (NDJSON):
```json
{"timestamp":"<ISO8601>","file":"<relative_path>","line":<int>,"type":"<patternName>","description":"<string>"}
```

**The `match` field is deliberately absent.** The log records WHAT type of data was found and WHERE,
but never the actual sensitive value.

Log file path: `<audit.directory>/audit-<YYYY-MM-DD>.log`

### 9.5 Report output format

On success (no detections):
```
[sensitive-guard] No sensitive data detected.
```

On detections found:
```
[sensitive-guard] <MODE>: Sensitive data detected in <N> file(s):

  path/to/file.ext:
    Line <N>: [<patternName>] <description>
    Line <N>: [<patternName>] <description>

  Data has been automatically anonymized and re-staged.   # mode=anonymize
  Commit blocked. Review the files listed above.          # mode=block
  Audit log: .sensitive-guard/audit/audit-<date>.log      # if audit.enabled
```

---

## 10. Modify `.gitignore`

Add the following lines to `.gitignore` if not already present:

```
# sensitive-guard audit logs
.sensitive-guard/audit/
sensitive-guard.config.local.json
```

---

## 11. Add `install-hooks` Script (Optional, Recommended)

If the project has a package manager or build system, add a one-command hook installer
so all team members can install the hook without manual steps:

| Runtime   | Where to add               | Command                                      |
|-----------|----------------------------|----------------------------------------------|
| nodejs    | `package.json` `scripts`   | `"prepare": "node .sensitive-guard/install.mjs"` |
| python    | `Makefile` or `pyproject.toml` | `python .sensitive-guard/install.py`     |
| ruby      | `Rakefile`                 | `rake install_hooks`                         |
| go        | `Makefile`                 | `go run .sensitive-guard/install.go`         |
| *         | `Makefile`                 | `sh .sensitive-guard/install.sh`             |

Create the corresponding `install.<ext>` script that:
1. Reads the runner command from config.
2. Writes `.git/hooks/pre-commit` with the content from Section 6.
3. Sets permissions to `755`.
4. Prints a success message.

---

## 12. `scan` Command

When `$ARGUMENTS` starts with `scan`:

1. Read the config.
2. Instead of `git diff --cached`, scan ALL tracked files: `git ls-files`
3. Apply the same include/exclude filter.
4. Run the scanner on each file.
5. Do NOT modify any file.
6. Do NOT write audit logs.
7. Print a full report of all detected sensitive data.
8. Exit 0 regardless of findings (scan is read-only).

---

## 13. `status` Command

When `$ARGUMENTS` starts with `status`:

Print:
```
sensitive-guard status
──────────────────────
Hook installed : yes / no
Mode           : block | anonymize | warn
Audit log      : enabled / disabled → .sensitive-guard/audit/
Patterns       : <N> enabled, <M> disabled
Runtime        : nodejs | python | ruby | go | java | php | shell
Config file    : .sensitive-guard/config.json
```

---

## 14. `uninstall` Command

When `$ARGUMENTS` starts with `uninstall`:

1. Ask for confirmation: "This will remove .sensitive-guard/ and the pre-commit hook. Continue? (y/n)"
2. If the pre-commit hook contains content OTHER than sensitive-guard, remove only the sensitive-guard block.
3. If sensitive-guard is the only content, delete `.git/hooks/pre-commit`.
4. Delete `.sensitive-guard/` (but NOT `.sensitive-guard/audit/` — preserve audit logs).
5. Print confirmation.

---

## 15. Final Verification

After installation, run a self-test:

1. Create a temporary file: `.sensitive-guard/.selftest` with content:
   ```
   test_email = "detect-me@sensitivetest.internal"
   test_key = "sk-selftest1234567890abcdefghijklmnopqrstuvwx"
   ```
2. Run the runner against this file (not via git, direct invocation).
3. Verify that both detections are found.
4. Delete the temp file.
5. Report:
   - `[sensitive-guard] Self-test passed. 2/2 patterns detected.`
   - or `[sensitive-guard] Self-test FAILED. Only N/2 patterns detected. Check runner implementation.`

---

## 16. Summary Output

After completing the installation, print a summary:

```
sensitive-guard installed successfully
──────────────────────────────────────
Runtime     : <RUNTIME>
Mode        : <mode>
Hook        : .git/hooks/pre-commit
Config      : .sensitive-guard/config.json
Audit logs  : .sensitive-guard/audit/
Patterns    : <N> active

Next steps:
  • Edit .sensitive-guard/config.json to customize patterns and whitelist.
  • Run /sensitive-guard scan to audit your existing codebase.
  • Run /sensitive-guard status to verify the installation at any time.
```
