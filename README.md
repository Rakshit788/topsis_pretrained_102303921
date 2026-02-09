# TOPSIS for Text Generation Model Selection

**Author:** Rakshit Chopra  
**Roll Number:** 102303921

## Overview
This project applies the TOPSIS (Technique for Order Preference by Similarity to Ideal Solution) method to select the best pre-trained model for **text generation** using models from [Hugging Face](https://huggingface.co/models). TOPSIS is a multi-criteria decision-making algorithm that ranks alternatives based on their distance from an ideal solution.

---

## How to Select Text-Generation Models from Hugging Face

1. **Go to Hugging Face Model Hub:**  
   Visit [https://huggingface.co/models](https://huggingface.co/models)

2. **Filter by Task:**  
   Click on **Tasks** → select **Text Generation** (or use the filter bar).

3. **Browse and Compare:**  
   Look at model cards for details like:
   - Model size (parameters)
   - Perplexity or benchmark scores
   - Inference speed

4. **Pick Models:**  
   For this project, the following models were selected:

   | Model Name      | Hugging Face ID              | Notes                    |
   |-----------------|------------------------------|--------------------------|
   | GPT-2           | `gpt2`                       | Small, fast baseline     |
   | DistilGPT-2     | `distilgpt2`                 | Distilled, faster        |
   | GPT-Neo 125M    | `EleutherAI/gpt-neo-125M`    | Open alternative         |
   | OPT-125M        | `facebook/opt-125m`          | Meta's small model       |

5. **Use in Code:**  
   Reference them in the notebook by their Hugging Face ID (e.g., `'gpt2'`, `'EleutherAI/gpt-neo-125M'`).

---

## Problem Statement
Given several pre-trained models for text generation, each evaluated on multiple criteria (e.g., ROUGE scores, inference time, model size), use TOPSIS to objectively rank and select the best model. A reference text is used to score the ROUGE metrics, ensuring a fair comparison.

---

## TOPSIS Steps

1. **Define Candidate Models & Criteria:**
   - Models (Hugging Face): `GPT-2`, `DistilGPT-2`, `GPT-Neo-125M`, `OPT-125M`
   - Criteria: ROUGE-1, ROUGE-2, ROUGE-L, Inference Time (s), Model Size (MB)
   - Weights: ROUGE-1: 0.25, ROUGE-2: 0.25, ROUGE-L: 0.20, Time: 0.15, Size: 0.15
   - Benefit/Cost: ROUGE scores are benefit (higher is better); Time & Size are cost (lower is better)

2. **Construct Decision Matrix:**
   - Each model generates text from a prompt.
   - ROUGE scores are calculated by comparing the generated text to a **reference text**.
   - ROUGE scores, time, and size are measured and put into a table.

3. **Normalize Matrix:**
   - Criteria are normalized to ensure fair comparison.

4. **Apply Weights:**
   - Each criterion is multiplied by its weight.

5. **Identify Ideal & Anti-Ideal Solutions:**
   - Ideal: Best possible values for each criterion.
   - Anti-Ideal: Worst possible values for each criterion.

6. **Calculate TOPSIS Scores:**
   - Compute distance of each model from ideal and anti-ideal.
   - Calculate relative closeness to ideal solution.

7. **Rank Models:**
   - Models are ranked based on their TOPSIS scores.

---

## Files
- `topsis_pretrained (1).ipynb`: Jupyter Notebook with TOPSIS implementation and visualizations.
- `README.md`: Project documentation.

---

## How to Run
1. Install dependencies:
   ```bash
   pip install transformers rouge-score torch sentencepiece pandas numpy matplotlib
   ```
2. Open the notebook:
   ```bash
   jupyter notebook "topsis_pretrained (1).ipynb"
   ```
3. Run all cells to see the TOPSIS ranking and graphs.

---

## Visualizations Included
The notebook generates the following charts, which are also saved as `i1.png` and `image.png`:
- **Bar Chart:** TOPSIS scores for each model.
- **Bar Chart:** Inference time for each model.

![TOPSIS Scores](i1.png)
![Inference Time](image.png)

---

## Example Output
After running the notebook, you will see a decision matrix and the final ranking table like this:

**Decision Matrix**
```
|              |   ROUGE-1 |   ROUGE-2 |   ROUGE-L |   Time |   Model Size (MB) |
|:-------------|----------:|----------:|----------:|-------:|------------------:|
| GPT-2        |  0.159091 |  0.139535 |  0.159091 |  3.562 |               500 |
| DistilGPT-2  |  0.380952 |  0.3      |  0.380952 |  2.037 |               330 |
| GPT-Neo-125M |  0.232558 |  0.142857 |  0.209302 |  3.268 |               550 |
| OPT-125M     |  0.222222 |  0.136364 |  0.2      |  3.416 |               450 |
```

**Final Ranking (TOPSIS)**
```
|              |   TOPSIS Score |   Rank |
|:-------------|---------------:|-------:|
| DistilGPT-2  |       1        |      1 |
| GPT-Neo-125M |       0.216582 |      2 |
| OPT-125M     |       0.198252 |      3 |
| GPT-2        |       0.044545 |      4 |
```

*(Scores are illustrative; actual values depend on the generated text and the reference text.)*

---

## Description & Graphs
- The notebook explains methodology and TOPSIS steps.
- Results are visualized using matplotlib.
- Upload all files and results to GitHub as required.

---

**For any questions or improvements, contact Rakshit Chopra (102303921).**
