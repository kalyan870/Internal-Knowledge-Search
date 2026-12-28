# Internal Knowledge Search

<!-- live-demo:start -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_App-087F6D?style=for-the-badge)](https://kalyan870.github.io/Internal-Knowledge-Search/)

🌐 **Live App:** [https://kalyan870.github.io/Internal-Knowledge-Search/](https://kalyan870.github.io/Internal-Knowledge-Search/)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2FInternal-Knowledge-Search&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/Internal-Knowledge-Search) [![Primary language](https://img.shields.io/badge/Primary%20language-HTML-2563eb?style=flat-square)](https://github.com/kalyan870/Internal-Knowledge-Search) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://kalyan870.github.io/Internal-Knowledge-Search/)

<p align="center"><strong>A RAG project concept for finding answers across internal documents and enterprise knowledge.</strong></p>

## Preview locally

This repository is a dependency-free static HTML concept. From the repository root, start Python's built-in web server:

```bash
python -m http.server 8000
```

Open <http://localhost:8000/>. The screenshots and architecture notes show the concept scope; planned flows are not connected backend features.

## Live preview

![Live screenshot of Internal Knowledge Search](docs/screenshots/live-preview.png)

[Open the live app →](https://kalyan870.github.io/Internal-Knowledge-Search/)

## Intended workflow

```mermaid
flowchart LR
  D[Documents — intended input] --> I[Indexing and retrieval — planned]
  Q[Employee question] --> I
  I --> A[Answer with source references — planned]
  A --> V[Human verification]
```

This is a conceptual diagram. The repository currently contains visual reference files only; the application source, deployment configuration, and run instructions are not tracked.

## Project visuals

![Knowledge search flow](FLOW%20CHART%20OF%20Internal%20Knowledge%20Search.png)

![Hosted interface capture](internal-knowledge-search.vercel.app_.png)

## Make it reproducible

Add the app source and explain document ingestion, access controls, indexing, source citations, and data retention. Enterprise search must preserve the permissions of the original documents; a generated answer should not bypass them.


## Live concept preview

[Open the interactive prototype](https://kalyan870.github.io/Internal-Knowledge-Search/). This is a static concept preview using sample data, not a production backend. See the limitation notice in the app.

## Architecture


![Internal-Knowledge-Search architecture map](docs/images/internal-knowledge-search-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/internal-knowledge-search-architecture.svg)
