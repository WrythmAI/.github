<p align="center">
  <img src="https://huggingface.co/WrythmAI/Alok-30B/resolve/main/assets/alok30b_hero_banner.png" alt="Wrythm AI — Alok-30B Flagship Open-Weights Release" width="100%"/>
</p>

<p align="center">
  <a href="https://wrythm.tech"><img src="https://img.shields.io/badge/Website-wrythm.tech-10B981?style=flat-square&labelColor=0B0F19" alt="wrythm.tech"/></a>
  <a href="https://huggingface.co/WrythmAI"><img src="https://img.shields.io/badge/Hugging_Face-WrythmAI-38BDF8?style=flat-square&labelColor=0B0F19" alt="Hugging Face"/></a>
  <a href="https://github.com/WrythmAI/Alok-30B"><img src="https://img.shields.io/badge/GitHub-Alok--30B-A78BFA?style=flat-square&labelColor=0B0F19" alt="GitHub Alok-30B"/></a>
  <a href="https://huggingface.co/collections/WrythmAI/alok-30b-6b2f8e1718d2a81a94884c5a"><img src="https://img.shields.io/badge/Collection-Alok--30B-334155?style=flat-square&labelColor=0B0F19" alt="HF Collection"/></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/License-Apache_2.0-334155?style=flat-square&labelColor=0B0F19" alt="Apache 2.0"/></a>
</p>

# Wrythm AI

**Wrythm AI** (founded by **Shivraj Gurjar** · [`wrythm.tech`](https://wrythm.tech) · `wrythmai@gmail.com`) is an independent open-weights AI research lab building **frontier-density multimodal reasoning models**, mathematically lossless speculative decoding pipelines, and practical deployment tools under **Apache 2.0**.

> *Intelligence Without Excess.*

---

## Flagship Release — `Alok-30B` (Apache 2.0)

| Component | Hub | Verified Highlights |
|---|---|---|
| **[`WrythmAI/Alok-30B`](https://github.com/WrythmAI/Alok-30B)** | GitHub | Serving scripts (`llama.cpp`, `vLLM`, `SGLang`, Ollama), image/video examples, `Alok-SV`, `chat_template_v3`, verified JSON & CI |
| **[`WrythmAI/Alok-30B`](https://huggingface.co/WrythmAI/Alok-30B)** | Hugging Face | `29.78B` Pure `BF16` (`59.6 GB`, `12` shards, `809/809` `ViT-G/14` vision tensors, `1M` context) · **9 Live HF Leaderboards** |
| **[`WrythmAI/Alok-30B-GGUF`](https://huggingface.co/WrythmAI/Alok-30B-GGUF)** | Hugging Face | 4 official **128-chunk imatrix** GGUFs (`Q8_0` `27.58 GiB` down to `UD-IQ4_XS` **`14.99 GiB`**) + `mmproj` + **`1.88 GB`** INT4 `DFlash-2` |
| **[`WrythmAI/Alok-30B-assistant`](https://huggingface.co/WrythmAI/Alok-30B-assistant)** | Hugging Face | Companion **`5.54 GB` Pure `BF16` `DFlash-2`** lossless speculative drafter (`up to 3.07× / 220.0 tok/s`) |

### Verified Headline Scores (Pure BF16 · `High=512` · Zero Tools · Zero Grammar)

- **9 Live HF Leaderboards:** IFStruct v1.0 **`96.90%`** · GPQA Diamond **`91.41%`** · AIME 2026 **`95.83%`** · AIME 2025 **`95.83%`** · HMMT Feb 2026 **`87.88%`** · GSM8K **`97.04%`** · MMLU-Pro **`85.90%`** (`12,032`) · MMMU-Pro Vision **`77.63%`** (`1,730`) · IFBench **`75.67%`**
- **Vaulted Standards:** MATH-500 **`99.20%`** · IFEval **`91.31%` / `93.46%`** · LiveCodeBench v6 **`91.19%`** · HumanEval **`99.39%` / `93.90%+`** · MBPP **`96.03%` / `79.89%+`**
- **Local & Edge:** Flat **`96.0%`** MATH-100 retention across all 4 GGUFs (`14.99–27.58 GiB`), up to **`220.0 tok/s`** (`3.07×`) lossless `DFlash-2`.

## Quick Launch

```bash
# Ollama (single 24 GB GPU / 32 GB Mac; use :UD-IQ4_XS for 16 GB VRAM)
ollama run hf.co/WrythmAI/Alok-30B-GGUF:UD-Q4_K_XL

# llama.cpp Server (Vision + Lossless DFlash-2)
git clone https://github.com/WrythmAI/Alok-30B && cd Alok-30B
bash serving/llama_cpp_serve.sh
```

---

<p align="center">
  <a href="https://wrythm.tech">wrythm.tech</a> &nbsp;·&nbsp;
  <a href="https://x.com/wrythmai">X (@wrythmai)</a> &nbsp;·&nbsp;
  <a href="https://youtube.com/@WrythmAi">YouTube</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/company/wrythmai">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:wrythmai@gmail.com">wrythmai@gmail.com</a>
</p>
