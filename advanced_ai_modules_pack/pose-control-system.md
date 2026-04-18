# AI Influencer — Pose Control System

## 1. Purpose

Pose control lets you keep the same character while intentionally changing body posture and framing.

Use it when you want:
- standing pose
- walking pose
- selfie pose
- sitting pose
- hand-on-hip pose
- over-shoulder pose

---

## 2. Why pose control matters

Without pose control:
- pose is random
- output may not match content plan
- brand/post consistency is weaker

With pose control:
- content packs become predictable
- one character can produce many structured shots
- workflow becomes closer to a real creative studio

---

## 3. Main implementation options

### Option 1 — Pose preset prompts
Simplest:
- prompt-only pose descriptions
- lowest precision

### Option 2 — OpenPose / ControlNet
Best practical option:
- reference stick figure or pose image
- stronger body guidance

### Option 3 — Depth + pose combo
Advanced:
- more structure
- more setup complexity

For your product, start with:
**pose presets + OpenPose workflow**

---

## 4. Core modules

You need:

- pose preset library
- pose image input or OpenPose skeleton
- ComfyUI workflow with pose conditioning
- frontend pose selector
- backend workflow injection

---

## 5. Pose preset categories

Good v1 presets:

- standing confident
- walking casual
- selfie front
- sitting cafe
- crossed arms
- one hand on waist
- waving
- saluting / hand on forehead
- looking back over shoulder
- holding coffee

---

## 6. Frontend UI additions

In Generation Studio add:

- Pose mode:
  - none
  - preset only
  - pose image
- Pose preset selector
- Pose reference upload
- Pose strength slider

Keep v1 simple:
- use preset selector
- allow optional pose image upload later

---

## 7. Backend additions

Add generation fields like:

- `pose_mode`
- `pose_preset`
- `pose_image_path`
- `pose_strength`

Example values:
- `pose_mode = "preset"`
- `pose_preset = "standing_confident"`
- `pose_strength = 0.8`

---

## 8. Database storage

Store in generation job metadata:
- selected pose preset
- pose image path if used
- strength value

This helps with:
- reproducibility
- repeating successful shots
- content pack generation later

---

## 9. Pose workflow concept

Standard pose-guided flow:

1. Load base model
2. Load reference identity input
3. Load pose conditioning image
4. Encode prompt
5. Apply pose control
6. Sample image
7. Decode and save

For best results combine:
- IP-Adapter for identity
- OpenPose for body pose

---

## 10. Recommended v1 architecture

### Phase 1
- pose presets only
- pose phrases injected into prompt

### Phase 2
- OpenPose conditioning
- upload pose reference image

### Phase 3
- pose library thumbnails
- reusable pose packs

---

## 11. Pose preset prompt examples

### Standing confident
- standing confidently, relaxed posture, balanced weight, facing camera

### Walking casual
- walking naturally, slight movement in dress, candid motion, lifestyle pose

### Selfie
- holding phone in one hand, selfie angle, casual expression, social media style

### Sitting cafe
- seated at cafe table, relaxed posture, one hand near coffee cup

---

## 12. Good product behavior

When user chooses a pose preset:
- inject pose phrase automatically
- optionally attach pose control workflow
- preserve identity settings

User should not have to write complex pose prompts manually.

---

## 13. Common issues

### Pose follows badly
- increase pose strength
- simplify prompt
- reduce competing instructions

### Face degrades with pose control
- combine with IP-Adapter
- lower total conditioning complexity
- use better base model

### Hands look wrong
- avoid extreme hand presets first
- use anatomy-safe prompts
- keep simple v1 pose set

---

## 14. Best first milestone

Build this first:
- 10 pose presets
- dropdown selector
- prompt injection
- later connect OpenPose

This gives fast value before heavy workflow complexity.

---

## 15. Final recommendation

Pose control should be introduced in layers.

Best path:
- prompt pose presets first
- OpenPose next
- IP-Adapter + OpenPose combined after that

This becomes the foundation for repeatable content production.
