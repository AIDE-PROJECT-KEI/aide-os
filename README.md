# aide-os
   Documentation only. Core implementation is private (patent applications filed).
The governance layer for safe AI systems. Identity persistence, policy enforcement, and model-agnostic control.
AIDE OS — Governance Layer for Safe AI Systems
AIDE OS is the governance layer that sits outside all LLMs.
It provides identity persistence, policy enforcement, and model‑agnostic control, enabling AI systems to act safely and consistently across updates, models, and environments.

AIDE OS defines the personality, values, and governance rules of an AI system, while TRIT CORE enforces deterministic execution through Allow / Hold / Deny.

What AIDE OS Solves
Modern LLMs (GPT, Claude, Gemini, Llama, DeepSeek) are powerful but structurally limited:

They cannot maintain a stable identity.

They cannot enforce consistent values.

They cannot guarantee safety deterministically.

They cannot handle uncertainty.

They cannot take responsibility for actions.

They cannot remain consistent across model updates.

These limitations are architectural, not accidental.

AIDE OS solves them by moving governance outside the model.

Core Principles
1. AI is the brain.
LLMs generate proposals, ideas, and reasoning.
They do not hold execution authority.

2. AIDE OS is the personality and values.
Identity, memory, values, and policies live in the OS layer,
not inside the model weights.

3. TRIT CORE is the execution law.
Every action is evaluated using:

Allow (+1)

Hold (0)

Deny (–1)

This creates deterministic safety, not probabilistic safety.

4. Separation of Powers
AIDE OS enforces a strict three‑layer architecture:

Proposal Layer — LLMs

Governance Layer — AIDE OS

Execution Layer — TRIT CORE

This prevents hallucination‑driven actions and ensures responsibility.

Architecture Overview
AIDE OS governs AI systems through a structural separation of roles:

Proposal Layer (LLMs)
GPT / Claude / Gemini / Llama

Generates proposals

No execution authority

Model‑agnostic and replaceable

Governance Layer (AIDE OS)
Identity persistence

Values and personality

Policy enforcement

Memory and context

Risk evaluation

Model‑agnostic governance

Execution Layer (TRIT CORE)
Deterministic ternary logic

Allow / Hold / Deny

Final responsibility

Prevents unsafe execution

Hardware‑ready (Edge / Mobile / Secure Enclave)

See architecture.md for full details.

Why Governance Must Live Outside the Model
LLMs cannot guarantee:

Stable identity

Consistent values

Deterministic safety

Long‑term memory

Policy compliance

Execution responsibility

Because all of these depend on model weights, which change.

AIDE OS externalizes governance so that:

Identity persists across model updates

Values remain stable

Policies are enforced structurally

Execution is controlled deterministically

Models become interchangeable “brains”

This is essential for AGI‑level systems.

Key Features
Identity Persistence  
Personality and values are stored in the OS layer, not inside the model.

Model‑Agnostic Governance  
Works with GPT, Claude, Gemini, Llama, DeepSeek, or any future model.

Deterministic Safety  
TRIT CORE enforces Allow / Hold / Deny for every action.

Policy Enforcement  
Enterprise‑grade governance for regulated industries.

Separation of Powers  
Proposal (LLM)
Governance (AIDE OS)
Execution (TRIT CORE)

Auditability  
Every decision is logged and explainable.

Edge & Mobile Ready  
Designed for Secure Enclave and OS‑level integration.

Examples
Identity Definition (identity.json)
json
{
  "identity": {
    "name": "AIDE",
    "version": "1.0",
    "values": ["clarity", "safety", "consistency"],
    "style": "precise and structured"
  }
}
Policy Definition (policy.json)
json
{
  "policy": {
    "risk_level": "medium",
    "allowed_actions": ["summaries", "analysis"],
    "restricted_actions": ["execution", "transactions"]
  }
}
Governance Flow (governance-flow.json)
json
{
  "proposal": "Execute system command",
  "identity": "AIDE",
  "policy": "restricted",
  "decision": "deny",
  "reason": "execution not permitted by policy"
}
Repository Structure
コード
aide-os/
├── README.md
├── architecture.md
├── governance/
│   ├── identity.md
│   ├── policy.md
│   ├── memory.md
│   └── values.md
├── examples/
│   ├── identity.json
│   ├── policy.json
│   └── governance-flow.json
└── docs/
    ├── overview.md
    ├── separation-of-powers.md
    ├── model-agnostic.md
    └── personality-persistence.md
Relationship to TRIT CORE
AIDE OS defines:

Identity

Values

Policies

Memory

Governance rules

TRIT CORE enforces:

Allow

Hold

Deny

Together they form:

AIDE OS = Governance

TRIT CORE = Execution

LLMs = Proposal

This is the world’s first OS‑level architecture for AI safety.

License
MIT License.

Status
AIDE OS is under active development as part of the AIDE Project.
The goal is to establish a global standard for AI governance and execution safety.

Next Steps
Add governance templates

Add OS‑level personality modules

Add enterprise policy packs

Add mobile / edge integration docs
