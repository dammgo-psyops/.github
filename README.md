# dammgo psyops — Organization Profile Repository (`.github`)

> [!ABSTRACT]
> This repository (`dammgo-psyops/.github`) serves as the administrative and identity root for the **dammgo psyops** organization on GitHub ([github.com/dammgo-psyops](https://github.com/dammgo-psyops)).

In accordance with GitHub's organization profile convention, this repository separates two distinct surfaces:

- **`profile/README.md`**: The public organization profile rendered on the homepage of [github.com/dammgo-psyops](https://github.com/dammgo-psyops).
- **`README.md`** *(this file)*: The technical repository documentation for engineers, auditors, and autonomous agents inspecting the `.github` infrastructure.

---

## 01. Repository Topology

```text
dammgo-psyops/.github (local: dammgo-psyops-github-profile/)
├── profile/
│   ├── assets/
│   │   └── logo.svg          # Vector organization wordmark (violet-indigo #8B5CF6 accent)
│   └── README.md             # Public organization profile rendered on GitHub
├── .fcg/                     # Fractal Cognitive Governance (ZTAA topology)
│   ├── routing.json          # Domain routing and parent constraints (dammgo-psyops)
│   └── contracts/            # Signed agent contracts
├── CHANGELOG.md              # Release and structural change history
├── README.md                 # Technical repository overview (this file)
└── .gitignore
```

## 02. Identity & Design Standards

- **Clinical Sobriety:** Public surfaces follow the *Engineering Longevity* standard—clean, structured Markdown without badge clutter or transient marketing copy.
- **Vector-First Brand Mark:** `profile/assets/logo.svg` uses standalone outlined `<path>` geometry with violet-indigo (`#8B5CF6`) accenting and zero external font dependencies.
- **Strict Operational Confidentiality:** Internal operations and active research campaigns remain strictly private; public surfaces expose only high-level research focus and institutional identity.

## 03. Governance (FCG / ZTAA)

This repository includes an `.fcg/` matrix conforming to **Fractal Cognitive Governance (FCG v1.0)**:

- **Logical Identity:** `domain_id: "dammgo-psyops-github-profile"`, `domain_type: "project"`, with `requires_parent: "dammgo-psyops"` defined in [`.fcg/routing.json`](./.fcg/routing.json).
- **Zero-Trust Agentic Architecture (ZTAA):** Structural mutations and compliance checks are mediated by scoped subordinate contracts (`fcg_topologist_01` and `fcg_compliance_auditor_01`).

---

*Engineered by **dammgo psyops** — Engineering Longevity.*
