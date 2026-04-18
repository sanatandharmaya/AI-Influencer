# AI Influencer Model Generator — Image Quality Tuning Guide

## 1. Purpose

This guide helps you achieve **high-end, realistic, influencer-quality images**.

Focus:
- realism
- sharpness
- clean faces
- good lighting
- premium “Instagram look”

---

## 2. Quality Pillars

High-quality output depends on:

1. Prompt quality
2. Model selection
3. Resolution strategy
4. Lighting & camera realism
5. Post-processing
6. Consistency control

---

## 3. Prompt Quality Rules

### Good prompt = structured + clear

Always include:
- subject (person)
- appearance
- outfit
- pose
- environment
- lighting
- camera
- style

### Avoid:
- too many adjectives
- conflicting styles
- random keywords

---

## 4. Model Selection

Use models optimized for:
- realistic humans
- photography style

### Tips:
- avoid anime/stylized models
- prefer photorealistic checkpoints
- test 2–3 models and stick to one

---

## 5. Resolution Strategy

### Best workflow:
1. Generate at medium resolution (768×1024)
2. Upscale to 2× (1536×2048)

### Why:
- better details
- fewer artifacts
- faster generation

---

## 6. Lighting Matters Most

Bad lighting = fake look

### Best lighting styles:
- natural sunlight
- golden hour
- soft studio light
- window light

### Avoid:
- harsh shadows
- flat lighting
- overexposed highlights

---

## 7. Camera Realism

Add realistic camera terms:

Examples:
- DSLR photography
- 50mm lens
- shallow depth of field
- bokeh background

---

## 8. Face Quality Tips

- use clear reference images
- avoid extreme angles initially
- add:
  - "detailed face"
  - "sharp focus"
- apply face restoration after generation

---

## 9. Skin & Texture

For realism:

Use:
- natural skin texture
- soft lighting
- avoid over-smoothing

Avoid:
- plastic skin
- over-airbrushed look

---

## 10. Hands & Anatomy Fix

Common issue: bad hands

### Fix:
- use lower CFG (6–7)
- avoid complex hand poses
- add negative prompt:
  - "extra fingers"
  - "deformed hands"

---

## 11. Style Consistency

Pick one style:

- luxury fashion
- casual lifestyle
- travel blogger

Do NOT mix:
- cinematic + anime + hyperrealistic

---

## 12. Color Grading

Improve look with:

- warm tones (lifestyle)
- cool tones (editorial)
- contrast boost
- slight saturation increase

---

## 13. Post Processing

After generation:
- upscale 2×
- face restore
- slight sharpening
- optional color grading

---

## 14. Negative Prompt Importance

Always include:

```
blurry, low quality, bad anatomy, distorted face, extra fingers, watermark
```

---

## 15. Testing Strategy

Test variations:

- same prompt, different seeds
- same character, different lighting
- same setup, different model

Keep best outputs.

---

## 16. Common Mistakes

❌ Too many keywords  
❌ Mixing styles  
❌ High CFG (>10)  
❌ High resolution directly  
❌ No reference images  

---

## 17. Recommended Default Setup

- Resolution: 768×1024
- Steps: 30
- CFG: 7
- Batch: 2
- 1 reference image
- 1 LoRA (optional)

---

## 18. Final Recommendation

For best results:

**Keep it simple, realistic, and consistent**

Focus on:
- good prompt
- good lighting
- stable identity

This alone gives **80% of premium quality**.
