# Large, small or seeing? Open language models for Sinhala–English translation

A benchmark of **29 open-weight** large, small and vision-language models translating Sinhala cultural, religious, historical and Ayurvedic text into English, with a target output length.

**Project page:** https://erandi-apsara.github.io/Open-language-models-for-Sinhala-English-translation/

> **Status:** The paper, code and full dataset will be released in stages (see [Release plan](#release-plan)).

## Authors

- **Apsara Wanigasekara**, **Binusha Sandika**: Department of Engineering Technology , Faculty of Technology , University of Ruhuna
- **Pubudu Sanjeewani**: School of Computing Technologies, RMIT University, Melbourne, Victoria 3000, Australia

## Contents

- [Overview](#overview)
- [Method](#method)
- [Dataset](#dataset)
- [Models](#models)
- [Evaluation](#evaluation)
- [Results](#results)
- [Release plan](#release-plan)
- [Citation](#citation)
- [Licence](#licence)

## Overview

Sinhala is a low-resource language for machine translation. Open-weight language models that run on local hardware could translate Sinhala text without paid services, which matters for schools, cultural institutions and anyone handling sensitive text. It is not yet known how translation quality depends on model size, on whether a model was trained on Sinhala, or on whether the source is given as text or as an image.

We evaluate 29 open models on one dataset of 4,284 Sinhala terms, phrases and sentences with English references. Every prompt also asks for a translation of a target length, so the benchmark measures length control as well as quality.

### Highlights

- **Three model groups, one dataset:** 14 LLMs, 11 SLMs and 4 VLMs translate exactly the same 4,284 items.
- **Specialised Sinhala text:** Buddhist, historical, Ayurvedic, botanical and classical literary vocabulary, with names to transliterate.
- **Reading versus translating:** VLMs also transcribe each image, scored by character error rate (CER), to show where errors come from.
- **Fully local, no paid APIs:** all models are free and open-weight, run in 4-bit on a Colab T4 GPU or a laptop.

### Research questions

- **RQ1:** How well do open LLMs translate Sinhala, and does training on Sinhala help?
- **RQ2:** How much quality is lost with small models that run on a laptop?
- **RQ3:** Can VLMs translate Sinhala from an image, and do they fail at reading or at translating?
- **RQ4:** How closely do models follow a target output length?
- **RQ5:** Do lexical, learned and reference-free metrics agree for Sinhala?

## Method

Every model gets the same items and the same instructions. Outputs are cleaned identically and scored with the same metrics.

1. **Prepare:** clean, de-duplicate and categorise 4,284 Sinhala–English pairs; store reference lengths.
2. **Prompt:** one instruction with a target length; image input for VLMs.
3. **Generate:** greedy decoding, seed 42, one attempt per item, per-item token limit.
4. **Clean:** keep the first line; strip labels, quotes and reasoning blocks.
5. **Evaluate:** 15+ metrics, length accuracy, OCR error, bootstrap confidence intervals and paired significance tests.

### Model groups

| Group | Models | Size | Input | Runtime | Precision |
|---|---:|---|---|---|---|
| Large language models (LLMs) | 14 | 3.8B–13B | Sinhala text | Hugging Face transformers, NVIDIA T4 | 4-bit NF4 |
| Small language models (SLMs) | 11 | 0.5B–4B | Sinhala text | Ollama on a laptop | 4-bit Q4_K_M |
| Vision-language models (VLMs) | 4 | 4B–11B | Sinhala rendered as an image | Ollama on a laptop CPU | 4-bit Q4_K_M |

### Prompt (LLMs and SLMs)

```text
You are an expert Sinhala-to-English translator.
Translate the Sinhala text below into English.
Rules:
- Keep the original meaning, including cultural, historical, religious and Ayurvedic terms.
- Transliterate proper names and Pali/Sanskrit titles into English letters.
- Length: the translation must be exactly N characters long, counting every letter, space and punctuation mark.
- Output ONLY the English translation on a single line: no notes, quotes or explanations.

Sinhala text: <Sinhala input>
```

`N` is the length of the reference translation in characters, including spaces. Each model receives this text inside its own chat or instruction format; the two base models receive three fixed examples instead.

## Dataset

4,284 Sinhala items, each paired with an English reference translation, after removing empty rows and exact duplicates. Items are grouped by the number of Sinhala words.

| Category | Sinhala words | Items | Share | Avg. Sinhala words | Avg. English words | Avg. English characters |
|---|---|---:|---:|---:|---:|---:|
| Terms | 1 | 1,891 | 44.1% | 1.0 | 2.0 | 13.4 |
| Phrases | 2–4 | 1,963 | 45.8% | 2.3 | 3.1 | 18.5 |
| Sentences | 5+ | 430 | 10.0% | 16.4 | 28.3 | 157.2 |
| **All** | | **4,284** | | **3.1** | **5.1** | **30.2** |

The median reference is 15 characters long, and 69% of references are 20 characters or shorter.

**Domains:** Buddhist terms, Kandyan history and offices, Ayurveda and medicine, plants and animals, classical poetry, colloquial expressions.

### Examples

The character count is the length target given to the models. More examples, including classical poetry, are on the project page.

| Sinhala | English reference | Category | Domain | Characters |
|---|---|---|---|---:|
| ධර්මය | Dhamma | Term | Buddhism | 6 |
| දළදාව | Tooth Relic | Term | Buddhism | 11 |
| පුවක් | Areca-nut | Term | Plants | 9 |
| දළදා පෙරහැර | Tooth Relic Procession | Phrase | Culture | 22 |
| හළු වඩන නිලමෙ | Halu Wadana Nilame | Phrase | History | 18 |
| රාජකාරී ශ්‍රම ක්‍රමය | Duty labour system | Phrase | History | 18 |
| පිත්ත දාහ | Burning sensation due to Pitta dosha | Phrase | Ayurveda | 36 |
| ඇස් කෙවෙනවා | to sting of eyes | Phrase | Colloquial | 16 |

## Models

All models are free, open-weight checkpoints. **Sinhala** marks models that list Sinhala among their stated training languages.

### Large language models (14)

| Model | Parameters | Trained on Sinhala |
|---|---:|:---:|
| Qwen2.5-7B-Instruct | 7.6B | |
| Gemma-2-9B-it | 9.2B | |
| Llama-3.1-8B-Instruct | 8.0B | |
| Mistral-7B-Instruct-v0.3 | 7.2B | |
| Llama-3-8B-Instruct | 8.0B | |
| Phi-3-mini | 3.8B | |
| Aya-23-8B | 8.0B | |
| Aya-101 | 12.9B | **Sinhala** |
| MaLA-500 | 10B | **Sinhala** |
| BLOOMZ-7.1B | 7.1B | |
| XGLM-7.5B | 7.5B | |
| Falcon-7B | 7.0B | |
| PolyLM-13B | 13B | |
| BigTranslate-13B | 13B | **Sinhala** |

### Small language models (11)

| Model | Parameters |
|---|---:|
| Qwen2.5-0.5B-Instruct | 0.5B |
| Qwen2.5-1.5B-Instruct | 1.5B |
| Qwen2.5-3B-Instruct | 3.1B |
| Qwen3-1.7B | 1.7B |
| Qwen3-4B-Instruct-2507 | 4.0B |
| Phi-4-mini | 3.8B |
| SmolLM2-1.7B | 1.7B |
| Gemma-3-1B-it | 1.0B |
| Gemma-3-4B-it | 4.3B |
| Llama-3.2-1B-Instruct | 1.2B |
| Llama-3.2-3B-Instruct | 3.2B |

### Vision-language models (4)

| Model | Parameters |
|---|---:|
| Qwen2.5-VL-7B-Instruct | 8.3B |
| Gemma-3-4B-it | 4.3B |
| Llama-3.2-11B-Vision | 10.6B |
| LLaVA-1.6-Mistral-7B | 7.6B |

## Evaluation

Each output is compared with its English reference using the official implementation of every metric. Because most items are only one to four words long, models are ranked by **COMET-22**, with **chrF** and **BLEURT** as the other main metrics.

| Group | Metrics |
|---|---|
| Lexical overlap | BLEU, spBLEU, chrF, chrF++, TER, METEOR, ROUGE-L |
| Learned metrics | COMET-22, BLEURT-20, BERTScore, SEScore |
| Reference-free | CometKiwi-22, judged from the Sinhala source and the output alone |
| Similarity | TF-IDF cosine, sentence-embedding cosine, LaBSE source–output similarity |
| Length control | Exact length match, share within ±5% and ±10%, length ratio |
| Reading and efficiency | OCR character error rate for VLMs; latency, tokens per second, memory |

## Results

Results will be published with the paper. Scores, rankings and per-category analysis will appear after acceptance.

## Release plan

| Item | Contents | Availability |
|---|---|---|
| Dataset examples | Selected items with references | Available now |
| Paper | Full paper with all results and analysis | After acceptance |
| Code | Notebooks and scripts for generation and evaluation, with prompts and model outputs | After acceptance |
| Full dataset | All 4,284 Sinhala–English pairs with length annotations | When the study is complete |

## Citation

Citation details will be updated when the paper is published.

```bibtex
@article{sinhala_llm_vlm_slm_2026,
  title   = {Large, small or seeing? Open language models for Sinhala--English translation},
  author  = {Apsara Wanigasekara and Binusha Sandika and Pubudu Sanjeewani},
  journal = {Under review},
  year    = {2026}
}
```

## Licence

Code and data licences will be announced with the release.
