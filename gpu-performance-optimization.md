# AI Influencer Model Generator — GPU Performance Optimization Guide

## 1. Purpose

This guide explains how to **optimize GPU performance** for your local AI influencer generator.

Goals:
- faster image generation
- avoid crashes (OOM errors)
- maximize GPU usage
- stable long-running sessions

---

## 2. Key Performance Factors

Performance depends on:

- GPU VRAM (most important)
- resolution (width × height)
- batch size
- number of steps
- model size
- LoRA usage
- ControlNet usage
- upscaling

---

## 3. VRAM Management

### Common VRAM Limits

| GPU | VRAM |
|-----|------|
| RTX 3060 | 12 GB |
| RTX 4070 | 12 GB |
| RTX 4080 | 16 GB |
| RTX 4090 | 24 GB |

---

### VRAM Tips

- lower resolution if OOM
- reduce batch size
- avoid multiple LoRAs
- disable unused nodes
- use half precision (fp16)

---

## 4. Resolution Strategy

### Recommended sizes

| Use Case | Resolution |
|----------|-----------|
| Testing | 512×768 |
| Standard | 768×1024 |
| High Quality | 1024×1536 |

### Rule:
Higher resolution = slower + more VRAM

---

## 5. Batch Size Optimization

- Batch = number of images per job

### Guidelines:
- 1–2 for low VRAM
- 2–4 for mid GPUs
- 4–8 for 4090

### Tip:
Batching is faster than multiple single runs

---

## 6. Steps Optimization

- Steps = diffusion iterations

### Guidelines:
- 20–30 → fast preview
- 30–40 → good quality
- 40–60 → high quality (slower)

---

## 7. CFG Scale

- Controls prompt strength

### Recommended:
- 6–8 for realistic images

Too high:
- artifacts
- distorted faces

---

## 8. LoRA Optimization

- Each LoRA increases compute

### Tips:
- use 1–2 LoRAs max
- keep strength moderate (0.6–0.9)
- avoid stacking too many

---

## 9. ControlNet Optimization

- Very heavy on VRAM

### Tips:
- enable only when needed
- reduce resolution when using
- use lightweight models

---

## 10. Upscaling Strategy

### Avoid:
- generating high resolution directly

### Instead:
1. generate at 768×1024
2. upscale 2× later

Benefits:
- faster
- less VRAM
- better quality

---

## 11. Model Loading Optimization

- load model once
- reuse for multiple jobs
- avoid frequent reloads

---

## 12. Disk & Cache Optimization

- use NVMe SSD
- clear temp cache regularly
- separate:
  - models
  - outputs
  - temp files

---

## 13. Parallel Jobs

### Warning:
Running multiple jobs in parallel:
- increases VRAM usage
- may crash

### Recommendation:
- limit to 1–2 parallel jobs

---

## 14. Monitoring

Track:
- GPU usage (%)
- VRAM usage
- generation time per image
- queue length

Tools:
- nvidia-smi
- built-in logs

---

## 15. Common Errors

### CUDA Out of Memory
Fix:
- reduce resolution
- reduce batch
- restart app

### Slow Generation
Fix:
- reduce steps
- reduce LoRAs
- disable ControlNet

---

## 16. Recommended Default Config (MVP)

- Resolution: 768×1024
- Steps: 30
- CFG: 7
- Batch: 2
- LoRA: max 1
- ControlNet: off (default)

---

## 17. Advanced Optimization (Future)

- xFormers / memory efficient attention
- TensorRT (advanced)
- multi-GPU scaling
- caching embeddings
- dynamic batch sizing

---

## 18. Final Recommendation

Start with stable settings:

- medium resolution
- low batch
- simple pipeline

Then optimize gradually.

Goal:
**stable > fast > complex**
