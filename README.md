# Guillaume Velé

AI product builder, independent. Founder of [Acuence](https://acuence.app).
I build **evidence-first AI systems**: workflows that preserve canonical inputs,
verify mutations, cite supporting sources, and fail closed when evidence is insufficient.

- Paris, France · https://www.guillaumevele.fr
- **2nd out of 50 teams** at the *Ahead of Time* hackathon by Mistral AI × ClickHouse (Paris, December 2026), with the team project [MissTram](https://github.com/ahead-of-time-2026/misstram-ai)
- Power-user of the OpenClaw agent stack (not its creator — that is [@steipete](https://github.com/steipete))

## Built on Mistral

| Project | Scope and current evidence |
| --- | --- |
| [**MissTram**](https://github.com/ahead-of-time-2026/misstram-ai) · team project, contributor | **2nd out of 50 teams** at the final of the *Ahead of Time* hackathon by Mistral AI × ClickHouse (Paris, 5 December 2026). Forecasts how crowded every Paris metro and RER station will be, up to two weeks ahead, with Timestral on IDFM ridership data in ClickHouse; Mistral Large 4 agents draft crowd-control actions that a human must approve, traced in Langfuse. Backtest on 11 stations (April–June 2026): WAPE 8.3% against 15.7% for seasonal naive. Built in one day by a team of five. |
| [**ahead-of-time-demo**](https://github.com/guillaumevele/ahead-of-time-demo) | A forecast-then-prescribe loop: Timestral forecasts from ClickHouse on CPU, Mistral Large proposes one action, and a human approval gate with signed receipts blocks execution. Preregistered backtest on two public series against seasonal-naive baselines. One real agent run is traced to Langfuse and read back through its API. |
| [**vibe-fim**](https://github.com/guillaumevele/vibe-fim) · [PyPI](https://pypi.org/project/vibe-fim/) | Uses Codestral fill-in-the-middle to constrain generation between caller-supplied anchors, then verifies that the prefix and suffix remain byte-identical. Its parse gate currently covers Python; other languages require their real toolchain. |
| [**vibe-orchestra**](https://github.com/guillaumevele/vibe-orchestra) · [PyPI](https://pypi.org/project/vibe-orchestra/) | A model-and-specialist router for Mistral Vibe: it classifies a task and routes it to the matching Mistral model, specialist and tool. The routing is hand-written, not learned. |
| [**Voxtral Q8_0 contribution**](https://github.com/TrevorS/voxtral-mini-realtime-rs/pull/15) | Open upstream PR adding Q8_0 GPU quantization to a real-time Voxtral runtime, with custom WGSL kernels validated locally on Metal. Vulkan and full-model audio remain unverified; the PR has not yet received maintainer review. |
| [**vibe-ios-kit**](https://github.com/guillaumevele/vibe-ios-kit) | An iOS posture for Mistral Vibe: an `AGENTS.md` ruleset, an `ios` agent and a lint script for SwiftUI work. The Swift templates are type-checked locally against the iOS SDK; a full app build is not claimed. Its [`chonk/`](https://github.com/guillaumevele/vibe-ios-kit/tree/main/chonk) folder measures the brief on Mistral Large 4 over 12 generated apps: 0 pass all 13 checks bare, 2 with the brief alone, 9 with the brief and a compiler feedback loop. Type-check only. |

## Other public work

| Project | Scope and current evidence |
| --- | --- |
| [**agent-proof-kit**](https://github.com/guillaumevele/agent-proof-kit) | Deterministic release gates for AI-agent runs: policy checks, provenance, SARIF and signed proof bundles. The public suite runs on synthetic fixtures; production use is not claimed. |
| [**voice-to-vault**](https://github.com/guillaumevele/voice-to-vault) | A small, provider-agnostic router for voice and transcript captures: config-driven routing, atomic writes and idempotence. |
| [**gesture-jellyfish**](https://github.com/guillaumevele/gesture-jellyfish) | An interactive Three.js artwork controlled by webcam gestures, with a mouse fallback and a public static demo. |

## How I work

- **Separate invariants from checks.** Byte preservation can hold by construction;
  syntax, tests and runtime behavior remain checks that can fail.
- **Require evidence for completion.** A build is useful evidence, but not proof of
  runtime behavior, visual quality or production safety.
- **Fail closed when proof is missing.** Surface uncertainty, abstention and human
  approval states instead of converting them into a success claim.

## Product context

My private work spans medical, legal and on-device products. The repositories
above are the deliberately public, inspectable part of that practice; no private
product data is used as public evidence.

## Links

- Website — https://www.guillaumevele.fr
- LinkedIn — https://www.linkedin.com/in/guillaumevele
- MissTram (hackathon, 2nd of 50) — https://github.com/ahead-of-time-2026/misstram-ai
- Voxtral Q8_0 PR — https://github.com/TrevorS/voxtral-mini-realtime-rs/pull/15
