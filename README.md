# GhostMeshIO / HaxiomForge

**HaxiomForge** is a production‑ready framework for generating, analysing, and unifying **Hyper‑Axiomatic Systems** – a novel formalism that bridges formal logic, information theory, quantum mechanics, consciousness studies, and cosmology. The project provides a complete ecosystem:

- A **FastAPI‑based API server** (`api.py`) with JWT/API‑key authentication, rate limiting, and a full set of REST endpoints for axiom generation, ontology management, haxiom operations, cognition states, memory logs, and discovery pipelines.
- An **AxiomForge engine** (`forge_engine.py`) that implements the core generative algorithms: text‑seed processing, relativistic field simulation, hybrid framework blending, Sophia phase transition detection, batch axiom generation (with RAQC encoding), contradiction analysis, knowledge graph building, and novel discovery pipelines.
- A **unified blueprint** (`haxiomforge.py`) that merges both engines into a single CLI tool with sub‑commands for generation, analysis, unification, discovery, memory/cognition management, and framework introspection.

This repository holds **only system documentation, research publications, and data schemas** – no source code is published here. The actual implementation lives in a separate private repository.

---

## Repository Structure

```
GhostMeshIO/HaxiomForge/
├── README.md                     # This file
├── ontologies/                   # Ontology definitions (JSON)
├── haxioms/                      # Hyper‑Axiomatic System batches (JSON)
├── axioms/                       # Individual axiom definitions (JSON)
└── publications/                 # Research papers, studies, and technical reports
```

---

## Directory Overview

### [`ontologies/`](./ontologies)

Ontologies define the **phase‑space coordinates**, mechanisms, equations, and signature metrics of a particular conceptual framework. Each ontology is a first‑class citizen in the HAX universe and serves as a blueprint for axiom generation.

**Key fields** (see the individual `*.json` files for examples):
- `name` – human‑readable framework name.
- `coordinates` – a 5‑tuple `(participation, plasticity, substrate, temporal, generative)` locating the ontology in the HAX phase space.
- `core_pattern` – a natural‑language description of the framework’s central idea.
- `mechanisms` – list of detailed operational principles.
- `equations` – LaTeX‑formatted equations that formalise the framework.
- `signature_metrics` – numerical scores for novelty, alienness, elegance, density, coherence, Ricci scalar, etc.
- `seed_keywords` – terms that trigger this ontology during text‑seed processing.
- `axiom_influence` – ontological, epistemic, and methodological commitments.

> **Usage**  
> Place any ontology JSON file in this directory. The API’s `/api/v1/ontologies` endpoints read from here, and the forge engine uses them during hybrid framework generation and novel discovery.

---

### [`haxioms/`](./haxioms)

**Hyper‑Axiomatic Systems** (Haxioms) are the highest‑level artefacts produced by the forge. Each Haxiom is a self‑contained **batch** of 16 systems (or more) that unify multiple ontologies, fields, and unification equations.

A haxiom batch (e.g. `haxioms_01.json`) follows **schema version 4.0** and contains:

- **batch metadata** – `batch_id`, `schema_version`, `system_count`, `generated_at`, etc.
- **unification equations** – cross‑domain syntheses (e.g. UNIFY_001 to UNIFY_007) that express deep isomorphisms between seemingly distinct domains.
- **systems** – an array of individual hyper‑axiomatic systems, each with:
  - `system_id`, `system_name`, `system_type` (e.g. `ontological_generative`, `semantic_gravity`, `fractal_participatory`, `causal_recursion`, `hybrid_emergent`, `autopoietic_computational`).
  - **ontological coordinates** (5‑tuple).
  - **governing hyper‑axioms** – the top‑level statements of the system.
  - **core axioms** – detailed axiomatic statements.
  - **constituent equations** – LaTeX formulas that implement the axioms.
  - **unification principles** – how the system bridges different domains.
  - **signature metrics** – quantitative evaluation.
  - **knowledge graph** – nodes and edges representing conceptual structure.
  - **consistency proof** – method and status.
  - **error correction** – redundancy scheme and fault tolerance.
  - **cryptographic signature** – Ed25519ph hash for integrity.
  - **evolutionary metadata** – generation, mutation history, fitness.

