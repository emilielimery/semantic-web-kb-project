# Scientific KB — RAG with SPARQL Generation

**Course:** Semantic Web & Data Mining  
**Authors:** Emilie LIMERY — Thibaut LEMARIE  
**Class:** DIA4

---

## File Layout

```
rag-lab (TP6)/
├── initial_kb.ttl          # Local ontology + 26 seed scientists
├── expanded_kb_clean.nt    # Full expanded KB (382k triples)
├── tp6_rag_kb.ipynb        # Main RAG notebook (instead of lab_rag_sparql_gen.py)
└── README.md               # This file
```
Structure du projet TP6:
- Notebooks dans le dossier racine
- Fichiers RDF/TTL et modèles dans le même dossier
- Captures d'écran pour illustration
---

## Requirements

```bash
pip install rdflib requests
```

Ollama must be installed and running:

```bash
# Install Ollama: https://ollama.com/download
ollama serve                  # start the server (keep this terminal open)
ollama pull gemma:2b          # download the model (first time only)
```

Verify Ollama is running:
```bash
curl http://localhost:11434/api/generate \
  -d '{"model":"gemma:2b","prompt":"hello","stream":false}'
```

---

## Usage

### Run the notebook
Open `tp6_rag_kb.ipynb` in Jupyter and run cells in order:
```bash
jupyter notebook tp6_rag_kb.ipynb
```

Run all cells sequentially. The interactive chatbot is in the last code cell —
type your question and press Enter. Type `quit` to stop.

### Recommended questions
- `Which scientists work in Physics?`
- `Which scientists won the CopleyMedal?`
- `What field does Alan Turing work in?`
- `Which scientists are affiliated with Cambridge University?`
- `What awards did Albert Einstein receive according to Wikidata?`

## How It Works

1. **Load** — loads `initial_kb.ttl` (schema) and `expanded_kb_clean.nt` (queries)
2. **Schema summary** — extracts prefixes, predicates, classes, sample triples
3. **Baseline** — asks the LLM the question directly (no KB context)
4. **SPARQL generation** — prompts the LLM to generate a SPARQL query from the schema
5. **Execution** — runs the SPARQL query against the full expanded KB with rdflib
6. **Self-repair** — if the query fails, sends the error back to the LLM for correction
7. **Answer** — the LLM reformulates the raw SPARQL results as a natural language answer

---

## Machine Specs (for report)
- Model: `gemma:2b` (via Ollama)
- Graph: `expanded_kb_clean.nt` merged with `initial_kb.ttl` — 382,893 triples total
- Entities: 33,127 — Relations: 325
- Source: Wikidata expansion anchored on 26 seed scientists
- Python: 3.10+, rdflib 7.x, requests 2.x, Ollama 0.x
