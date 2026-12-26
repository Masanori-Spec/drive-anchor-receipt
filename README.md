# DriveAnchorReceipt

[配布ZIPをダウンロード](./DriveAnchorReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review a Windows-path handoff when moving a Python text-manifest builder to Node.js.** Local Node CLI · MIT · no dependencies, installation, account or network.

日本語（配布ZIP内: `README.ja.md`） · Technical evidence（配布ZIP内: `VALIDATION.md`）

## Why

A synthetic warehouse import previously built output names with Python ntpath.join. A port to Node's path.win32.join can silently retain a previous directory when a new fragment starts with a root separator. Combining C:/root and /leaf yields C:\leaf with Python's join/normalize, while Node join yields C:\root\leaf. A second drive prefix can end up embedded in the tail as an unusable ordinary Windows path string. Drive-relative C:leaf is also fundamentally different from drive-absolute C:\leaf.

This tool compares a reviewed manifest with the candidate Node pipeline. Choose which shared segment roles may change how they combine paths, retain protected candidate outputs and restore selected old outputs. It finds the smallest permitted role-setting change across all example rows, or reports a hold/finite-search limit. It never opens, creates, traverses or resolves any path named in the manifest.

## Try

Node.js 22+ (tested 24.24.0). Unzip and run these commands using new output names:

    node drive_anchor.cjs plan examples/01-root-reset/contract.json --output reviewed.json
    node drive_anchor.cjs check examples/01-root-reset/contract.json reviewed.json
    node drive_anchor.cjs emit examples/01-root-reset/contract.json reviewed.json --output handoff.json

This case changes one role from join to anchor, returning C:\leaf. handoff.json contains ID-labelled text path values and lexical binding evidence. You can use the selected role settings in the same Node runtime by requiring this module:

    const {step} = require("./drive_anchor.cjs");
    const w = require("node:path").win32;
    const result = step(w.normalize("C:/root"), "/leaf", "anchor");

The result is a string, not a filesystem handle. A null result means that a step produced an unsupported path form. A sequence starts with win32.normalize(base) and applies step to each fragment in role order. This is **sequential normalized two-argument joining**, not variadic join, resolve, pathlib, or an arbitrary original program. The independently generated Python examples start with ntpath.normpath(base) and fold ntpath.normpath(ntpath.join(current, part)).

Plan exit 0 for matches/repair; 2 for hold or limit (diagnosis, no ready receipt file or manifest); 1 for bad input/file error. Check exactly rederives the ready receipt (JSON key order and formatting ignored) and emit rechecks it before writing the manifest. Existing output paths are refused. The shell itself can overwrite a file when redirecting stdout; use new paths. An interrupted output write may leave a partial file.

## Contract

    {
      "groups": [{
        "id": "g",
        "roles": [{"id": "leaf", "mode": "join", "allowed": ["anchor"]}],
        "rows": [{
          "id": "r",
          "base": "C:/root",
          "parts": ["/leaf"],
          "target": "restore",
          "match": "exact",
          "expected": "C:\\leaf"
        }]
      }]
    }

- A group is one shared ordered role pipeline. Every row provides one fragment for each role, in the same order. Base is nonempty. Parts may be empty. Different groups are independent.
- Each role's mode is the current adapter, allowed is the list of other permitted modes. The current setting is always included; an empty list locks it. Each changed role costs 1 regardless of affected rows.
- Modes:
  - join: actual Node path.win32.join(current, segment).
  - anchor: the supplied Node adapter implementing explicit Windows drive/root-aware concatenation and normalization for this restricted domain. A rooted fragment resets the tail, inherits the current drive if no new drive was given; an explicitly different drive resets the old path; same-drive-relative fragments append their tail with their supplied drive letter case. Trailing separators on non-root results are removed and a bare drive remains drive-relative. It is checked against Python ntpath.normpath(ntpath.join(...)).
  - tail: intentionally strip only the incoming drive/root prefix, then use Node join. It does not remove dot/dot-dot components. Only authorize this mode when that is the wanted lexical behavior.
  - restart: actual Node win32.normalize(segment), discarding all preceding context. Empty segment normalizes to ".". Do not confuse with anchor.
- target restore requests an explicit reviewed/old expected string. For protect, expected is null: the row must retain the baseline candidate output under its match type. For free, expected is null and no specific output is required, but every step must stay in the supported textual domain. A protected invalid baseline cannot be preserved, and causes hold.
- match exact requires the output character string to equal the target. match lexical compares the drive (ASCII uppercase), root flag and ordered normalized components, including exact component spelling/case; ignores trailing separators. It distinguishes drive-relative, root-relative, drive-absolute and ordinary relative paths. It is only a lexical equivalence rule, never actual Windows file identity.
- Paths accept ordinary drive-letter/root/relative strings, ordinary text including Unicode, slash/backslash separators, "." and ".." lexically. Max 128 UTF-16 units per base/fragment, expected up to 4096. Invalid control/surrogate characters, embedded colons other than an initial ASCII drive letter, Windows reserved punctuation and repeated root-leading separators are excluded. UNC, device namespaces and drive-specific current-directory lookup are out of scope. Windows reserved names, trailing dots/spaces, real existence or permissions are **not** validated.
- Groups 1..32, roles 1..16/group, rows 1..32/group, totals ≤256 rows, ≤256 roles and ≤2048 row-role cells. IDs 1..40 ASCII letters/digits/._-, initially alphanumeric, unique in their scope. Unknown/duplicate JSON keys and out-of-domain strings are rejected. JSON input max 16MB.

## Decision and proof

One stage advances one shared role across every row in its group. A state is the exact tuple of current output strings, including spelling and trailing separators. Every authorized operation is applied to all rows. A transition producing an out-of-domain intermediate string is invalid, not repairable at a later stage in this model. Identical state tuples have identical future possibilities because remaining fragments and roles are fixed. Keep only the minimum changed-role count, then the lexicographically earliest sequence in the explicit join, anchor, tail, restart order. At the last stage filter for restore/protect, respecting exact or lexical comparison. Independent group minima add.

Exact minimum holds only within the finite allowed family when computation completes. Limits: 20,000 unique states per layer, approximate 8,000,000 UTF-16 units of tuple/key storage per layer and 600,000 attempts per contract. Exceeding a bound is limit, not impossible. Hold proves no solution only under the supported model and allowed modes. A whole contract has no handoff when any group holds or reaches a limit. Per-group candidate and reviewed traces are diagnostics. No settings, inputs, user project or actual destination path is changed.

## Verify

Python 3.10+ is used only for tests; CLI is Node-only. In a fresh extraction move examples aside before generating again.

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

36 entirely synthetic examples, actual Node CLI receipts and manifest reopens, independent Python/Node oracle reports. Run on the actual deployment runtime and confirm the trusted old manifest. The tested Windows-lexical APIs ran on Linux x86-64; physical Windows filesystems, symlinks, junctions, case sensitivity, UNC/network access, path security and application integration are not tested or claimed.