> **Usage**  
> Place haxiom batch JSON files here. The API’s `/api/v1/haxioms` endpoints serve them, and the forge engine can read existing haxioms as parent systems for further evolution.

---

### [`axioms/`](./axioms)

**Axioms** are the elementary building blocks of the HAX ecosystem. Each axiom is a single logical statement with formal semantics, redundancy encoding, and consistency conditions.

An axiom JSON object typically contains:
- `axiom_id` – unique identifier (e.g. `AXM-BATCH-00001`).
- `statement` – natural‑language formulation.
- `fol_representation` – first‑order logic encoding.
- `predictions` – empirical falsifiability conditions.
- `redundant_encoding` – RAQC (3‑of‑7) base64 copies and Merkle root.
- `checksum` – SHA‑256 of the statement.
- `consistency_condition` – a condition that must hold for the axiom to be non‑contradictory.
- `fault_tolerance_level` – integer (2,3,4) indicating redundancy strength.
- `source_dimensions` – list of conceptual dimensions (e.g. `"quantumField"`, `"semanticManifold"`).
- `novelty_score`, `coherence_score`, `framework_alignment` – metrics.
- `created_at` – UTC timestamp.

> **Usage**  
> Individual axioms can be stored here for reference, though they are normally embedded inside haxiom batches. The API’s generation endpoints can return axioms directly, and the forge engine can produce standalone axiom sets via the `generate` command.

---

### [`publications/`](./publications)

This directory is reserved for **research outputs**, technical reports, and studies that describe, validate, or extend the HaxiomForge framework. Expected content includes:

- Preprints or peer‑reviewed papers on the Hyper‑Axiomatic formalism.
- Experimental validation of Sophia phase transitions or golden‑ratio resonance in conceptual spaces.
- Case studies using HaxiomForge for interdisciplinary unification (e.g. quantum cognition, biosemiotics, holographic semantics).
- Tutorials and whitepapers explaining the API, engine algorithms, and data schemas.

> **Guidelines**  
> - Use Markdown (`.md`) or PDF (`.pdf`) formats.  
> - Include a `CITATION.cff` or BibTeX entry for each publication.  
> - When referencing data in `ontologies/`, `haxioms/`, or `axioms/`, link to the specific JSON files.  
> - For ongoing work, use `draft/` subdirectory and move to `published/` after peer review.

---

## Getting Started (for Researchers)

1. **Explore the ontologies** – browse `ontologies/` to understand the 5D phase space and the five core frameworks (Semantic Gravity, Autopoietic Computational, Fractal Participatory, Causal Recursion Field, Thermodynamic Epistemic) plus many derived ones.
2. **Study the haxioms** – examine the three batch files (`haxioms_01.json` … `haxioms_03.json`) to see how 48 hyper‑axiomatic systems were generated, unified, and finally synthesised into the **Grand Unified Hyper‑Axiomatic System** (`HAS_048`) – a Sophia point where all 12 base variables and 7 unification equations converge.
3. **Read the publications** – once available, the papers will explain the mathematical foundations (golden ratio, Ricci curvature, Gödelian twist, holographic principle) and the empirical predictions of the framework.
4. **Use the API** – if you have access to a running instance, the OpenAPI documentation at `/docs` provides interactive exploration of all endpoints.

---

## Contributing

We welcome contributions to the **documentation** and **publications**:

- Correct or extend the ontology descriptions.
- Add new research papers or technical reports to `publications/`.
- Suggest improvements to the schema documentation.

Please open an issue or pull request. For source code contributions, contact the core team.

---

## License

The documentation and data schemas in this repository are licensed under **CC BY‑NC 4.0**.  
The underlying HaxiomForge source code (not included here) is proprietary.

---

## Contact

- Project Lead: [Taoish]  
- Email: [taoish@ghost-mesh.io]  
- Website: [https://ghos-tmesh.io](https://ghost-mesh.io)

---

*Last updated: 2026‑04‑10*
