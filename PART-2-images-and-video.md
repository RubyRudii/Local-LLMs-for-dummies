# Part 2: Making Images (and Video) Locally 🎨🎬

**[← Back to Part 1 (text AI with LM Studio)](README.md)**

Part 1 got you a local *text* AI. This part covers **pictures and video**, also on your own PC with no filters and no subscription.

> **Heads up:** LM Studio can't make images. It only runs text models. For images and video you need a second app, **ComfyUI**. The two run side by side.

Same hardware as Part 1: **AMD RX 6700 XT (12 GB VRAM), 16 GB RAM, Windows.** The image section is exactly what I did. The video section is marked where I haven't tested it myself yet.

---

## Table of contents

1. [Install ComfyUI](#1-install-comfyui)
2. [Understanding the screen](#2-understanding-the-screen)
3. [Your first image (Z-Image Turbo)](#3-your-first-image-z-image-turbo)
4. [The errors I hit, and how I fixed them](#4-the-errors-i-hit-and-how-i-fixed-them)
5. [Save your workflow](#5-save-your-workflow)
6. [Other image models worth trying](#6-other-image-models-worth-trying)
7. [Video generation](#7-video-generation)
8. [Using LM Studio + ComfyUI together](#8-using-lm-studio--comfyui-together)
9. [Rules that still apply](#9-rules-that-still-apply)

---

## 1. Install ComfyUI

1. Go to **[comfy.org/download](https://www.comfy.org/download)** (the official site only).
2. Click **Download Desktop** for Windows (about 220 MB).
   - If your browser shows a "Save file" prompt, click **Save**.
3. Run `Comfy-Desktop-Setup-....exe`. It installs a Visual C++ runtime first, which is normal.
4. In setup:
   - **GPU:** pick **AMD** (or NVIDIA if that's what you have)
   - **Install location:** the default is fine
   - **Migrate from an existing install:** skip

### AMD note
AMD's official AI software (**ROCm**) doesn't list older cards like the RX 6000 series as supported, but **ComfyUI Desktop still worked on my RX 6700 XT**. Its error report showed my card detected as `AMD Radeon RX 6700 XT : native` running on a ROCm build of PyTorch. If yours says *no compatible GPU found*, there are community AMD builds of ComfyUI on GitHub, but they're unofficial, so read their code and issues before you install one.

---

## 2. Understanding the screen

ComfyUI looks scary at first: boxes and wires everywhere. It's just a **recipe that flows left to right**:

```
[Load model] → [Your prompt] → [Picture size] → [Generator] → [Decode] → [Save Image]
```

| Box (called a "node") | What it does |
|---|---|
| **Load Diffusion Model / Load Checkpoint** | Loads the image AI |
| **Load CLIP** | Loads the part that reads your text |
| **CLIP Text Encode (top)** | What you **want** in the picture |
| **CLIP Text Encode (bottom)** | What you **don't** want ("blurry, extra fingers…") |
| **Empty Latent Image** | Picture size (for example 1024 × 1024) |
| **KSampler** | The generator, where the drawing actually happens |
| **Load VAE + VAE Decode** | Turns the AI's internal result into a normal picture |
| **Save Image** | Shows and saves the finished picture |

Other parts of the screen:
- **Left sidebar:** Assets (your gallery), Models, **Workflows** (saved recipes), **Templates** (ready-made recipes)
- **Right panel:** **Issues**, which lists missing files and errors and has a **Download all** button
- **Top:** the blue **Run** button
- **Orange box:** a model file is missing and still needs downloading

---

## 3. Your first image (Z-Image Turbo)

I used **Z-Image Turbo**: great quality, and it handles detailed prompts well.

1. In ComfyUI, open **Templates** (left sidebar) and choose the **Z-Image Turbo** text-to-image template.
2. The right panel will say **"Setup required"** with missing files. Click **Download all**. For me that was about **19 GB**:
   | File | Folder | Size |
   |---|---|---|
   | `z_image_turbo_bf16.safetensors` | `diffusion_models` | 11.46 GB |
   | `qwen_3_4b.safetensors` | `text_encoders` | 7.49 GB |
   | `ae.safetensors` | `vae` | 0.34 GB, **see the next section** |
3. When the boxes stop being orange, type your idea into the **top** prompt box.
4. Click **Run**.

**On a 12 GB card, expect about 6 minutes per 1024 × 1024 image** (mine was ~48 seconds per step × 8 steps). The model barely fits, so close or eject anything else using the GPU first (see [section 8](#8-using-lm-studio--comfyui-together)).

Your images are saved in:
```
C:\Users\<you>\AppData\Local\Comfy-Desktop\ComfyUI-Shared\output
```

---

## 4. The errors I hit, and how I fixed them

### ❌ `Cannot handle this data type: (1, 1, 16), |u1` on Save Image
**What it means:** the picture was generated fine, but the **Load VAE** box was set to `pixel_space`, which does nothing. So **Save Image** received raw AI data (16 layers) instead of a picture (3 colors).

**Fix:**
1. Make sure `ae.safetensors` is in `ComfyUI-Shared\models\vae`. If it's missing, download it from the official [Comfy-Org Z-Image-Turbo page](https://huggingface.co/Comfy-Org/Z-Image-Turbo/tree/main/split_files/vae).
2. Click on the canvas and press **R** to refresh the model lists.
3. In **Load VAE**, choose **`ae.safetensors`**.

### ❌ `The size of tensor a (16) must match the size of tensor b (32)` on VAE Decode
**What it means:** the **wrong VAE** is selected. I had accidentally picked an *audio* VAE (`minimax_h3_audio_vae`) that was downloaded for a different template.

**Fix:** same as above, select **`ae.safetensors`**.

### ⚠️ Hundreds of `lora key not loaded` warnings
**What it means:** a **LoRA** (a style add-on) was added that was made for a *different* model, so it's being ignored.

**Fix:** click the **Load LoRA** box and press **Ctrl + B** to **bypass** it (it turns purple), or delete it. Only use LoRAs made for your exact model.

### 🤔 The prompt was written like a video script
Lines like *"Create a 10-second video… add sound effects…"* don't work. Image models draw **one still frame**. Describe a single moment instead:

> ❌ *Create a 10-second video showcasing a Gundam slowly emerging from a swamp, with thunder sound effects…*
>
> ✅ *RX-78 Gundam emerging from a dense misty swamp, legs sunk in murky green-brown water, gnarled tree roots, sickly yellow-green glowing mist, dark metallic armor, cinematic lighting, photorealistic, highly detailed*

Negative prompt (bottom box): `low quality, blurry, deformed, extra limbs, text, watermark`

---

## 5. Save your workflow

- **Ctrl + S** → give it a name → **Enter**. Reopen it any time from **Workflows** in the left sidebar.
- **Workflow → Export** saves a `.json` file you can back up or share. Drag it onto the canvas to load it.
- **Bonus:** every PNG that ComfyUI makes has its workflow saved inside it. **Drag any generated image onto the canvas** to rebuild the exact setup, prompt and seed that made it.

---

## 6. Other image models worth trying

All of these are open models you run yourself. Download them into the folders ComfyUI's templates point to, and check each model's license.

| Model | Best for | VRAM | Notes |
|---|---|---|---|
| **Z-Image Turbo** | Detailed, prompt-accurate images | ~12 GB | What this guide uses. Slow-ish on 12 GB |
| **SDXL fine-tunes** (e.g. **Juggernaut XL**) | Photorealism, huge style/LoRA library | 6–8 GB | **Fastest and most reliable on 12 GB** |
| **Pony Diffusion V6 XL / Illustrious XL** | Anime and stylized art | 6–8 GB | SDXL-based, lots of LoRAs |
| **FLUX.1 dev (GGUF Q8) / Chroma** | Top-tier photorealism | ~12 GB | Tight on 12 GB, use GGUF versions |

---

## 7. Video generation

> ⚠️ **I haven't run video on my own 12 GB AMD card yet.** This section is based on research, not my own testing. Video is **much** heavier than images, so expect long waits.

Video works in the same ComfyUI app. You just load a video template instead of an image one.

### Which model
| Model | Why | 12 GB reality |
|---|---|---|
| **Wan 2.2 (5B, "TI2V")** | Best open video model, Apache 2.0 license | Start here. 480p, short clips |
| **Wan 2.2 (14B, GGUF Q4)** | Higher quality | Possible on 12 GB at 480p, but ~20 min per 5-second clip |
| **LTX-2** | Fast, can generate audio too | Drop resolution to ~540p on 12 GB |

> 🚩 **Scam alert:** official open Wan releases stop at **2.2**. Sites offering a downloadable "Wan 2.5 / 2.6 / 2.7" are fake or closed-source hosted services.

### Steps
1. **Templates → Video** → pick a **Wan 2.2 5B** template (text/image to video). Exact template names change between ComfyUI versions.
2. **Download all** in the right panel, same as for images.
3. Before your first run, lower the settings:
   - **Resolution:** 480p (e.g. 832 × 480)
   - **Length:** ~2–3 seconds
   - **Frame rate:** 15–16 fps if the scene doesn't need smooth motion
4. Write the prompt like a **shot description**: subject, action, camera, lighting.
   > *A Gundam slowly rises from a misty swamp, water dripping off its armor, low-angle camera, slow push-in, yellow-green fog, cinematic*
5. Click **Run** and go make food. 🍜

**Tip:** make an *image* first, then use **image-to-video** to animate it. You get much more control over how the scene looks.

---

## 8. Using LM Studio + ComfyUI together

They're separate apps, but they pair well: **LM Studio writes the prompt, ComfyUI draws it.**

**Easiest way (no setup):**
1. In LM Studio, ask: *"Write a detailed image prompt for: a Gundam in a swamp at night"*
2. Copy the result.
3. **Eject the model in LM Studio** (the button next to the model name).
4. Paste the prompt into ComfyUI and click **Run**.

### ⚠️ The GPU memory problem
On a 12 GB card **you can't run both at once**:
- Z-Image Turbo alone ≈ **11.7 GB**
- Any LM Studio model ≈ **5–12 GB** more

If both are loaded, generation crawls or crashes. Either **eject the LM Studio model** before generating, or in LM Studio's model load settings set **GPU offload to 0** so the text model runs on your CPU/RAM instead. Writing prompts gets slower, but the two stop fighting over the GPU.

---

## 9. Rules that still apply

"Uncensored" means the **software** won't refuse. **The law still applies**:
- Sexual or intimate images of **real people without their consent** are illegal in many places (including under US federal law).
- **Any** sexual content involving minors is illegal everywhere, full stop.
- Watch copyright and trademarks if you **post or sell** what you make. Fan art of existing characters is a gray area once money is involved.
- Only download models and add-ons from known sources, and prefer `.safetensors` / `.gguf` files.

---

*Written December 2026. ComfyUI changes fast, so if a menu or template name doesn't match, open an issue.*
