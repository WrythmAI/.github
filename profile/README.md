<p align="center">
  <img src="https://huggingface.co/WrythmAI/Alok-30B/resolve/main/assets/alok_hero_banner.png" alt="Wrythm AI — Open-Weights Multimodal Reasoning" width="100%"/>
</p>

<p align="center">
  <a href="https://huggingface.co/WrythmAI"><img src="https://img.shields.io/badge/Hugging_Face-WrythmAI-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
  <a href="https://github.com/wrythmai/Alok-30B"><img src="https://img.shields.io/badge/Flagship_Repo-Alok--30B-0EA5E9?style=flat-square&logo=github" alt="Alok-30B"/></a>
  <a href="https://huggingface.co/collections/WrythmAI/alok-30b-6b2f8e1718d2a81a94884c5a"><img src="https://img.shields.io/badge/Collection-Alok--30B-818CF8?style=flat-square" alt="Collection"/></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/License-Apache_2.0-10B981?style=flat-square" alt="Apache 2.0"/></a>
</p>

# Wrythm AI

**Wrythm AI** (founded by **Shivraj Gurjar**) is an open-weights AI research lab building frontier-density multimodal reasoning models, high-throughput inference engines, and accessible developer tools under permissive open-source licenses.

## Flagship Release — `Alok-30B` (Apache 2.0)

| Release Component | Hub | Highlights |
|---|---|---|
| **[`wrythmai/Alok-30B`](https://github.com/wrythmai/Alok-30B)** | GitHub | `AlokMetalDecoderV4` FP8 engine, `Alok High` test-time engine, cookbooks, serving & benchmarks |
| **[`WrythmAI/Alok-30B`](https://huggingface.co/WrythmAI/Alok-30B)** | Hugging Face | `29.78B` Dense `BF16` Master · Native `1.8B` Vision · `1M` Context · Unified 4-Mode Reasoning Dial |
| **[`WrythmAI/Alok-30B-GGUF`](https://huggingface.co/WrythmAI/Alok-30B-GGUF)** | Hugging Face | Official `imatrix` `Q8_0` (`0.00087` KLD), `Q6_K` (`0.00210` KLD), `UD-Q4_K_XL` (`0.00921` KLD) + `mmproj` |
| **[`WrythmAI/Alok-30B-assistant`](https://huggingface.co/WrythmAI/Alok-30B-assistant)** | Hugging Face | `1.75 GB` `DFlash-2` parallel block speculative drafter (`0`-drift lossless `DTW`) |

## Verified Headline Highlights (`Alok-30B High`)

* **`95.12%`** Full HumanEval (`164/164`) · **`95.8%`** ARC-Challenge (`96.7%` Instant) · **`95.0%`** GSM8K (`Instant`) · **`78.0%`** MATH-500
* **`100.0%`** Terminal CLI/SQLite · **`100.0%`** Physics & Symbolic Math · **`100.0%`** Cluttered 18-Widget Multimodal GUI (`4/4` visual injection immunity) · **`100.0%`** Unknowable Citation Abstention
* **Sub-0.01 KLD 4-Bit Local Serving:** `Alok-30B-UD-Q4_K_XL.gguf` (`18.24 GB`, **`0.00921` Mean KLD**, **`96.42%` Top-1**) fits a single `24 GB` GPU or `32 GB` Mac at **`86.8 tok/s`** on MI300X

## Run `Alok-30B` Locally in One Command

```bash
# Ollama (Peak-IQ 4-Bit UD-Q4_K_XL — single 24 GB GPU / 32 GB Mac)
ollama run hf.co/WrythmAI/Alok-30B-GGUF:UD-Q4_K_XL

# llama.cpp Server (OpenAI API + Web UI + Native Vision)
llama-server -hf WrythmAI/Alok-30B-GGUF:UD-Q4_K_XL \
  --mmproj-url https://huggingface.co/WrythmAI/Alok-30B-GGUF/resolve/main/mmproj-Alok-30B-Q8_0.gguf \
  -ngl 99 --jinja -fa on -c 32768 --port 8080
```
