## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> MDS-Onto · Independent study guide

[Explore MDS-Onto in WebVOWL](https://webvowl.thompsonaxiomata.com/#mds-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#mds-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/mds/) · [Publisher resource](https://mdsonto-portal.com/ontologies/MDS-ONTO)

0.3.1.77 · SDLE Research Center. Complete publisher Turtle file. This release uses the w3id.org namespace. [Publisher source](https://cwrusdle.bitbucket.io/files/MDS_Onto.ttl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="MDS-Onto architecture: top level, materials data science"></a>

**[About this map](axiomata/README.md)**

<p align="center"><a href="https://thompson-axiomata.github.io/onto_management/"><img src="https://raw.githubusercontent.com/thompson-axiomata/onto_management/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of MDS-Onto, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/onto_management/) · 2,774 classes, 527 properties |
| **Persistent IRI** | <https://w3id.org/mds> ([W3ID](https://w3id.org/)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/mds> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/mds/> |
| **License** | [CC BY-SA 4.0](https://cwrusdle.bitbucket.io/files/MDS_Onto.ttl) |

Describes materials data across six modules including manufacture, characterization and exposure. The publisher reports mappings to CCO or other BFO-compliant ontologies.

```mermaid
flowchart LR
    A["Material sample"] -->|"undergoes"| B["Exposure test"]
    B -->|"produces"| C["Test record"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [cwru-sdle/onto_management](https://github.com/cwru-sdle/onto_management) at [`b2a5ba427d`](https://github.com/cwru-sdle/onto_management/commit/b2a5ba427db833e1f7a1ca2567463bed33f25449). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/onto_management/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=onto_management">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=onto_management">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=onto_management">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=onto_management">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=onto_management">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=onto_management">Book a call</a></p>

---

# MDS-Onto Ontology Management Pipeline

Welcome to the **MDS-Onto** (Materials Data Science Ontology) management repository, developed by the **SDLE Research Center** at Case Western Reserve University.

To keep MDS-Onto modular, human-readable, and logically consistent, this repository uses an automated Python + RDF Named Graph pipeline (`rdflib`, `pyshacl`, `owlready2`, and `Flask`). Instead of manually editing a single massive Turtle file, terms are organized into a **two-level domain hierarchy** (`Major Domain` -> `Sub-Domain`) and compiled into `MDS-Onto.ttl` with sub-domain terms grouped together.

---

## 🚀 Where to Start (First-Time Setup)

### 1. Prerequisites
Ensure you have the following installed on your machine:
* **Python 3.9+**
* **Java Runtime Environment (JRE / JDK 11+)** — *Required by `owlready2` to run the HermiT OWL Reasoner.*

### 2. Clone & Install Dependencies
```bash
git clone <your-repo-url>
cd onto_management

# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install required Python packages
pip install rdflib pyshacl owlready2 flask
```

### 3. Enable the Automated Pipeline & Git Pre-Commit Hook
Make the build script executable and (optionally) install the Git pre-commit hook so `MDS-Onto.ttl` is automatically validated and recompiled whenever you commit:

```bash
chmod +x run_pipeline.sh

# Optional: Install the Git pre-commit hook
cat << 'EOF' > .git/hooks/pre-commit
#!/usr/bin/env bash
set -e
echo "🔄 [Git Pre-Commit] Running MDS-Onto build & validation pipeline..."
./run_pipeline.sh build
git add MDS-Onto.ttl
echo "✅ [Git Pre-Commit] MDS-Onto.ttl recompiled and staged!"
EOF
chmod +x .git/hooks/pre-commit
```

### 4. Initialize the Domain Files (First Run Only)
If the `domains/` directory has not been populated yet, split `MDS_Onto.ttl` into its hierarchical Named Graph files:
```bash
./run_pipeline.sh split
```

---

## 📁 Repository Structure & Domain Hierarchy

```text
onto_management/
├── run_pipeline.sh                 # Master CLI orchestrator (split, build, audit, validate)
├── MDS_Onto.ttl                    # Compiled master ontology (grouped by sub-domain)
├── shapes.ttl                      # SHACL structural constraints (requires label & definition)
├── src/
│   ├── app.py                      # Lightweight Flask web form for submitting new terms
│   ├── bulk_ingest.py              # Bulk ingestion for submitting new terms to MDS-Onto 
│   ├── mds_onto_manager.py         # Named Graph splitter & grouped Turtle compiler
│   └── check_domain_conflicts.py   # Cross-domain definition, label & hierarchy auditor
├── domains/                        # ⭐ SINGLE SOURCE OF TRUTH (Edit files here!)
│   ├── _HeaderAndTaxonomy.ttl      # Prefixes, ontology metadata & mdsdom: hierarchy
│   ├── NoDomainSpecified.ttl       # Upper-level bridge terms (BFO/CCO) without a domain
│   ├── Chem/                       # Major Domain: Chemistry
│   │   ├── EnerMat.ttl             # Sub-Domain Named Graph
│   │   ├── Formulation.ttl
│   │   ├── FunctionalGroups.ttl
│   │   └── Reactions.ttl
│   ├── Charact/                    # Major Domain: Characterization (XRD, SEM, FTIR, etc.)
│   ├── BuiltEnv/                   # Major Domain: BuiltEnvironment (PV-Cell, PV-Module, PV-Site)
│   ├── Analysis/                   # Major Domain: Analysis (UQ, Analysis_Direct)
│   ├── Computation/                # Major Domain: Computation (CoarseGrained, ESC)
│   ├── Exposure/                   # Major Domain: Exposure (Accelerated)
│   ├── Geo/                        # Major Domain: Geospatial (GeoOutageOnto, Raster, etc.)
│   ├── MaterialsProcessing/        # Major Domain: MaterialsProcessing (DIW, LPBF, etc.)
│   ├── Modeling/                   # Major Domain: Modeling (netsem, Modeling_Direct)
│   └── General/                    # Major Domain: General
└── reports/                        # Auto-generated conflict & reasoning reports (git-ignored)
```

> ⚠️ **Golden Rule of Version Control:**  
> Never edit `MDS-Onto.ttl` or `domains/<Major>/_*_Combined.ttl` by hand! Always add or edit terms via the **Flask Web Form** or directly inside the relevant **`domains/<Major>/<SubDomain>.ttl`** file, then run `./run_pipeline.sh build`.

---

## 🛠️ Everyday Workflows

### Workflow A: Adding New Terms via the Web Form (Recommended)
The easiest way for researchers to add terms is through the built-in Flask web interface, which validates your term against SHACL and checks for cross-domain conflicts *before* saving.

1. Start the Flask server from the root directory:
   ```bash
   python3 src/app.py
   ```
2. Open **`http://127.0.0.1:5000/`** in your browser.
3. Fill in the **Term ID** (PascalCase), **Human Label**, **Superclass** (e.g., `RingCount` or `cco:ont00001294`), and **SKOS Definition**.
4. Select the **1. Major Domain Parent** (e.g., `Chem`) and **2. Target Sub-Domain** (e.g., `Formulation`), then click **Add to Hierarchy Pipeline**.
   * **If valid:** The app automatically updates `domains/<Major>/<SubDomain>.ttl` and recompiles `MDS-Onto.ttl` with all sub-domains grouped cleanly.
   * **If invalid:** The gatekeeper displays the SHACL violation or cross-domain definition conflict so you can fix it immediately.

---

### Workflow B: Editing Sub-Domain Turtle Files Directly
If you are adding bulk terms or complex OWL restrictions in a text editor:

1. Open the target sub-domain file in `domains/<MajorDomain>/<SubDomain>.ttl` (for example, `domains/Charact/XRD.ttl`).
2. Add or modify your terms (ensure every term includes `mds:inDomain mdsdom:<SubDomain>`).
3. Run the automated build & validation pipeline:
   ```bash
   ./run_pipeline.sh build
   ```
   This single command will:
   * **`[1/4]`** Reload all `domains/**/*.ttl` Named Graphs and compile a grouped `MDS-Onto.ttl`.
   * **`[2/4]`** Audit all domains for conflicting `skos:definition` strings, `rdfs:label` mismatches, and `rdfs:subClassOf` discrepancies (saving a report to `reports/ontology_conflicts.json`).
   * **`[3/4]`** Validate `MDS-Onto.ttl` against `shapes.ttl` using `pySHACL`.
   * **`[4/4]`** Run the **HermiT OWL Reasoner** to ensure there are no unsatisfiable classes or logical contradictions.

---

### Workflow C: Auditing Cross-Domain Conflicts Standalone
If a term exists in multiple domains (e.g., `mds:MeltTemperature` in both `EnerMat` and `MaterialsProcessing`), it is intentionally kept in all corresponding sub-domain files. However, its definition should not contradict itself across domains.

To run the conflict auditor at any time:
```bash
python3 src/check_domain_conflicts.py --mode domains --path domains --export reports/ontology_conflicts.json
```
* **🟢 Similarity >= 85%:** Harmonized across domains.
* **🟡 Moderate Conflict (40% – 84%):** Flagged in the report for wording unification.
* **🔴 Severe Conflict (< 40%):** Indicates two domains are using the same URI for two different concepts. Either unify the definition or split the term into two distinct domain-specific URIs.

---

### Workflow D: Adding a Brand-New Sub-Domain
To add a new sub-domain (e.g., `mdsdom:TEM` under `mdsdom:Charact`):
1. Open `domains/_HeaderAndTaxonomy.ttl` and declare the new `mdsdom:` class with an `rdfs:subClassOf` link to its Major Domain:
   ```turtle
   mdsdom:TEM a owl:Class ;
       rdfs:label "TransmissionElectronMicroscopy(TEM)"@en ;
       rdfs:subClassOf mdsdom:Charact ;
       skos:definition "..."@en .
   ```
2. Create `domains/Charact/TEM.ttl` (or restart `python3 src/app.py`, which will automatically detect `TEM` under `Charact` in the dropdown).
3. Run `./run_pipeline.sh build`.
