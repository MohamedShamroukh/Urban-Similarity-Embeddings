# Urban Similarity Embeddings (USE)

> **Status:** 🚧 Active Research & Development — Codebase, pretrained embeddings, and benchmarks will be released upon publication.

A geospatial foundation model framework that learns **64-dimensional place embeddings** from open urban data. By capturing the underlying structural, functional, and spatial similarity between urban environments, this model generates transferable spatial representations that support diverse downstream tasks—including prediction, classification, cross-city transfer learning, and comparative urban analysis.

## 🎯 Project Overview:

Modern urban analytics often relies on task-specific feature engineering that struggles to generalize across different cities and data availability regimes. **Urban Similarity Embeddings (USE)** addresses this by learning compact, general-purpose vector representations ($\mathbf{z} \in \mathbb{R}^{64}$) of urban micro-environments directly from open geospatial layers.

### Key Capabilities

* **64-Dimensional Spatial Representations:** Encodes multi-modal built-environment characteristics into dense, low-dimensional place vectors.

* **Open Urban Data Driven:** Built exclusively on accessible, globally scalable open geospatial datasets (e.g., street networks, land use, points of interest, and urban morphology).

* **Cross-City Transferability:** Enables zero-shot and few-shot transfer learning from data-rich cities to data-sparse urban areas.

* **Downstream Task Agnostic:** Directly plugs into regression, classification, clustering, and spatial similarity search pipelines.

## 🧩 Planned Downstream Applications

* **Urban Flow & Activity Prediction:** Enhancing pedestrian, mobility, and socioeconomic prediction models with pretrained spatial context.

* **Functional Zone Classification:** Automated land-use and urban typology mapping across diverse municipalities.

* **Cross-City Transfer Learning:** Porting predictive urban models across cities without extensive local recalibration.

* **Urban Similarity & Analogue Search:** Identifying functionally and morphologically comparable neighborhoods across different regions for urban planning and regeneration benchmarking.

## 📂 Planned Repository Structure

```
urban-similarity-embeddings/
├── data/               # Open geospatial data loaders & spatial tiling pipelines
├── models/             # Self-supervised geospatial encoder architectures (64-D output)
├── embeddings/         # Pretrained city embedding indices & extraction scripts
├── downstream/         # Evaluation benchmarks (prediction, classification, transfer)
├── notebooks/          # Exploratory spatial similarity & UMAP/t-SNE visualizations
└── README.md
```

## 👥 Authors & Affiliation

* **Mohamed Shamroukh** | Loughborough University | [m.shamroukh@lboro.ac.uk](mailto:m.shamroukh@lboro.ac.uk)
* **Dr. Asya Natapov** | Loughborough University
* **Dr. Taimaz Larimian** | Loughborough University
* **Dr. Yasir Ali** | Loughborough University

## 📌 Roadmap

* [x] Spatial grid standardization & open urban data ingestion pipeline
* [ ] Self-supervised representation learning & 64-D embedding extraction
* [ ] Cross-city transfer learning & downstream predictive benchmarking
* [ ] Public release of pretrained embeddings, weights, and paper citation

## 📚 Citation

*Publication and dataset citations will be added here upon release.*
