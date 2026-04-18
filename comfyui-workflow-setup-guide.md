# AI Influencer Model Generator — ComfyUI Workflow Setup Guide

## 1. Purpose

This guide explains how to set up a **working local AI generation pipeline using ComfyUI** for your AI influencer generator.

Goal:
- consistent character generation
- reusable workflows
- support for presets (pose, outfit, scene)
- scalable pipeline for future upgrades

---

## 2. Why ComfyUI

ComfyUI is recommended because:
- node-based flexible workflows
- supports SDXL / advanced models
- easy LoRA integration
- ControlNet support (pose, depth, etc.)
- reference image conditioning
- production-like pipelines locally

---

## 3. Installation Steps

### Step 1: Install Python
- Python 3.10 recommended

### Step 2: Clone ComfyUI
```
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
```

### Step 3: Install dependencies
```
pip install -r requirements.txt
```

### Step 4: Run ComfyUI
```
python main.py
```

Open:
```
http://localhost:8188
```

---

## 4. Folder Setup

Inside ComfyUI:

```
models/
  checkpoints/
  loras/
  vae/
  controlnet/
  embeddings/
```

---

## 5. Required Models

Minimum setup:

- Base model (SDXL or similar)
- VAE (if required)
- 1–2 LoRAs (optional)
- ControlNet (optional for pose)

---

## 6. Core Workflow (txt2img)

### Basic nodes:
1. Load Checkpoint
2. CLIP Text Encode (positive)
3. CLIP Text Encode (negative)
4. KSampler
5. VAE Decode
6. Save Image

---

## 7. Character Consistency Workflow

To improve consistency:

### Add:
- IP-Adapter or reference image node
- LoRA Loader
- Fixed seed (optional)

### Flow:
- reference image → conditioning
- prompt + reference → sampler

---

## 8. Pose Control Workflow

Add ControlNet:

- OpenPose model
- pose image input
- connect to sampler

This allows:
- same character
- different pose

---

## 9. Recommended Workflow Types

Create separate JSON workflows:

### 1. txt2img_basic.json
- simple generation

### 2. txt2img_face_lock.json
- reference image
- stronger identity

### 3. pose_control.json
- ControlNet pose

### 4. img2img_variation.json
- variation from existing image

### 5. upscale.json
- post-processing

---

## 10. Integration with Backend

Your backend should:

1. load workflow JSON
2. inject:
   - prompt
   - negative prompt
   - seed
   - width/height
   - LoRA strength
3. send to ComfyUI API
4. poll for result
5. save output

---

## 11. Prompt Injection Example

Replace nodes dynamically:

```
positive_prompt_node.text = final_prompt
negative_prompt_node.text = final_negative
sampler.seed = seed
sampler.steps = steps
```

---

## 12. Output Handling

After generation:
- save image path
- generate thumbnail
- return to backend
- store metadata in DB

---

## 13. Performance Tips

- use lower steps for testing (20–30)
- batch size carefully (VRAM dependent)
- avoid too many LoRAs at once
- cache models in memory
- reuse pipeline where possible

---

## 14. Common Issues

### GPU not detected
- install CUDA
- check torch version

### Out of memory
- reduce resolution
- reduce batch size
- enable VRAM optimization

### Bad faces
- add face restore
- improve reference images

---

## 15. Future Enhancements

- multi-reference blending
- automatic best-face selection
- style transfer pipeline
- batch preset execution

---

## 16. Final Recommendation

Start with:
- simple txt2img workflow
- add reference conditioning
- then add pose control

Avoid:
- over-complicated pipelines early

Focus on:
- consistent identity
- stable outputs
