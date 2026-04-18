# AI Influencer Model Generator — Generation Workflow Spec v1

## 1. Purpose

Defines how image generation works end-to-end in the local system.

Covers:
- prompt construction
- parameter handling
- job execution
- pipeline stages
- consistency logic
- output handling

---

## 2. Core Workflow Types

1. txt2img (text to image)
2. img2img (variation)
3. inpainting
4. face-lock / reference-based
5. upscale

---

## 3. Standard Generation Pipeline

Step-by-step:

1. User input (UI selections)
2. Prompt builder
3. Parameter builder
4. Job creation
5. Queue processing
6. Model loading
7. Inference execution
8. Post-processing
9. Save outputs
10. Update DB
11. Display results

---

## 4. Prompt Builder Logic

### Inputs:
- character defaults
- selected presets
- manual edits

### Process:
1. base prompt (character)
2. inject presets (pose, outfit, scene)
3. append style modifiers
4. enforce identity tokens
5. merge negative prompts

### Output:
- final_prompt
- final_negative_prompt

---

## 5. Parameter Builder

### Inputs:
- character defaults
- preset parameters
- user overrides

### Output:
- width
- height
- steps
- cfg_scale
- sampler
- seed
- batch_size
- reference_strength

---

## 6. Job Creation

Create record in `generation_jobs`:
- status = queued
- store prompts
- store parameters
- assign job_uid

---

## 7. Queue Execution

Worker picks job:

1. update status → running
2. load model
3. load LoRA (if any)
4. prepare conditioning
5. run pipeline
6. capture outputs

---

## 8. AI Pipeline Stages

### Stage 1: Conditioning
- text embeddings
- reference image embedding (optional)
- pose conditioning (optional)

### Stage 2: Sampling
- diffusion steps
- CFG guidance
- seed control

### Stage 3: Decoding
- latent → image

---

## 9. Consistency Logic

### Methods:
- seed reuse
- reference images
- LoRA
- prompt locking

### Modes:
- weak consistency (seed only)
- medium (reference + prompt)
- strong (LoRA + reference)

---

## 10. Post Processing

After generation:
- face restore
- upscale (optional)
- thumbnail creation
- metadata attach

---

## 11. Output Handling

For each image:
- save to disk
- create thumbnail
- insert into `generation_outputs`

---

## 12. Error Handling

If failure:
- mark job failed
- store error_message
- log event

---

## 13. Retry Logic

User can:
- retry same job
- clone job settings
- adjust parameters

---

## 14. Performance Notes

- batch size impacts VRAM
- resolution impacts time
- LoRA adds overhead
- upscaling doubles compute

---

## 15. Future Enhancements

- multi-GPU support
- async pipeline stages
- caching embeddings
- priority queue

---

## 16. Final Recommendation

Start simple:
- txt2img
- basic presets
- queue system

Then expand into:
- face consistency
- advanced workflows
- automation
