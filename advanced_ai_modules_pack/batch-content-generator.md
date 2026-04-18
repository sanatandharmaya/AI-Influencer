# AI Influencer — Batch Content Generator

## 1. Purpose

Batch content generation turns your app from a single-image tool into a real content production engine.

Use it when you want:
- 10, 20, or 100 posts in one run
- content themes for a week or month
- structured influencer packs
- multiple scenes with the same character

---

## 2. What it should generate

The batch engine should create combinations of:
- character
- pose
- outfit
- scene
- lighting
- content category
- aspect ratio

Example output pack:
- 5 cafe posts
- 5 travel posts
- 5 mirror selfie posts
- 5 luxury hotel posts

---

## 3. Why it matters

This is one of the biggest product multipliers because it enables:
- agency workflows
- creator packs
- automated posting assets
- scalable content production

---

## 4. Core system design

Input:
- selected character
- selected theme pack
- count
- style rules
- consistency level

Engine:
- build combinations
- generate job queue
- vary seed and presets
- keep identity fixed

Output:
- grouped gallery assets
- export-ready content packs
- metadata for reuse

---

## 5. Batch generation modes

### Mode 1 — Random within rules
Best for quick variety

### Mode 2 — Curated pack
Uses preset combinations you define

### Mode 3 — Campaign pack
Designed for brand or niche-specific content

Start with:
**curated pack mode**

---

## 6. Example pack types

Good v1 packs:
- luxury lifestyle pack
- beach vacation pack
- cafe aesthetic pack
- gym creator pack
- ethnic festive pack
- airport travel pack
- mirror selfie pack

---

## 7. Batch builder logic

For each pack:
1. choose character
2. choose theme
3. choose allowed scenes
4. choose allowed outfits
5. choose allowed poses
6. choose image count
7. generate combinations
8. enqueue jobs

---

## 8. Combination rules

Keep these fixed:
- identity
- face consistency settings
- niche style

Vary these:
- pose
- outfit
- background
- lighting
- camera angle
- seed

Do not vary everything too aggressively or outputs feel unrelated.

---

## 9. Data model additions

Add optional entities like:
- `content_packs`
- `content_pack_items`
- `batch_jobs`

Minimal v1 can store this in JSON metadata.

Example metadata:
- pack name
- pack item number
- theme tag
- selected preset combination

---

## 10. Frontend UI

Add a new screen:
**Batch Content Generator**

Suggested fields:
- character selector
- pack type selector
- number of images
- aspect ratio
- identity strength
- include captions later toggle
- generate button

v1 output:
- queue created
- jobs grouped by pack
- gallery filter by pack

---

## 11. Backend logic

Backend service should:
- read pack definition
- generate item configs
- create multiple generation jobs
- apply seed variation
- attach group metadata

Good service name:
- `BatchContentService`

---

## 12. Pack definition example

Example cafe pack:
- scenes:
  - coffee shop corner
  - window seat cafe
  - outdoor brunch table
- outfits:
  - summer dress
  - casual denim look
  - elegant beige outfit
- poses:
  - sitting relaxed
  - holding coffee
  - looking away candid

Count:
- 12 images

---

## 13. Best v1 behavior

Keep it controlled:
- 1 character
- 1 pack
- 8 to 20 jobs
- simple queue display

Avoid fully random 100-image chaos in the first build.

---

## 14. Quality control rules

Batch systems need filtering.

Add later:
- face similarity score threshold
- reject low-quality outputs
- mark best of pack
- regenerate failed items only

---

## 15. Export logic

Export by pack:
- ZIP
- contact sheet
- folder per campaign

Example structure:
- `/exports/luxury_pack_001/`
- `/exports/beach_pack_001/`

---

## 16. Strong first milestone

Build:
- one batch screen
- three content packs
- 10-image generation mode
- group jobs in gallery

That is enough to prove the system.

---

## 17. Future expansion

Later add:
- auto captions
- hashtag generation
- monthly calendar pack
- brand kit packs
- agency client folders

---

## 18. Final recommendation

Batch generation is the business-scale feature.

Best path:
- first get identity stable
- then add pose presets
- then add curated batch packs

Once this works, your app becomes a true content production system.
