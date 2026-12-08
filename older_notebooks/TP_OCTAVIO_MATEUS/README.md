TP Web Sémantique (Python only) — Bacteria / Antibiotics

This folder contains a small guided practical session to review the basics of RDF, RDFS, OWL, SPARQL and rule-based reasoning (SWRL idea), using only Python notebooks.

What is included
- TP_Bacteria_PythonOnly.ipynb: the guided notebook (text + code + expected outputs)
- outputs/: generated files (Turtle / RDFXML + a PNG view of the graph)
- requirements.txt: Python dependencies

How to run (tested with Python 3.10+)
1) Create and activate a virtualenv (recommended)
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate

2) Install dependencies
   pip install -r requirements.txt

3) Start Jupyter
   jupyter lab
   # or: jupyter notebook

4) Open and run
   TP_Bacteria_PythonOnly.ipynb

Outputs
Running the notebook creates these files in outputs/:
- bacterias_kb_raw.ttl  (facts only, before schema)
- bacterias_kb.ttl       (RDF/Turtle)
- bacterias_kb.owl       (RDF/XML, still just RDF under the hood)
- graph_overview.png     (quick visual overview)

Notes
- The example dataset is intentionally small (a few bacteria, diseases, antibiotics), so that the triples remain readable.
- “SWRL” is shown as a rule in SWRL syntax, but the actual execution is done in Python (forward-chaining) and via SPARQL CONSTRUCT, without Protégé.
