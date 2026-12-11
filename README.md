# Urban Similarity Embeddings (USE)

**Status:** 🚧 Active Research & Development — Codebase, pretrained embeddings, and benchmarks will be released upon publication.

Current research project developing geospatial representation learning methods that construct dense place embeddings from urban imagery and geospatial data. The work compares pretrained vision-language embeddings against custom self-supervised vector representations to evaluate how learned spatial features capture urban structure, function, and cross-city similarity.

"My research explores whether transferable embedding spaces can capture meaningful representations of urban character and place similarity, creating a bridge between computational representations of place and established concepts from geography and urban theory."
---

## 🎯 Project Overview

Modern urban analytics often relies on manual feature engineering that struggles to generalize across cities and varying data availability. **Urban Similarity Embeddings (USE)** investigates general-purpose vector representations of urban micro-environments across two complementary modeling paradigms:

1. **Pretrained Satellite Vision-Language Embeddings:** Uses **RemoteCLIP (`ViT-L-14`)** loaded via Hugging Face to extract visual embeddings from satellite imagery as part of a multimodal place representation, serving as a benchmark against custom vector-based representations.
2. **Self-Supervised Vector Representations:** Builds on **SimCLR-based self-supervised learning** frameworks tailored for geospatial applications, designed to capture domain-specific urban structure and vector-level spatial patterns without relying solely on general-purpose pretrained weights.

---

## 🖼️ Visual Explorations

### RGB Embedding Visualization
Visual inspection of satellite imagery representations across urban areas.

![RGB Embedding](./RGB%20embedding.jpeg)

### Cross-City Embedding Comparison
Exploration of representation behavior and transferability across different cities.

![Cross-City Embedding](./cross%20city-%20embedding.jpeg)

### Spatial Similarity Embeddings
Neighborhood and micro-environment similarity structure derived from learned embeddings.

![Similarity Embedding](./similarity%20embedding.jpeg)

---

## 🧠 Core Technical Focus

* **Dual-Paradigm Benchmarking:** Systematically compares pretrained remote-sensing foundation embeddings (`RemoteCLIP` `ViT-L-14`) with custom self-supervised (`SimCLR`-inspired) geospatial representations.
* **Embedding Extraction, Analysis & Interpretation:** Hands-on workflows for extracting high-dimensional representations, analyzing embedding geometry, and interpreting spatial patterns across urban contexts.
* **Cross-City Generalization:** Evaluates how embeddings behave across distinct urban morphologies and data regimes.
* **Downstream Task Applicability:** Supports spatial similarity search, clustering, classification, and predictive urban modeling.

*(Specific architectural modifications, training configurations, augmentation strategies, and evaluation datasets are withheld prior to publication.)*

---

## 🧩 Planned Downstream Applications

* **Urban Flow & Activity Prediction:** Evaluating learned spatial representations in mobility, activity, and socioeconomic prediction tasks.
* **Functional Zone & Typology Analysis:** Exploring how embedding spaces align with land use and urban form.
* **Cross-City Transfer Learning:** Testing representation stability and adaptation across cities.
* **Urban Similarity & Analogue Search:** Identifying structurally or functionally comparable urban areas for planning and comparative analysis.

---

## 📂 Planned Repository Structure

```text
urban-similarity-embeddings/
├── data/               # Spatial tiling & open geospatial data utilities
├── models/             # Embedding extraction & representation learning interfaces
├── embeddings/         # Embedding analysis & similarity evaluation scripts
├── downstream/         # Benchmark & transfer experiments
├── notebooks/          # Exploratory embedding & similarity visualizations
└── README.md
```

---

## 👥 Authors & Affiliation

* **Mohamed Shamroukh** | Loughborough University | `m.shamroukh@lboro.ac.uk`
* **Dr. Asya Natapov** | Loughborough University
* **Dr. Taimaz Larimian** | Loughborough University
* **Dr. Yasir Ali** | Loughborough University

---

## 📌 Roadmap

* [ ] Standardized spatial sampling & multimodal data preparation
* [ ] Comparative evaluation of `RemoteCLIP` (`ViT-L-14`) vs. self-supervised (`SimCLR`-based) embeddings
* [ ] Cross-city transfer & downstream benchmarking
* [ ] Public release of code, embeddings, and publication details

---

## 📚 Citation

Publication and dataset citations will be added upon release.
