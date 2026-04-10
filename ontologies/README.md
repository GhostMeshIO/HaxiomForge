# Ontologies Directory

This directory contains **ontology definitions** – formal descriptions of conceptual frameworks used by the HaxiomForge engine.

## What is an Ontology?

In the HAX ecosystem, an ontology defines:

- A 5‑dimensional phase‑space coordinate `(participation, plasticity, substrate, temporal, generative)` that positions the framework.
- A set of **mechanisms** – detailed operational principles.
- A collection of **equations** (LaTeX) that formalise the framework’s dynamics.
- **Signature metrics** – numerical scores for novelty, alienness, elegance, density, coherence, Ricci scalar, etc.
- **Seed keywords** – terms that trigger this ontology during text‑seed processing.
- **Axiom influence** – ontological, epistemic, and methodological commitments.

Ontologies serve as blueprints for axiom generation and hybrid framework blending.

## File Format

Each ontology is stored as a **JSON file** (`.json`) conforming to the following minimal structure:

```json
{
  "NAME": {
    "name": "Human-readable name",
    "coordinates": [0.0, 0.0, 0.0, 0.0, 0.0],
    "core_pattern": "A central narrative description.",
    "mechanisms": ["Mechanism 1", "Mechanism 2", ...],
    "equations": ["LaTeX equation 1", "LaTeX equation 2", ...],
    "signature_metrics": {
      "novelty": 1.0,
      "alienness": 8.0,
      "elegance": 90.0,
      "density": 10.0,
      "coherence": 0.618,
      "ricci_scalar": 1.618,
      "cosmological_constant": 0.618,
      "planck_scale": 1.0,
      "sophia_point": false
    },
    "seed_keywords": ["keyword1", "keyword2", ...],
    "axiom_influence": {
      "ontological_commitment": "...",
      "epistemic_stance": "...",
      "methodological_preference": "..."
    }
  }
}
```

The top‑level key is the **framework identifier** (e.g. `"SEMANTIC_GRAVITY"`).

## Included Ontologies

| File | Framework | Description |
|------|-----------|-------------|
| `SEMANTIC_GRAVITY.json` | Semantic Gravity | Meaning curves the semantic manifold – language generates gravitational wells of significance. |
| `AUTOPOIETIC_COMPUTATIONAL.json` | Autopoietic Computational | Self‑referential computation bootstraps its own substrate. |
| `FRACTAL_PARTICIPATORY.json` | Fractal Participatory | Reality is a fractal of participatory events. |
| `CAUSAL_RECURSION_FIELD.json` | Causal Recursion Field | Time is a self‑generating causal recursion. |
| `THERMODYNAMIC_EPISTEMIC.json` | Thermodynamic Epistemic | Knowledge is thermodynamic – belief states have genuine thermodynamic costs. |
| *Other derived ontologies* | … | See individual JSON files for hybrid and specialised frameworks. |

## Usage

- The **API** (`/api/v1/ontologies`) reads all JSON files in this directory to serve framework metadata and definitions.
- The **forge engine** loads ontologies to:
  - Map seed texts to preferred frameworks.
  - Generate hybrid frameworks by blending coordinates, mechanisms, and equations.
  - Discover novel ontologies via clustering of axioms.
- **Researchers** can add new ontologies by placing a correctly formatted JSON file here. The API will pick it up on next request (or after a restart).

## Adding a New Ontology

1. Create a new JSON file with a unique name (e.g. `MY_NEW_FRAMEWORK.json`).
2. Ensure all required fields are present (see schema above).
3. Place the file in this directory.
4. Verify that the API’s `GET /api/v1/frameworks` and `GET /api/v1/ontologies` endpoints list the new framework.

> **Note**  
> The 5D coordinates must lie within the bounds:  
> `participation ∈ [0,1]`, `plasticity ∈ [0,1.5]`, `substrate ∈ [0,1]`, `temporal ∈ [0,1]`, `generative ∈ [0,1]`.

---

*Part of the HaxiomForge project – [Main README](../README.md)*
