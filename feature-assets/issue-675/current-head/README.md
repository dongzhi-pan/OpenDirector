# Current-head settings evidence for PR #676

Tested code: `c802be0e7a27e93a2170108f5fcd5fe79b3e2087`.
Captured 2026-12-04 at 16:14 China Standard Time (UTC+08:00).
This artifact-only branch preserves the tested PR head; its added files do not change application code.

## Reproduction

1. Start the PR worktree API on a separate loopback port with a fresh temporary LocalProjects directory and the existing production frontend build.
2. Configure only a synthetic video connection: protocol `volcengine`, model `doubao-seedance-2-0-260128`, base URL `https://gateway.example/doubao/api/v3`, automatic capability checks disabled, synthetic fixture credential.
3. Complete onboarding without sending an assistant message, then open Settings > Model connections > Video > Service capabilities.
4. Observe Text to video and Image to video, with Not checked. Read the same backend's `GET /api/model-configs/availability` using the normal local-request header.

The unmodified screenshot is from that actual settings flow on the tested code, rather than the old `29c7d53` screenshot. It shows the example base URL and model, both operations and Not checked. No private user assets or credentials are present.

![Current-head Ark capability settings](ark-c802be0-current.jpg)

[Same-session API receipt, capture timestamp and screenshot SHA-256](ark-c802be0-receipt.json).

The receipt preserves the configured path prefix and both `unknown/not_checked` operations. Existing 202-test evidence and the six actual serialized HTTP-double duration cases remain available in the PR discussion. No real gateway call, authentication check or video generation was performed for this screenshot. The displayed Key configured label refers only to the synthetic fixture credential.

The frontend was the existing production build; no new production frontend build is claimed. The PR changes only backend code and evidence.
