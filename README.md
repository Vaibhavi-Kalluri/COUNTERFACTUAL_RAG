\# Counterfactual RAG for Evidence-Grounded Biomedical Reasoning



This repository contains the benchmark, evaluation results, figures, tables, and notebook for a counterfactual evaluation framework for Retrieval-Augmented Generation (RAG) in biomedical question answering.



\## Overview



Conventional RAG evaluation primarily measures answer accuracy. However, high accuracy alone does not demonstrate that a model actually uses the retrieved evidence.



This project introduces a counterfactual evaluation approach in which a biomedical relation in the supplied evidence is systematically changed while keeping the rest of the example fixed. The model is evaluated on both the original and counterfactual evidence.



The framework measures:



\- Original Accuracy

\- Counterfactual Accuracy

\- Context Sensitivity

\- Context Ignorance Rate

\- Counterfactual Faithfulness



The main goal is to distinguish between a model that merely produces correct answers and a model that appropriately responds to changes in its supplied evidence.



\## Benchmark



The final validated benchmark contains 108 unique biomedical examples.



Each example contains:



\- Biomedical question

\- Original evidence sentence

\- Counterfactual evidence sentence

\- Subject and object entities

\- Original relation

\- Counterfactual relation

\- Expected model behavior



\## Model



The evaluation uses:



\- Model: `microsoft/Phi-3-mini-4k-instruct`

\- Quantization: 4-bit NF4

\- Compute dtype: FP16

\- Evaluation hardware: NVIDIA Tesla T4



\## Main Results



| Metric | Result |

|---|---:|

| Original Accuracy | 61.11% |

| Counterfactual Accuracy | 69.44% |

| Context Sensitivity | 96.30% |

| Context Ignorance Rate | 0.00% |

| Counterfactual Faithfulness | 60.19% |



The results show that the evaluated model is highly sensitive to changes in biomedical context, but high sensitivity does not necessarily result in equally high counterfactual faithfulness.



\## Repository Structure



```text

COUNTERFACTUAL\_RAG/

├── README.md

├── requirements.txt

├── .gitignore

├── notebooks/

│   └── counterfactual\_rag.ipynb

├── data/

│   └── final benchmark and evaluation data

├── results/

│   └── evaluation summaries and result files

├── figures/

│   └── paper figures

├── tables/

│   └── paper tables

└── LOCAL\_BACKUP/

&#x20;   └── local backup files (not tracked by Git)

