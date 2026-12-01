# Research: isolated proxy rehearsal

## Configuration checking is the routine default (operator decision, 2026-11-27)

**Decision:** Routine use is the configuration-check lane (`make rehearse-check`), which needs no guest, no VM image, no external drive, and no extra hardware on this machine. The isolated macOS guest remains the opt-in backend for exercising the actual candidate runtime, requested explicitly by name and never selected automatically or as a fallback. An external drive or a separate macOS runner may host the opt-in lane; neither is required for routine use.

**Rationale:** Owner confirmed that configuration checking is enough for routine use and declined to commit 40–60 GiB on this machine to rehearsal. This removes T002 from the routine path. Native feasibility remains blocked until a qualified environment is available.

**Consequences:** The check result must be typed (`checked`, `runtime_not_exercised`) so it cannot be mistaken for rehearsal evidence; `make rehearse` must refuse, not downgrade, when the backend is absent. T002 does not gate the routine path.

## Routine admission and trusted startup are not yet qualified

The shipped schema and exact-byte tests cover retained data and descriptor checks once a storage boundary supplies an admitted descriptor. They do not prove pre-traversal protected-root or mount admission: Darwin’s `O_RESOLVE_BENEATH` and `O_NOFOLLOW_ANY` restrict lookup but do not provide that guarantee, and checking mount flags after opening is too late. The draft replaces the routine directory interface with one independently pinned stdin bundle. A closed JSON envelope using standard Base64 preserves the exact reviewed byte sequences without archive extraction, decompression, filesystem metadata or a new dependency. The checker never opens a proposal input path. The operator controls the producer; stream validation is not evidence of where the producer obtained bytes. Native root and image admission are unchanged.

The standalone command and Make target are wired for the [offline experiment](../../docs/rehearsal-configuration-check.md), not qualified for routine release. T012 still needs an independently provisioned trust record and a bootstrap that binds the verified interpreter and startup dependencies to the objects actually loaded. Hashing a Python installation from inside an already running interpreter does not satisfy that requirement. Neither bundle admission nor the experiment proves startup continuity or satisfies SC-005 on a qualified workstation.

The [startup-trust proposal](startup-trust-amendment.md) is the design record behind this review revision. The [routine contract](contracts/configuration-check.md#trusted-startup-boundary) proposes Apple-verified platform objects plus exact-byte verification for the rest. Supported evidence for pre-start loader/cache selection and continuity through delivery has not been demonstrated. The experiment does not close that gap; no installation is qualified.

## Use an offline macOS guest for the first native backend

**Decision:** Plan one Apple Silicon macOS VM with zero network devices, no shared folders, no host sockets or credential/share integration, and a local fixture dependency set. Attach a read-only input image and separate disposable guest state. A narrowly scoped virtual serial result channel carries a closed record, never executable requests.

**Rationale:** The kit's [native artifact contract](../../docs/native-runtime-artifact-contract.md) includes Mach-O verification and an exact pinned Python environment. A Linux container cannot establish parity for that build. A loopback bind, sterile environment, or provider allowlist on the managed host does not isolate access to host databases, Unix sockets and credentials. [Apple Virtualization](https://developer.apple.com/documentation/virtualization/vzvirtualmachineconfiguration) exposes guest devices through the VM configuration; an existing operator-provisioned launcher may implement the required device contract if its version, configuration, and safe failure behavior are proven. Do not assume any default Tart network mode qualifies. If no installed launcher can establish that contract, a minimal Apple Virtualization adapter is the only v1 fallback under review; without its entitlement and target-host proof the candidate lane stays blocked. No VM was provisioned in planning.

**Alternatives:** Extend managed `prepare` (reject: depends on the live controller and may share real credentials and spend); run a same-user process on the host (reject: containment not established); use a Linux container (reject for the native macOS acceptance target).

### Native alternative: SandVault

**Disposition:** Worth evaluating as a native launcher, not a qualifying boundary as shipped. SandVault combines a separate macOS user/login context with `sandbox-exec`, preserving the native runtime and adding filesystem and Mach-service restrictions. The [pinned upstream profile](https://github.com/webcoyote/sandvault/blob/e2f0aae861232028d3fab19848bd8a52c7d8810d/sv#L1989-L2145) starts with `allow default`, and its [security review](https://github.com/webcoyote/sandvault/blob/e2f0aae861232028d3fab19848bd8a52c7d8810d/docs/security-review-2026-11-24.md#11-sandbox-profile-is-allow-default) confirms network and host-loopback access. That directly fails FR-003. The regular writable shared workspace and optional host bridges are not the planned read-only input and bounded result channel.

A native trial would need an independently enforced deny-by-default network boundary, limited disposable storage, proof that credential stores and host IPC are inaccessible, and supervision with durable run ownership and closure proof under FR-005. Exercise all of those with inert inputs on the target Mac before considering the real build. This was a source review only; SandVault was not installed or run. Keep the offline macOS VM as the planned first backend unless a native trial proves equivalent controls.

## Render and verify the native proposal only inside the guest

**Decision:** Transport pinned, reviewed artifacts as data. The host verifies opaque file identities and closed manifest shape; the guest renders the overlay and verifies the actual guest interpreter, source, native receipt and sentinel. Use the existing renderer and proof/checker entrypoints and a rehearsal-specific fixture-only startup adapter. Keep production preflight unchanged.

**Rationale:** The managed wrapper can resolve Keychain credentials and the proof imports LiteLLM as its final check. A disposable guest must have no operator sign-in, live providers, or host/home mounts before either runs. The exact candidate may need reconstructing at the right guest paths with prepared dependencies; do not copy the serving venv or adopt a new digest without verification. Pre-provision a trusted guest with compatible local dependencies (including a disposable, bound loopback database if the auth contract for the selected build requires one). No downloads or authentication during rehearsal.

## Keep ownership outside the worker

**Decision:** Create an exclusive durable host record before VM allocation. Use a short-lived supervisor independent of the foreground command and of the guest worker, not a LaunchAgent or controller RPC. Make the durable run ID the resource namespace at creation; prove every object can be discovered even if the backend did not return a handle. Report an unresolved run if it cannot be safely reconciled. Completion is contingent on hypervisor-confirmed termination of that scope and durable terminal receipt; a surviving VM remains off-network even after a supervisor crash. A subsequent invocation refuses an unresolved record.

**Rationale:** Test backend lifecycle with disposable sentinels and inert guest payloads first. Host-side negative probes do not establish guest confinement; guest startup and descendant failures must be exercised. Never direct negative tests at managed resources. Actual supervisor/guest feasibility and the different-build acceptance run are open implementation gates, not research evidence already obtained.