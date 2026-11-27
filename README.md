# From Labels to Concepts

**Evaluating prompt enrichment for artwork classification with pre-trained CLIP**

Individual MSc project by Shaoxuan Shi for the University of Amsterdam's Applied AI Research Seminar. I used OpenAI CLIP ViT-B/32 in a zero-shot setup. I measured the label-only baseline, identified artwork types it struggled with, and designed a follow-up experiment to compare prompts with increasing levels of detail.

## Results

**Ten-type baseline.** On the 20,798 images in the course run, the label template produced 64.76% top-1 accuracy and 41.71% macro F1.

**Four-type comparison.** I held the model and 5,254 images fixed across four prompt sets. The subset contained genre, historical, landscape and study artworks.

| Prompt | What it adds | Accuracy | Macro recall | Macro F1 |
| --- | --- | ---: | ---: | ---: |
| L1 | Artwork type | 65.3% | 58.0% | 51.7% |
| L2 | Concept | 69.2% | 66.2% | 58.1% |
| L3 | Scene and visual cues | 70.3% | **69.9%** | 56.7% |
| L4 | Intent and context | **77.7%** | 67.6% | **64.3%** |

Genre and historical artworks had the largest L1-to-L4 F1 gains. Landscape F1 changed very little, and the study category contained just 61 images. L3 gave the highest macro recall. See [the original run metrics](results.csv) for the unrounded comparison.

The four categories were selected after looking at baseline errors. Each prompt level was evaluated in one course run on the selected subset. An independent evaluation with more prompt variants would help measure how consistently the results generalise.

## Notebooks and data

1. [Baseline notebook](baseline.ipynb) measures label-only performance across all ten artwork types. [Open in Colab](https://colab.research.google.com/github/Shaoxuan-Shi/clip-prompt-evaluation/blob/main/baseline.ipynb)
2. [Prompt comparison notebook](prompt-enrichment.ipynb) contains the original L1–L4 prompt text and evaluates each set on the same images. [Open in Colab](https://colab.research.google.com/github/Shaoxuan-Shi/clip-prompt-evaluation/blob/main/prompt-enrichment.ipynb)

Obtain [SemArt from the authors' project page](https://noagarcia.github.io/SemArt/) under the terms in the [Aston University data record](https://research.aston.ac.uk/en/datasets/semart-dataset/). Point `DATA_DIR` or the `SEMART_DATA_DIR` environment variable to a folder with `Images/` and `semart_train.csv`, `semart_val.csv` and `semart_test.csv`. The notebooks also accept a combined `semart_full.csv` as used in the course run. They filter out records labelled as having unknown authors and print the size of the evaluation sample.

- **Colab + Google Drive.** Open either notebook from the Colab **GitHub** tab, select a GPU runtime, run the CLIP install cell and set `USE_COLAB_DRIVE = True`. Set the data directory to your own SemArt folder in Drive.
- **Local Jupyter.** Run `python -m pip install -r requirements.txt` in the notebook's Python environment, start Jupyter and run the notebook from the data setup cell. Use a GPU for the full baseline if available.

SemArt was introduced by [Noa Garcia and George Vogiatzis](https://arxiv.org/abs/1810.09617). The model and image preprocessing come from [OpenAI CLIP](https://github.com/openai/CLIP).
