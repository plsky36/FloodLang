# FloodLang and FloodLoc-Four: A Bilingual Dataset and Fine-Grained Multilevel Framework for Flood-Related Geospatial Information Understanding

FloodLang is a high-quality bilingual social media dataset designed for **fine-grained flood-related geospatial understanding**. It is constructed to support systematic evaluation of large language models (LLMs) under the **FloodLoc-Four** multi-level benchmark framework.

The dataset contains **Chinese (Weibo)** and **English (Twitter)** flood-related texts, manually annotated with strict quality control,enabling comprehensive analysis of LLMs in disaster information validity judgment, location understanding, spatial semantics, and address standardization.

---

## 🔍 Key Features

- A **bilingual flood disaster dataset** covering Chinese and English social media texts  
- A **four-level hierarchical annotation framework** for fine-grained geospatial tasks  
- Designed for benchmarking **LLMs** and analyzing geo-hallucinations  

---

## 📁 Dataset Structure
```json
FloodLang/
├── csv/
│   ├── CHN.csv          # Chinese annotations in CSV format
│   └── ENG.csv          # Chinese annotations in CSV format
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
- Chinese Data (Weibo)
A self-constructed corpus collected from the 2021 Henan rainstorm, reflecting colloquial, context-rich disaster reporting in Chinese social media.
- English Data (Twitter)
Samples derived from the public dataset CrisisLexT26, representing English-language disaster communication with broader geographic coverage.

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
**FloodLang and FloodLoc-Four: A Bilingual Dataset and Fine-Grained Multilevel Framework for Flood-Related Geospatial Information Understanding**

