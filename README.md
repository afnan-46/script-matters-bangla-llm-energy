# Script Matters: Energy and Accuracy Trade-offs of Bangla, Banglish, and English Prompts in Small Language Models

IEEE conference paper, code, and full experimental results.

**Authors:** Mohammed Afnan Ahmad Bhuiyan, Jasmin Akter, Tausina Kasfe Roja, Mehedi Hasan Tapu
Department of Computer Science and Engineering, East West University, Dhaka, Bangladesh

## Abstract

Most LLM tokenizers split Bangla script into far more tokens than English, and every extra token costs energy. Many Bangladeshi users already type Bangla in the Latin alphabet (Banglish). We test whether this lowers the energy of small language models, using 300 parallel Belebele questions in English, Bangla script, and Banglish, eleven tokenizers, and five open models (0.5B to 1.7B parameters) on a free Kaggle T4 GPU. Bangla script needs 3.72 times as many tokens as English on average and 2.40 times the GPU energy per answer-only query, and Banglish removes 83% of that energy gap. With the Bangla-adapted TigerLLM-1B, Bangla script and English use the same energy, but the model answers below a constant guess. Batching eight questions cuts energy by 36% to 51% and widens the Bangla-to-English energy ratio from 2.80 to 3.63. When the answer options are rotated, two models score at chance in Bangla and Banglish; only Qwen2.5-1.5B reads both, and it is more accurate in Bangla script. Bangla-aware tokenizers and short outputs reduce energy more reliably than switching script.

## Repository contents

| Path | Description |
|------|-------------|
| `Script_Matters_IEEE_Conference_Paper.pdf` | The paper |
| `notebook/script_matters_experiments.ipynb` | Full Kaggle notebook (all experiments, with outputs) |
| `results/` | Per-query and summary CSVs for the main experiment and the three follow-ups (A: TigerLLM, B: batching, C: option rotation) |
| `results/figures/` | Figures used in the paper |
| `results/tables/` | LaTeX tables |

## Experiments

- **Main:** four models (Qwen2.5-0.5B, Qwen2.5-1.5B, Llama-3.2-1B, BLOOMZ-1b7) answer 300 Belebele questions in each script, answer-only (Mode A) and answer-with-explanation (Mode B).
- **A:** TigerLLM-1B, a Bangla-adapted model, on the same protocol.
- **B:** batch sizes 1, 8, and 32.
- **C:** answer options cyclically rotated to measure position bias.

Energy is read from the NVML GPU counter per batch and shared across queries by latency. CO2 uses the Bangladesh grid factor (0.696 kg/kWh) from CodeCarbon.

## Reproducing

Open `notebook/script_matters_experiments.ipynb` in a Kaggle notebook with a T4 GPU and internet on, set `QUICK_TEST = False`, and run all cells. The full run takes about 4 hours; attaching an earlier run's output lets it reuse the main results and run only the follow-ups.

## Dataset

We use **Belebele** (Meta AI, ACL 2024), a parallel multiple-choice reading-comprehension benchmark in 122 language variants. License: CC BY-SA 4.0.

- Hugging Face: https://huggingface.co/datasets/facebook/belebele
- GitHub: https://github.com/facebookresearch/belebele

Subsets used (Belebele names each language by a code, not by name):

| Script | Code | Direct link |
|---|---|---|
| English | `eng_Latn` | https://huggingface.co/datasets/facebook/belebele/viewer/eng_Latn/test |
| Bangla script | `ben_Beng` | https://huggingface.co/datasets/facebook/belebele/viewer/ben_Beng/test |
| Banglish (romanized Bangla) | `ben_Latn` | https://huggingface.co/datasets/facebook/belebele/viewer/ben_Latn/test |
 The notebook downloads them automatically with `datasets.load_dataset("facebook/belebele", ...)`.

We sampled 300 questions with seed 42 and aligned the three subsets by `(link, question_number)`. The exact IDs of the 300 questions are in `results/question_ids.json`, so the same sample can be rebuilt.
