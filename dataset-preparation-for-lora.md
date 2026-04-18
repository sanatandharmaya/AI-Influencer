# AI Influencer Model Generator — Dataset Preparation for LoRA

## 1. Purpose

This guide explains how to prepare a **high-quality dataset for LoRA training** to achieve strong face consistency.

---

## 2. Goal of Dataset

You want:
- same person identity
- multiple angles
- multiple expressions
- consistent quality

---

## 3. Ideal Dataset Size

### Minimum:
- 15–20 images

### Recommended:
- 30–50 images

### High quality:
- 60+ images

---

## 4. Image Requirements

Each image should be:

- clear and sharp
- high resolution (512+)
- well-lit
- no blur
- no watermark

---

## 5. Diversity Rules

Include variation in:

- angles (front, side, 3/4)
- expressions (smile, neutral)
- lighting (soft, natural)
- background (simple preferred)
- outfits (but not extreme)

---

## 6. Avoid These

❌ extreme angles  
❌ heavy filters  
❌ sunglasses  
❌ covered face  
❌ low resolution  
❌ group photos  

---

## 7. Cropping Strategy

Prepare:

- face crops
- upper-body crops
- full-body (optional)

Best ratio:
- 70% face
- 30% upper-body

---

## 8. Captioning

Each image needs a caption.

Example:
```
photo of a young Indian woman with long black hair, fair skin
```

Keep:
- simple
- consistent

---

## 9. Folder Structure

```
dataset/
  images/
    img_001.png
    img_002.png
  captions/
    img_001.txt
    img_002.txt
```

---

## 10. Cleaning Process

Before training:

- remove duplicates
- remove bad faces
- remove blurry images
- normalize size

---

## 11. Training Tips

- resolution: 512–768
- batch size: small (VRAM safe)
- epochs: 10–20
- learning rate: low

---

## 12. Common Mistakes

❌ too few images  
❌ inconsistent identity  
❌ overfitting dataset  
❌ too many styles  

---

## 13. Output

After training:
- LoRA file (.safetensors)
- use in generation

---

## 14. Final Recommendation

Quality dataset = quality model

Focus on:
- clean images
- consistent identity
- controlled variation
