# radiopharm-target-agent

A multi-agent AI system for **radiopharmaceutical target assessment, safety screening, and comparative prioritisation**, built using the [Google Agent Development Kit (ADK)](https://github.com/google/adk).

Given candidate target genes, a clinical indication, and a radionuclide payload context (e.g., $^{177}\text{Lu}$, $^{225}\text{Ac}$, $^{212}\text{Pb}$, $^{68}\text{Ga}$), this system conducts multi-modal biomedical research across primary databases and generates an **auditable, deterministically scored target scorecard** backed by immutable provenance and source references.

---

## 🌟 Key Capabilities

* **Tumour vs. Normal Selectivity Contrast:** Evaluates macro contrast ratios across bulk RNA-seq (GTEx, TCGA) and protein immunohistochemistry (Human Protein Atlas / HPA).
* **Organ-at-Risk (OAR) Safety Screening:** Computes organ toxicity risk across critical tissue panels (kidney, bone marrow, salivary glands, liver, etc.), accounting for blood-brain barrier (BBB) protection and vector delivery accessibility.
* **Single-Cell Compartment Specificity & Heterogeneity:** Leverages curated single-cell transcriptomic atlases (Cell2Sentence / AnnData) to verify target localization in malignant epithelial cells vs. cancer-associated fibroblasts (CAFs) or immune stroma.
* **Target Dynamics & Biophysics:** Evaluates extracellular membrane accessibility, endocytic internalization kinetics (critical for lysosomal trapping of radiometal payloads), and circulating antigen shedding liabilities.
* **Clinical Pipeline Maturity:** Automated querying and parsing of clinical trials via ClinicalTrials.gov API v2 to identify existing radiopharmaceutical therapeutics (RLTs) or diagnostic radiotracers.
* **Literature & Dosimetric Synthesis:** Full-text PubMed/PMC extraction for radiation absorbed doses ($\text{Gy/GBq}$), dose-limiting toxicities (DLTs), and overall response rates (ORR).

---

## 🏗️ Multi-Agent System Architecture

The pipeline uses a hybrid **Sequential + Parallel Multi-Agent Architecture** defined in [`radiopharm_target_agent/agent.py`](radiopharm_target_agent/agent.py):

```mermaid
flowchart TD
    A["Planner Agent (LlmAgent)"] --> B["Parallel Gather Agent (ParallelAgent)"]
    
    subgraph Specialists ["Specialist Evidence Gathering"]
        B1["Expression Specialist"]
        B2["Clinical Specialist"]
        B3["Literature Specialist"]
    end

    B --> B1
    B --> B2
    B --> B3
    
    B1 & B2 & B3 --> C["Target Biology Specialist (LlmAgent)"]
    C --> D["Deterministic Python Scorer (scorer.py)"]
    D --> E["Writer Agent (LlmAgent)"]
    E --> F["Auditable Target Prioritisation Briefing (Markdown)"]
```

1. **Planner Agent:** Resolves target input aliases to canonical HGNC gene symbols (e.g., resolving `PSMA` to `FOLH1`, `HER2` to `ERBB2`) with explicit disambiguation.
2. **Parallel Gather Agent:** Concurrently queries HPA/GTEx expression databases, ClinicalTrials.gov API v2, and PubMed/PMC literature archives.
3. **Target Biology Specialist:** Analyzes cell-surface membrane topology, endocytic internalization, and soluble antigen shedding liabilities.
4. **Deterministic Python Scorer:** Evaluates 8 weighted scoring axes in pure Python without LLM numerical hallucination.
5. **Writer Agent:** Synthesizes the evidence bundle and scorecard into a publication-ready Markdown briefing.

---

## 🛡️ Key Design & Anti-Hallucination Principles

1. **Evidence is Typed, Not Prose:** All specialist modules emit validated `Claim` objects.
2. **Anti-Hallucination Source Enforcement:** A measured claim without a source attribution cannot be constructed (`Claim(status="measured", sources=[])` raises a Pydantic `ValidationError`).
3. **Deterministic Math Engine:** All numeric scores (0.0 to 10.0) and candidate rankings are generated deterministically in [`scorer.py`](radiopharm_target_agent/scorer.py) using configuration parameters in [`weights.yaml`](weights.yaml).
4. **Strict Hard Gates:**
   * **Cell-Surface Membrane Gate:** Rejects intracellular (nuclear, cytosolic) proteins inaccessible to intact radioligands (e.g., `MKI67`, `TP53`).
   * **Tumour Selectivity Gate:** Rejects targets with ubiquitous normal tissue expression (T/N contrast ratio < 2.0x).
   * **Cross-Specialist Consistency Gate:** Halts execution upon detecting contradictory facts across specialist outputs.
5. **Explicit Missing Data Handling:** Distinguishes between `not_detected` (gene queried but absent, penalized) and `no_atlas_for_indication` (data unavailable, non-penalizing withheld score).

---

## 🚀 Quickstart Guide

### Prerequisites

* Python 3.11+
* [Poetry](https://python-poetry.org/)

### 1. Installation

Clone the repository and install dependencies using Poetry:

```bash
git clone https://github.com/soheilage/radiopharm-target-agent.git
cd radiopharm-target-agent
poetry install
```

### 2. Environment Configuration

Copy the example environment file and configure your credentials:

```bash
cp .env.example .env
```

Edit `.env` to set your Gemini model and API keys:

```ini
GEMINI_MODEL_ID=gemini-2.5-pro
NCBI_EMAIL=your-email@example.com
# Optional: NCBI_API_KEY=your_ncbi_key
```

### 3. Running Comparative Target Prioritisation

Evaluate and rank candidate targets using the CLI engine:

```bash
# Compare prostate cancer targets for Lutetium-177 RLT
poetry run python query_agent.py \
  --targets FOLH1 STEAP1 TMEFF2 DLL3 \
  --indication "metastatic castration-resistant prostate cancer" \
  --isotope "Lu-177" \
  --output prostate_targets_briefing.md
```

### 4. Running the Test Suite

Run the full suite of unit, integration, and remediation tests:

```bash
poetry run pytest
```

---

## ⚙️ Configuration

* **Scoring Weights & Caps ([`weights.yaml`](weights.yaml)):** Adjust evaluation axis weights, evidence tier caps, and isotope-specific strictness multipliers (e.g., alpha vs. beta emitter parameters).
* **Single-Cell Atlas Registry ([`atlas_registry.yaml`](radiopharm_target_agent/specialists/expression_specialist/atlas_registry.yaml)):** Map clinical indication keys to curated single-cell datasets with cryptographic SHA-256 state locking.

---

## 📄 License

This project is licensed under the Apache 2.0 License - see the `LICENSE` file for details.
