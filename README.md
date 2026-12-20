# Lost in Script: Do LLMs Hallucinate More About Pakistan in Urdu and Roman Urdu?

Final project for CS 5316 NLP Theory and Applications, LUMS, Fall 2026 (Group 27).

Suleman Haider Malghani (28100327), Shayan Ahmad Iftikhar (28100260), Muhammad Rayhan Hassan Zaidi (28100259)

## What this project does

Language models make up facts about people and places that are rarely mentioned online. We check whether this gets worse for Pakistani entities when the question is asked in Urdu script or Roman Urdu instead of English.

We did two things:

1. **Reproduced PopQA** (Mallen et al., ACL 2023) on 1,000 questions with Qwen 2.5 3B and Llama 3.2 3B, with and without Wikipedia retrieval.
2. **Built a new benchmark** of 174 questions about Pakistani entities, each written in English, Urdu script and Roman Urdu, and tested five settings: direct answers, self-translate, English Wikipedia passages, translate then passages, and Urdu Wikipedia passages.

## Results in short

Accuracy in % on the 144 test questions (En = English, Ur = Urdu script, Rm = Roman Urdu).

| Setting | Qwen 2.5 3B (En / Ur / Rm) | Llama 3.2 3B (En / Ur / Rm) |
|---|---|---|
| Direct | 14.6 / 9.0 / 9.0 | 29.2 / 13.2 / 13.9 |
| Self-translate | - / 6.2 / 4.9 | - / 10.4 / 17.4 |
| English passages | 61.8 / 45.1 / 44.4 | 61.1 / 34.0 / 45.8 |
| Translate + passages | - / 34.0 / 34.0 | - / 36.1 / 43.8 |
| Urdu passages (121 questions) | - / 42.1 / 26.4 | - / 46.3 / 39.7 |

Model size (Qwen 2.5, 7B and 14B loaded in 4-bit):

| Model | Direct (En / Ur / Rm) | English passages (En / Ur / Rm) |
|---|---|---|
| Qwen 3B | 14.6 / 9.0 / 9.0 | 61.8 / 45.1 / 44.4 |
| Qwen 7B | 22.9 / 11.1 / 13.9 | 62.5 / 35.4 / 55.6 |
| Qwen 14B | 28.5 / 9.0 / 22.2 | 62.5 / 42.4 / 54.2 |

What we found:

- Models answer worse in Urdu script and Roman Urdu than in English, and Roman Urdu is not worse than Urdu script.
- The drop is mostly on famous entities. Obscure entities score low in every language.
- A bigger model helps in English and Roman Urdu, but Urdu script stays at about 9 to 11% from 3B to 14B.
- Self-translate does not help. The models often garble Pakistani names while translating.
- Wikipedia passages help most, but non-English questions stay 15 to 27 points behind English even with identical passages.

The full table is in `results/pak_final_table.csv` and in the report.

## Folder layout

```
Group27_ImplementedCode/
  notebooks/
    01_PopQA_Baseline.ipynb          PopQA reproduction (Qwen and Llama, with and without retrieval)
    02_Build_Pakistani_Dataset.ipynb Wikidata queries, templates, page views, question files
    03_Urdu_RomanUrdu_Test.ipynb     Direct and self-translate on the Pakistani questions
    04_Final_Experiments.ipynb       Retrieval settings, Llama, Gemini, final table and chart
    05_Big_Models.ipynb              Qwen 2.5 7B and 14B in 4-bit (direct and English passages)
  data/
    final_dataset.xlsx               The benchmark (174 questions)
    templates.xlsx                   The 10 question templates in three forms
    candidates_reviewed.xlsx         239 Wikidata candidates, with what we kept and dropped
    manual_questions.xlsx            30 entities collected and checked by hand
  results/                           CSV files and charts produced by the notebooks
  report_tools/                      Script that turns the results table into LaTeX tables
```

## The benchmark

`data/final_dataset.xlsx` has one row per question. Main columns:

- `entity_en`, `entity_ur`: the entity's name
- `relation`: one of ten relations (place of birth, occupation, founder, author, province, capital, sport, education, political party, film director)
- `question_en`, `question_ur`, `question_roman`: the same question in three forms
- `answers_en`, `answers_ur`: accepted answers
- `monthly_views`, `popularity`: Wikipedia page views and the famous or obscure label (split at the median, 192 views a month)
- `split`: `dev` (30) or `test` (144)

## How to run

Everything runs on Google Colab with a free T4 GPU. Notebook 2 does not need a GPU.

1. Make a folder called `NLP Project` in Google Drive with two sub-folders, `data` and `results`.
2. Put the files from `data/` into `NLP Project/data`.
3. In Colab, open **Secrets** (key icon) and add:
   - `HF_TOKEN`: a Hugging Face token. Llama 3.2 needs access approved on its model page.
   - `GEMINI_API_KEY`: a free key from Google AI Studio (only needed if you want to run the optional Gemini part of notebooks 3 and 4).
   Turn on **Notebook access** for each. Never paste keys into a notebook cell.
4. Run the notebooks in order. Each one asks to mount Drive and saves its output to `NLP Project/results`.
5. Notebook 4 takes about 1.5 to 2 hours. If Gemini's free daily limit is hit, run it again the next day and it continues where it stopped.

Notebook 4 skips any result file that already exists, so it is safe to re-run after a disconnect.

## Settings in notebook 4

| Setting | What the model sees |
|---|---|
| direct | the question only |
| self_translate | the model first translates the question to English, then answers it |
| rag_en | the question plus 3 passages from the entity's English Wikipedia page |
| translate_rag | the translated question plus the English passages |
| rag_ur | the question plus 3 passages from the entity's Urdu Wikipedia page (only for entities that have one) |

Passages are 100-word pieces of the lead section, ranked with BM25 (`rank_bm25`). Answers are scored by checking whether any accepted answer appears in the reply, after lowercasing and normalising Urdu letters.

## Report tables

`report_tools/make_tables.py` reads `pak_final_table.csv` and `pak_translation_names.csv` and writes the LaTeX tables used in the report:

```
python report_tools/make_tables.py results
```

## References

- Mallen et al., When Not to Trust Language Models, ACL 2023
- Etxaniz et al., Do Multilingual Language Models Think Better in English?, NAACL 2024
- Petroni et al., Language Models as Knowledge Bases?, EMNLP 2019
- Kassner et al., Multilingual LAMA, EACL 2021
