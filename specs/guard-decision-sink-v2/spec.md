# Guard decision sink v2

**Status:** Proposed for design review. This spec does not authorize implementation, installation, a restart, or a live probe. Until reviewed, the [four-field sink contract](../../docs/contracts/decision-sink.md) remains binding. This proposal implements the telemetry requirements in [IR-003 through IR-006 and IR-009](../../docs/contracts/guard-incidence-reduction.md) except for the explicitly deferred items below.

## Purpose and scope

Operators need to distinguish an unresolved operand from a recognized lifecycle operation, and to know which registered evaluator produced a refusal when reliable provenance exists. A reason is not a verdict about the caller or proof that an operation would have hit a protected target. Keep the existing allow/refuse decisions, public refusal strings, tools, and category/code pairs unchanged. Do not add live command recording, request hashes, correlation IDs, deduplication, or enforcement inputs. This version does not add a probe flag: the watchdog's offline child uses disposable state; unmarked historical records cannot be classified as organic traffic or probes. A separate future design may add trusted probe provenance or repeat-amplification reporting.

## Record contract

- **V1:** exactly `ts`, `category`, `code`, `tool`. Preserve the existing validators and all field values. Interpret these legacy rows as having unknown reason and provenance for display; never rewrite them.
- **V2:** exactly `v`, `ts`, `category`, `code`, `tool`, `reason`, `generation`, `policy`. `v` is the exact JSON integer `2` (not a Boolean or float). The original four fields keep the V1 validation. `reason`, `generation`, and `policy` are exact strings. Each identity is either `unknown` or 64 lowercase ASCII hexadecimal characters. All records retain the 512 encoded byte cap including the newline, strict UTF-8 without BOM, unique keys, and existing timestamp, category/code, and tool validation. Other versions, extra or missing keys, malformed lines, and invalid reason/category combinations are invalid, not legacy. Length and type checks precede normalization or allocation for new metadata; no arbitrary object conversion is allowed.
- `generation` identifies adapter and evaluator bytes bound to the actual callback as described below. `policy` identifies the bytes authenticated and used for this invocation; it is separate because the guard authenticates policy on each call. One identity can be `unknown` while the other is known. These are internal sink fields; no new externally published identifiers.
- The queue and writer keep all current bounds, lifecycle and filesystem checks. Metadata is per invocation and never an enforcement input. Metadata construction or delivery failure may leave an identity `unknown` or drop the record; it cannot change the decision or synchronous decision log. Do not move the existing policy read, add callback I/O or waits, add new global mutable state, or start a worker from a callback.

## Reason vocabulary

The following pairings are exhaustive. Set reasons at the decision origin; do not derive them from a message or infer a protected target from a verb match.

| Category | Permitted `reason` values and their origins |
| --- | --- |
| `VETO` | `lifecycle_intent` for explicit recognized lifecycle intent; `self_protection` for a guarded plugin operation; `unresolved_operand` when an execution operand could not be resolved; `attribution_failed` when a recognized operation could not safely be attributed to a process or target; `unclassified` for other or unproven VETO origins |
| `SHAPE_ENVELOPE` | `envelope_invalid` for rejected relay structure or decode; `parse_failed` for code/shell parse failure; `heredoc_unterminated` for missing closing delimiter; `unclassified` if finer origin is unavailable |
| `BOUND_SIZE`, `BOUND_DEPTH`, `BOUND_COUNT` | `bound_exceeded` |
| `POLICY_INVALID` | `policy_invalid` |
| `INTEGRITY_REF_INVALID` | `integrity_invalid` |
| `HOOK_MISMATCH` | `hook_mismatch` |

Before coding, the implementation plan must attach a source-revision-pinned branch ledger mapping each emitting branch to its permitted value, including generic catches that remain `unclassified`. Distinct parse sites must retain their current decision category. A direct diagnostic writer with no origin may only use a reason permitted for its category; it cannot infer one from an argument. The watchdog's tests must assert a known origin explicitly rather than silently substituting a generic reason.

## Provenance

At registration, use only trustworthy loader evidence tying both exact source-byte digests to the loaded adapter and evaluator, and freeze the result in the callback. For a known binding, hash a fixed domain separator `guard-callback-v2` followed by one NUL byte and the adapter and evaluator SHA-256 digests in that order, each as 32 raw bytes. Hashing the current files at registration, comparing a manifest against those files, or reading a pyc timestamp is not loader evidence. If the host's normal loader cannot supply such a binding, emit `unknown`. This version does not change the loader or add an attestation API merely to avoid `unknown`. Direct/offline evaluator calls have no serving callback and use `unknown` generation. Computing or carrying a known policy digest may reuse only the exact byte buffer already read, authenticated, and used for parsing; if that cannot be established, use `unknown`. Integrity or policy failures that prevent authentication cannot claim a policy digest. No digest is taken over a request, path, or arbitrary data. Source review must verify how current imports and policy reads qualify, not claim attribution just because fields exist.

## Transition, cutover, and rollback

1. Inventory exact-schema consumers before release. The in-tree minimum is the writer's active/rotated validators and direct writer API, watchdog child record validation and parent receipt checks, and lifecycle, watchdog, replay and filesystem qualification fixtures. The owner must also account for deployed readers and scheduled watchdog copies. A consumer without proven compatibility blocks V2 emission.
2. The **bridge** release reads both strict versions in the same files (including mixed records and active plus rotated generations) but emits V1. A bridge watchdog can validate both explicit receipt contracts, including the schema emitted by its own offline child; it cannot infer either schema from old output. Run the normal receipt before enabling V2 on any writer. Do not leave a V1-only writer operating against files that may contain V2 records.
3. The **V2 writer** release retains bridge reads and emits only V2. Continue appending and rotating under the existing validated lock and byte cap, with no in-place rewrite or new state namespace. Validate both active and rotated contents before a storage mutation as required by the sink invariants. An invalid, unknown-version, partial, or over-cap record refuses the write without changing existing content. Dropped telemetry is not evidence of healthy delivery. The first post-cutover watchdog receipt proves only its own offline child; verify the serving hook and live delivery separately through the owner workflow.
4. **Rollback target after any V2 write is the tested bridge, not the original V1-only binary.** Restore the reviewed bridge bundle and matching policy/integrity reference using the owner cutover procedure. The bridge appends V1 to valid mixed history and keeps both files readable and bounded without conversion, truncation, or deletion. An operator needing a pre-bridge binary requires a separate reviewed data-preservation procedure; that is not part of this release. No state change or restart is authorized by this spec.

## Acceptance gates

- Pin red/green fixtures for every category/reason origin in the ledger, including invalid reason, overly long values, wrong JSON types, duplicates, unknown version, and missing or added fields. Compare exact decisions and immediate log lines with V1 while telemetry succeeds, drops, or fails. Include allow/no-write controls.
- Verify known and unknown provenance, two registered callbacks across a replacement on disk, failed policy authentication, and a policy change while one callback remains registered. Confirm no new hot-path filesystem read and no possibility of identifying a replaced file as the old callback.
- In disposable real files, exercise bridge V1 emission, V2 append to existing V1, rotation in both mixed directions, fresh-process invalid-state refusal unchanged, and V1 append after bridge rollback on mixed files. Test permissions, lock contention, stalled writer, queue and byte caps, lifecycle cleanup, short writes, and unchanged production sink isolation. Pin malformed and valid test states independently of the implementation.
- Verify scheduled-path byte parity and both watchdog schema modes, plus mismatch refusal and fresh receipt requirements. Review the written spec and implementation plan independently before coding. Require separate source approval and owner release approval before any live cutover.
