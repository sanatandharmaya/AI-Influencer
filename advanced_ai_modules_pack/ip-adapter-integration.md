# AI Influencer — IP-Adapter Integration Guide

## 1. Purpose

IP-Adapter gives stronger identity consistency than plain txt2img and often more flexibility than simple img2img.

Use it when you want:
- same face across many scenes
- stronger reference guidance
- less drift in hairstyle, face shape, and overall identity
- better consistency without training a LoRA first

---

## 2. Where it fits

Your current progression is:

- txt2img
- img2img with reference
- IP-Adapter
- LoRA training

IP-Adapter is the best next step before custom LoRA training.

---

## 3. Core idea

Instead of using the reference only as an image-to-image input, IP-Adapter turns the reference image into a conditioning signal that guides the model during generation.

This means you can keep:
- same identity

while changing:
- pose
- outfit
- scene
- camera angle
- lighting

---

## 4. Required components

You need:

- ComfyUI installed
- base checkpoint
- CLIP Vision model
- IP-Adapter model weights
- reference image input
- workflow with IP-Adapter nodes

Typical folders inside ComfyUI:
- models/checkpoints/
- models/clip_vision/
- models/ipadapter/

---

## 5. Workflow concept

Typical flow:

1. Load checkpoint
2. Load CLIP Vision
3. Load IP-Adapter model
4. Load reference image
5. Encode prompt and negative prompt
6. Apply IP-Adapter conditioning
7. Sample image
8. Decode and save

---

## 6. New backend inputs

Add these fields to generation payload:

- `reference_image_path`
- `use_ip_adapter`
- `ip_adapter_weight`
- `ip_adapter_start_at`
- `ip_adapter_end_at`

Suggested defaults:
- `use_ip_adapter = true`
- `ip_adapter_weight = 0.65`
- `ip_adapter_start_at = 0.0`
- `ip_adapter_end_at = 1.0`

---

## 7. New frontend controls

In Generation Studio add:

- Use IP-Adapter toggle
- Reference image picker
- Adapter weight slider
- Conditioning range controls
- Preview selected reference

Keep UI simple for v1:
- one reference image
- one weight slider

---

## 8. Recommended v1 behavior

Use only the character's primary reference image first.

Flow:
1. User selects character
2. Backend fetches primary reference
3. Backend injects it into IP-Adapter workflow
4. Backend submits to ComfyUI
5. Output saved as normal

This gives a strong first version without overcomplicating the UI.

---

## 9. Suggested parameters

### Safe defaults
- weight: `0.55 to 0.75`
- steps: `28 to 36`
- cfg: `6.5 to 7.5`
- batch: `1`
- resolution: `768x1024`

### If identity is too weak
- increase weight slightly

### If image becomes too stiff or over-constrained
- reduce weight slightly

---

## 10. Strength strategy

Recommended user-facing modes:

- Light Identity Lock
- Balanced Identity Lock
- Strong Identity Lock

Example internal mapping:
- Light = `0.45`
- Balanced = `0.65`
- Strong = `0.80`

---

## 11. Best use cases

IP-Adapter is especially good for:
- same face, different outfits
- same face, different locations
- same face, different camera framing
- same influencer, different post pack

It is weaker for:
- exact body pose control
- exact hand pose control

That is where pose control or ControlNet helps.

---

## 12. Integration plan

### Backend
Add:
- new schema fields
- service method `run_ip_adapter_job(...)`
- workflow JSON loader for IP-Adapter workflow
- primary reference lookup

### Frontend
Add:
- toggle
- slider
- selected reference panel

### Database
Optional:
- store adapter settings inside job metadata

---

## 13. ComfyUI workflow files to create

Recommended files:
- `ip_adapter_single_reference.json`
- `ip_adapter_strong_identity.json`

Start with:
- `ip_adapter_single_reference.json`

---

## 14. Common problems

### Face still changes too much
- use better reference image
- increase weight
- simplify prompt

### Results look too similar
- reduce weight
- vary seed
- vary background and outfit presets

### Output quality drops
- lower cfg
- reduce conflicting prompt terms
- use better base model

---

## 15. Recommended build order

1. Create IP-Adapter ComfyUI workflow
2. Add backend schema fields
3. Read character primary reference
4. Inject reference into workflow
5. Add one frontend toggle
6. Add one weight slider
7. Test same face across 10 scenes

---

## 16. Final recommendation

If you want strong identity without training a LoRA yet, IP-Adapter is the highest-value next step.

Best v1 target:

**one primary reference + one weight slider + one IP-Adapter workflow**
