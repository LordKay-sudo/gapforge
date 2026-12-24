# GapForge — implementation roadmap

**Repo:** [gapforge](https://github.com/LordKay-sudo/gapforge)  
**Design:** [GAPFORGE.md](./GAPFORGE.md) · HITL: [HUMAN_IN_THE_LOOP.md](./HUMAN_IN_THE_LOOP.md) · Discern: [DISCERN.md](./DISCERN.md)  
**Ecosystem:** [ECOSYSTEM.md](./ECOSYSTEM.md) · OntoHarness demo: [ONTOHARNESS_DEMO.md](./ONTOHARNESS_DEMO.md)

GapForge is the product home for stalled-program gap hunting. Agents propose. Humans dispose. This is educational / research tooling, not clinical decision support.

---

## Positioning

Translational **gap hunter** for stalled or failed-but-promising drug programs. Credibility comes from a clear context of use, risk tiers L0–L3, dual-channel evidence, provenance exports, and a mandatory human review step before any L2 card is treated as a team conclusion.

| Do | Don't |
|----|--------|
| Assemble graph, trial, and literature evidence into gap hypotheses | Generate molecules, doses, or patient advice |
| Keep L2 cards in `needs_review` until a human decides | Auto-approve high-stakes claims |
| Cite sources and export review bundles | Treat association scores as causal proof |
| Use OntoHarness + Discern as gates before approve | Silently write LLM-extracted edges into the main fact graph |

---

## Shipped

| ID | Task | Done when |
|----|------|-----------|
| ✓ **G0** | [GAPFORGE.md](./GAPFORGE.md) — COU, risk tiers L0–L3, taxonomy, non-goals | Design doc merged |
| ✓ **G1** | Neo4j Program/Drug/Trial/GapHypothesis/Review + PROV edges | `init.cypher` + ontology docs |
| ✓ **G2** | Flurizan educational case seed | `data/gapforge/flurizan_case.json` + `seed_gapforge.py` |
| ✓ **G2b** | Astegolimab COPD educational case (Phase 2b→3 miss) | `astegolimab_case.json`; seed loads all `data/gapforge/*.json` |
| ✓ **G3** | API: programs, gaps, critic, reviews, review-bundle | `/api/v1/programs`, `/gaps`, `/reviews` |
| ✓ **G4** | UI: `/programs`, `/program/:id`, `/gaps/review` | HITL queue ships |
| ✓ **G5** | embabel-mcp GapForge tools + `research_program_gaps` | plan/dossier/propose/critic/export |
| ✓ **G6** | Discern I/O weighing + HITL gate in UI | `docs/DISCERN.md`, `/api/v1/discern`, review-queue panel |
| ✓ **G7** | Persist Discern on gap nodes for approve gate | `POST /gaps/{id}/discern` stores `discern_json`; UI + MCP |
| ✓ **G8** | OntoHarness L2 semantic gate + RDF bridge + MCP + demo pack | ontology-validate, HITL panel, `approved_rdf_turtle`, `GET /export/approved-rdf`, full-stack compose |

Companion data plane: kg-rag ClinicalTrials + PeerLens filter ([kg-rag docs](https://github.com/LordKay-sudo/kg-rag-demo/blob/main/docs/GAPFORGE_DATA_PLANE.md)). Semantic gate: [OntoHarness](https://github.com/LordKay-sudo/ontoharness).

---

## Next

| ID | Task | Done when |
|----|------|-----------|
| **G9** | React web unit tests + CI `vitest` | Review queue, program pages, and API client have tests that run in GitHub Actions |
| **G10** | Python lint in CI (`ruff`) | API job fails on lint errors, matching PeerLens |
| **G11** | Additional educational case study | A third public program seed loads through the same HITL path |
| **G12** | Hosted demo or recorded walkthrough kept current | README media matches the current review queue and OntoHarness gates |
| **G13** | Optional auth for any public deploy | Neo4j and write APIs are not anonymously reachable |

Lineage note: [bioinsight-graph](https://github.com/LordKay-sudo/bioinsight-graph) still carries GapForge routes from the original split. New GapForge work lands in this repo.

---

## Explicit non-goals

- De novo molecule design or synthesis planning
- Clinical decision support or dosing advice
- Regulatory-grade credibility claims without wet-lab / clinical validation
- Replacing Open Targets, ChEMBL, ClinicalTrials.gov, or FDA systems
- Auto-approving L2 hypotheses
- LLM-primary writes into the curated target–disease graph

---

*Update ✓ rows as you ship. Design constraints stay in [GAPFORGE.md](./GAPFORGE.md).*
