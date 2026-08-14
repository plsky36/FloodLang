# FloodLang and FloodLoc-Four: A Bilingual Dataset and Fine-Grained Multilevel Framework for Flood-Related Geospatial Information Understanding

FloodLang is a high-quality bilingual social media dataset designed for **fine-grained flood-related geospatial understanding**. It is constructed to support systematic evaluation of large language models (LLMs) under the **FloodLoc-Four** multi-level benchmark framework.

The dataset contains **8,000 manually annotated flood-related social media texts** — **5,000 Chinese (Weibo)** and **3,000 English (Twitter)** — with strict quality control, enabling comprehensive analysis of LLMs in disaster information validity judgment, location understanding, spatial semantics, and address standardization.

---

## 📄 Paper

This dataset and the FloodLoc-Four framework are presented in our paper:

> **FloodLang and FloodLoc-Four: A Bilingual Dataset and Fine-Grained Multilevel Framework for Flood-Related Geospatial Information Understanding**
>
> *Computers, Environment and Urban Systems*, Volume 130 (2026), Article 102505
>
> 📖 [Read the full paper (ScienceDirect)](https://www.sciencedirect.com/science/article/abs/pii/S0198971526001079) · DOI: [10.1016/j.compenvurbsys.2026.102505](https://doi.org/10.1016/j.compenvurbsys.2026.102505)

---

## 🔍 Key Features

- A **bilingual flood disaster dataset** covering Chinese and English social media texts (8,000 samples)  
- A **four-level hierarchical annotation framework** for fine-grained geospatial tasks  
- Designed for benchmarking **LLMs** and analyzing geo-hallucinations  

---

## 📁 Dataset Structure
```json
FloodLang/
├── csv/
│   ├── CHN.csv          # Chinese annotations in CSV format
│   └── ENG.csv          # English annotations in CSV format
├── json/
│   ├── CHN.json         # Chinese annotations in JSON format
│   └── ENG.json         # English annotations in JSON format
└── README.md
```

---

## 📊 Annotation Framework: FloodLoc-Four

FloodLang is annotated according to the **FloodLoc-Four** framework, which decomposes flood-related geospatial understanding into four progressive task levels:

### Level 1: Disaster-Related Information Validity Classification
  - Valid Disaster Report
  - Emotion/Retweet/Wishes
  - General News Report
  - Irrelevant

Only when level 1 is marked as "Valid Disaster Report" will the process continue to proceed to the next level.

### Level 2: Location Span Extraction
This level focuses on identifying **contiguous text spans** corresponding to **flood-related locations** in the original texts.

### Level 3: Location Semantic Classification
This level assesses LLMs’ **spatial cognition** and **geographic semantic understanding**:

- **3A: Geographical Features**
  - Point
  - Line
  - Area

- **3B: Description Paradigm**
  - Standard Name
  - Intersection
  - Relative Position
  - Internal Facility
  - Vague Area

### Level 4: Standardized Address Generation
Transforms flood-related location content into **structured and standardized geographic addresses**.

---

## 📄 Data Formats

Each social media text contains the following content:
- index
- id
- raw_text
- level_1_validity
- level_2_text (if available)
- level_3a (if available)
- level_3b (if available)
- level_4_standard_address (if available)



---

## 🌍 Data Sources

FloodLang consists of two complementary components:

- **Chinese Data (Weibo)**  
A self-constructed corpus collected from the **2021 "7·20" Henan rainstorm** (July 17–23, 2021). Approximately 80,000 postings — including disaster reports, requests for assistance, and on-site observations — were retrieved using flood-related keywords, preprocessed, and sampled into 5,000 texts reflecting colloquial, context-rich disaster reporting in Chinese social media.

- **English Data (Twitter)**  
Samples derived from the public **CrisisLexT26** dataset (about 250,000 tweets covering 26 major global crisis events between 2012 and 2014). After preprocessing and filtering, approximately 3,000 flood-related English texts were retained, representing English-language disaster communication with broader geographic coverage.

---

## Intended Use
FloodLang is suitable for:
- Benchmarking LLMs on fine-grained flood geospatial understanding
- Cross-lingual disaster information analysis
- Carry out specific fine-tuning of LLMs
- Geo-hallucination detection and error analysis
- Prompt engineering and reasoning strategy evaluation
- Emergency response and disaster management research

---

## 📜 License
This dataset is released for research and academic use only.
Commercial use is not permitted without explicit authorization.

---

## 📖 Citation

If you use FloodLang or the FloodLoc-Four framework in your research, please cite:

```bibtex
@article{xie2026floodlang,
  title   = {FloodLang and FloodLoc-Four: A Bilingual Dataset and Fine-Grained Multilevel Framework for Flood-Related Geospatial Information Understanding},
  author  = {Xie, Changyan and Du, Wenying and Chen, Zeqiang and Xu, Lei and Zhang, Xiang and Liu, Yingbing and Chen, Nengcheng},
  journal = {Computers, Environment and Urban Systems},
  volume  = {130},
  pages   = {102505},
  year    = {2026},
  doi     = {10.1016/j.compenvurbsys.2026.102505}
}
```

Or in plain text:

> Xie, C., Du, W., Chen, Z., Xu, L., Zhang, X., Liu, Y., & Chen, N. (2026). FloodLang and FloodLoc-Four: A bilingual dataset and fine-grained multilevel framework for flood-related geospatial information understanding. *Computers, Environment and Urban Systems*, 130, 102505. [https://doi.org/10.1016/j.compenvurbsys.2026.102505](https://doi.org/10.1016/j.compenvurbsys.2026.102505)
