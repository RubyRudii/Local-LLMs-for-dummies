# Local LLMs for Dummies 🧠💻

**How I got uncensored ("abliterated") AI models running on my own PC with LM Studio. No cloud, no subscription, no filters, and nothing leaves my machine.**

> **📸 Want images and video too?** See **[Part 2: Images & Video with ComfyUI](PART-2-images-and-video.md)**.

This is the exact path I followed, written so you can copy it even if you've never touched local AI before. My setup has an **AMD** card, which is the harder case, so if you're on NVIDIA most of this is even easier.

---

## Table of contents

1. [What you're actually doing](#1-what-youre-actually-doing)
2. [My hardware (and what that means for you)](#2-my-hardware-and-what-that-means-for-you)
3. [Install LM Studio](#3-install-lm-studio)
4. [First-launch setup](#4-first-launch-setup)
5. [Make sure it's using your GPU (AMD = Vulkan)](#5-make-sure-its-using-your-gpu-amd--vulkan)
6. [Pick models that actually fit](#6-pick-models-that-actually-fit)
7. [Download the models](#7-download-the-models)
8. [Load a model and chat](#8-load-a-model-and-chat)
9. [Tips, safety and troubleshooting](#9-tips-safety-and-troubleshooting)
10. [Glossary](#10-glossary)

---

## 1. What you're actually doing

- **LLM** means "large language model", the kind of AI that ChatGPT or Claude is. Some companies release the model files (the "weights") for free, so you can run them yourself.
- **LM Studio** is a free desktop app that downloads those files and lets you chat with them, a bit like a local ChatGPT.
- **Abliterated** models are open models where the "refusal" behavior has been surgically removed from the weights, so they don't say "I can't help with that." They're made by community uploaders on Hugging Face.

> **You do NOT need torrents.** I started out with a `.torrent` for a model and that's the wrong road. LM Studio downloads models straight from Hugging Face, inside the app. Torrents from random uploaders are also a malware risk (see [Safety](#9-tips-safety-and-troubleshooting)).

---

## 2. My hardware (and what that means for you)

| Part | Mine |
|---|---|
| GPU | AMD Radeon **RX 6700 XT, 12 GB VRAM** |
| RAM | 16 GB |
| CPU | AMD Ryzen 7 3700X |
| OS | Windows |

**The number that matters most is your GPU's VRAM** (video memory). The whole model needs to fit in it to run fast. If it spills over into regular RAM, it gets *much* slower.

Rough guide for a 12 GB card:

| Model size | Quant to use | File size | How it runs |
|---|---|---|---|
| 7–9B | Q6_K / Q8_0 | 6–9 GB | Fast, fully on GPU |
| 12–14B | Q4_K_M / Q5_K_M | 7.5–10 GB | **Sweet spot**, fully on GPU |
| 20–24B | Q3 / IQ4 | 10–12 GB | Barely fits, keep context short |
| 27B+ | any | 15 GB+ | Spills into RAM, too slow |

Leave about **1–2 GB of VRAM free** for the conversation itself (the "context").

> **Got a different card?** 8 GB: stick to 7–9B models at Q4. 16 GB: 14B at Q8 or 20–24B at Q4. 24 GB: 27–32B at Q4.

---

## 3. Install LM Studio

1. Go to **[lmstudio.ai/download](https://lmstudio.ai/download)** (the official site only).
2. Download **LM Studio** for Windows (about 650 MB).
   - That page also offers a different app called *Bionic*. You don't need it.
3. Run the installer (`LM-Studio-x.x.x-x64.exe`) and click through. Leave **"Run LM Studio"** checked at the end and hit **Finish**.

---

## 4. First-launch setup

LM Studio walks you through a short welcome flow:

1. **"Your first model"** suggests a starter model. Click **"Skip for now"**. We'll pick better ones ourselves.
2. **"Advanced settings"**:
   - Turn **Developer Mode ON**. This unlocks the runtime and hardware settings you'll need.
   - "Start local LLM service on login" can stay on or off. It's your call.
3. Click **Continue to LM Studio**, then maximize the window.

---

## 5. Make sure it's using your GPU (AMD = Vulkan)

This is the step that trips up AMD users.

AMD's official AI software (ROCm) doesn't support a lot of consumer cards, including mine. **Vulkan** works on basically any modern AMD card with zero tinkering, and LM Studio supports it out of the box.

1. Press **Ctrl + Shift + R** (or **Settings → Runtime**).
2. Under **Runtime Selections → GGUF**, make sure it says **Vulkan llama.cpp (Windows)**.
   - You'll probably see *CUDA llama.cpp* marked **"Not Compatible"**. That's normal: CUDA is NVIDIA-only.
3. Go to **Settings → Hardware** (**Ctrl + Shift + H**) and confirm:
   - It says **"1 GPU detected with Vulkan"**
   - Your card shows up (mine: *AMD Radeon RX 6700 XT, VRAM 11.98 GB*) with the switch **ON**

If your GPU shows up here, you're good.

> **NVIDIA users:** pick the **CUDA** runtime instead. Everything else in this guide is the same.

---

## 6. Pick models that actually fit

The most popular abliterated models right now are 27B and bigger, and **they don't fit on a 12 GB card**. These are the ones I run, all chosen to fit fully on the GPU:

| # | Model | Uploader | Quant | Size | Why |
|---|---|---|---|---|---|
| 1 | **Qwen3 14B Abliterated** | mlabonne (quantized by bartowski) | Q4_K_S | 8.57 GB | Best all-rounder for 12 GB |
| 2 | **Huihui Gemma 4 12B Abliterated** | huihui-ai | Q4 (QAT) | 7.56 GB | Can also look at images |
| 3 | **GPT-oss 20B Abliterated (NEOPlus)** | DavidAU | IQ4_NL | 11.82 GB | Fast mixture-of-experts model. **Very** tight on VRAM, so use a short context |
| 4 | **Qwen3.5 9B Uncensored (Aggressive)** | HauhauCS | Q4_K_M | 6.55 GB | Quick and capable |
| 5 | **Llama 3.1 8B Instruct Abliterated** | mlabonne | Q4_K_M | 4.92 GB | Fastest and the most battle-tested |

**Total disk space for all five: about 40 GB.** You only load one at a time, so if you're short on space, start with #1 and #5.

### Reading a model name

`Qwen3-14B-abliterated-Q4_K_S.gguf` breaks down as:
- `Qwen3`: the model family
- `14B`: 14 billion parameters (bigger is smarter but heavier)
- `abliterated`: refusals removed
- `Q4_K_S`: the **quantization**, a compression level. Lower numbers mean a smaller file and slightly lower quality. **Q4_K_M is the usual sweet spot.**
- `.gguf`: the file format LM Studio uses

---

## 7. Download the models

All of this happens **inside LM Studio**:

1. Click **Model Search** in the left sidebar.
2. Type the model name, for example `Qwen3-14B-abliterated`.
3. Click the result from the uploader in the table above (check the uploader name, since there are lots of copies).
4. On the right, under **Download Options**:
   - Look for a green **"Full GPU Offload Possible"** badge. That means it fits in your VRAM. 👍
   - If it says **"Partial GPU Offload"** or the default file is too big, **click the file row to open the quant picker** and choose a smaller one. (I had to do this for GPT-oss 20B: the default was 15.7 GB, so I picked the 11.82 GB **IQ4_NL** version.)
5. Click **Download**.
6. Repeat for each model. You can queue them all, and they download in parallel.

What I searched for:

| Search for | Pick |
|---|---|
| `Qwen3-14B-abliterated` | `bartowski/mlabonne_Qwen3-14B-abliterated-GGUF` |
| `Huihui-gemma-4-12B-it abliterated` | `huihui-ai/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated-GGUF` |
| `gpt-oss-20b abliterated` | `DavidAU/OpenAi-GPT-oss-20b-abliterated-uncensored-NEO-Imatrix-gguf` → **NEOPlus IQ4_NL** |
| `Qwen3.5-9B Uncensored HauhauCS` | `HauhauCS/Qwen3.5-9B-Uncensored-HauhauCS-Aggressive` |
| `Meta-Llama-3.1-8B-Instruct-abliterated` | `mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated-GGUF` |

Click the **download icon** (top right) to watch progress. On my connection all five took about 25 minutes.

---

## 8. Load a model and chat

1. When a download finishes, click **Load Model** on its notification. Or go to **Chat** and use the **model picker** at the bottom (**Ctrl + L**).
2. Wait for **"Model loaded successfully"**.
3. Type in the chat box at the bottom. That's it, you're running AI locally.

**To switch models:** press **Ctrl + L** and pick another one. **Only load one at a time**, since two won't fit in 12 GB of VRAM.

**To free up your GPU** (for gaming, image generation, etc.): click the **eject** button next to the model name.

---

## 9. Tips, safety and troubleshooting

### Safety
- **Only use `.gguf` or `.safetensors` files.** Older `.bin`, `.pt` or `.ckpt` files use Python "pickle", which can run hidden code when loaded.
- **Skip torrents and "installer" `.exe`s** from random uploaders claiming to be AI models.
- **Stick to known uploaders** like mlabonne, bartowski, huihui-ai, DavidAU and mradermacher, and check download counts on Hugging Face.
- **Read each model's license.** Some open models restrict commercial use.
- Abliteration can **slightly lower quality**, especially reasoning. Versions labeled "healed" or "DPO" are fine-tuned afterward to repair that.
- "Uncensored" means the model won't refuse. **You're still responsible for what you do with it**, and the law still applies.

### Troubleshooting

| Problem | Fix |
|---|---|
| Super slow responses | The model isn't fully on the GPU. Check the GPU offload slider is at max in the model load settings, or use a smaller quant |
| "Not enough memory" / crash on load | Model plus context is too big. Pick a smaller quant or lower the context length |
| GPU not detected | Update your GPU drivers (AMD Adrenalin / NVIDIA Game Ready), then re-check **Settings → Hardware** |
| CUDA runtime "Not Compatible" | Normal on AMD, use **Vulkan** |
| Download stuck | Pause and resume it in the downloads panel |
| Model rambles or shows `<think>` text | Some models (Qwen3) "think out loud". Turn the **Think** toggle off under the chat box |

### Handy shortcuts
| Shortcut | Does |
|---|---|
| Ctrl + L | Pick or switch model |
| Ctrl + Shift + R | Runtime settings |
| Ctrl + Shift + H | Hardware settings |

---

## 10. Glossary

| Term | Plain English |
|---|---|
| **LLM** | The AI "brain" file that writes text |
| **Weights** | The actual model file you download |
| **Parameters (7B, 14B…)** | How big the model is. Bigger is smarter but needs more memory |
| **Quantization (Q4, Q8…)** | Compression. Smaller files, a bit less quality |
| **GGUF** | The model file format LM Studio uses |
| **VRAM** | Your graphics card's memory. The model needs to fit here |
| **Context** | How much of the conversation the model remembers. Uses extra VRAM |
| **Vulkan / CUDA / ROCm** | Ways for the app to talk to your GPU. AMD uses Vulkan, NVIDIA uses CUDA |
| **Abliterated** | Refusal behavior removed from the model's weights |
| **Hugging Face** | The "GitHub for AI models", where these files are hosted |

---

**Next:** [Part 2: Images & Video with ComfyUI →](PART-2-images-and-video.md)

*Written December 2026. Model names and app versions change fast, so if something here doesn't match what you see, open an issue.*
