# Knowledge Graphs @ FIZ Karlsruhe

This repository is a personal learning archive and technical portfolio for hands-on exercises, implementations, experiments, and learning notes from the Knowledge Graphs course at FIZ Karlsruhe and Karlsruhe Institute of Technology (KIT). It will grow as course materials are completed and added.

The repository documents personal work and learning. It is not an official source of course materials or an official syllabus. No hands-on sessions have been documented here yet.

## Learning objectives

The repository is intended to support learning how to:

- Represent knowledge with graph data models and semantic web standards.
- Query, construct, and explore knowledge graphs.
- Develop and evaluate knowledge graph technologies through practical work.
- Document implementations, results, challenges, and references clearly.

## Technology stack

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![RDFLib](https://img.shields.io/badge/RDFLib-RDF%20tools-4B8BBE)](https://rdflib.readthedocs.io/)
[![SPARQL](https://img.shields.io/badge/SPARQL-querying-E97627)](https://www.w3.org/TR/sparql11-overview/)
[![JupyterLab](https://img.shields.io/badge/JupyterLab-notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

The Python environment includes RDF and SPARQL tools, data and graph libraries, visualization packages, and Jupyter. See [`requirements.txt`](requirements.txt) for the package list.

## Hands-on sessions

Sessions will be added as they are completed. The topics below are potential areas of study, not confirmed course sessions or an official syllabus.

| Session | Topic | Description | Technologies | Status | Link |
| --- | --- | --- | --- | --- | --- |
| — | No sessions documented yet | Future exercises will be added after completion; no assignments or results are included yet. | — | Not started | [Session template](hands-on/template/README.md) |

Potential topics for future learning include RDF and Turtle, RDFS and OWL, SPARQL queries, ontology engineering, knowledge graph construction, Linked Open Data, knowledge graph visualization, knowledge graph embeddings, knowledge graph completion, graph neural networks, and knowledge graphs and large language models.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── hands-on/
│   ├── README.md
│   └── template/
│       ├── README.md
│       ├── notebooks/
│       ├── data/
│       ├── queries/
│       ├── src/
│       └── results/
├── notes/
├── resources/
└── assets/
    └── images/
```

- [`hands-on/`](hands-on/README.md): completed hands-on work and the reusable session template.
- [`notes/`](notes/): personal course and study notes.
- [`resources/`](resources/): useful references and learning resources.
- [`assets/images/`](assets/images/): images used by repository documentation.

## Environment setup

Python 3.10 or newer is recommended. Create and activate a virtual environment, then install the listed packages:

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies and register the environment as a Jupyter kernel:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name knowledge-graph-of-fiz
jupyter lab
```

## Learning resources

- [FIZ Karlsruhe](https://www.fiz-karlsruhe.de/)
- [Karlsruhe Institute of Technology (KIT)](https://www.kit.edu/)
- [W3C RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/)
- [W3C SPARQL 1.1 Overview](https://www.w3.org/TR/sparql11-overview/)
- [RDFLib documentation](https://rdflib.readthedocs.io/)
- [NetworkX documentation](https://networkx.org/documentation/stable/)
- [JupyterLab documentation](https://jupyterlab.readthedocs.io/)

## References and attribution

Course-specific materials, datasets, and references will be cited in the relevant session documentation as they are added. This repository is a personal record of learning and does not replace official course materials.
