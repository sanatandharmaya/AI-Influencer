# AI Influencer Model Generator — MVP Development Plan (Local)

## 1. Goal

Build a **working local MVP** that can:

- create a consistent AI influencer
- generate multiple images with same identity
- vary pose, outfit, and background
- review and export images

This plan is optimized for:
- solo developer or small team
- 2–6 weeks timeline
- local GPU setup

---

## 2. MVP Scope (Strict)

### Must Have
- Character creation
- Reference image upload
- Basic prompt builder
- txt2img generation
- Job queue (simple)
- Gallery view
- Image detail view
- Export images
- Local storage

### Not Required (for MVP)
- LoRA training
- multi-user support
- cloud infra
- advanced automation
- video generation

---

## 3. Tech Stack (MVP)

Frontend:
- React (Vite or Next.js)

Backend:
- FastAPI (Python)

AI:
- ComfyUI OR Diffusers

Database:
- SQLite

Queue:
- simple background worker (thread or asyncio)

---

## 4. Development Phases

## Phase 1 — Setup (2–3 days)

Tasks:
- project repo setup
- folder structure
- FastAPI server
- React frontend skeleton
- SQLite setup
- basic routing

Output:
- app runs locally
- API connected to frontend

---

## Phase 2 — Character Module (3–5 days)

Tasks:
- create character form
- save to DB
- character list screen
- character detail screen
- upload reference images
- store images locally

Output:
- user can create and manage characters

---

## Phase 3 — Generation Core (5–8 days)

Tasks:
- integrate AI pipeline
- build prompt builder logic
- create generation endpoint
- create job queue system
- save job in DB
- execute job in worker
- save output images

Output:
- user can generate images

---

## Phase 4 — Generation Studio UI (4–6 days)

Tasks:
- build generation screen
- connect character selector
- connect prompt fields
- add resolution + steps controls
- add generate button
- show job status

Output:
- usable generation UI

---

## Phase 5 — Gallery + Review (4–5 days)

Tasks:
- gallery grid UI
- image detail screen
- metadata display
- favorite toggle
- archive toggle

Output:
- user can review outputs

---

## Phase 6 — Export System (2–3 days)

Tasks:
- export API
- export UI
- format presets (portrait, square)
- zip export

Output:
- user can export images

---

## Phase 7 — Settings + Polish (3–4 days)

Tasks:
- settings screen
- model path config
- output folder config
- GPU detection
- error handling
- loading states
- UI cleanup

Output:
- stable local app

---

## 5. Timeline Summary

| Phase | Time |
|------|------|
| Setup | 2–3 days |
| Character Module | 3–5 days |
| Generation Core | 5–8 days |
| Studio UI | 4–6 days |
| Gallery | 4–5 days |
| Export | 2–3 days |
| Polish | 3–4 days |

### Total:
**~3 to 5 weeks (solo dev)**

---

## 6. Daily Build Order (Recommended)

Day 1–3:
- setup backend + frontend

Day 4–7:
- character system

Day 8–15:
- generation pipeline

Day 16–20:
- generation UI

Day 21–25:
- gallery + export

Day 26–30:
- polish

---

## 7. Key Risks

- GPU setup issues
- model compatibility
- slow inference
- inconsistent face output
- UI complexity creep

---

## 8. Success Criteria

MVP is successful if:

- same character can be reused
- images look consistent enough
- generation works reliably
- UI is usable
- export works

---

## 9. Next After MVP

- add presets
- add better consistency tools
- add LoRA training
- optimize performance
- prepare for SaaS

---

## 10. Final Recommendation

Focus only on:

**Character → Generate → Review → Export**

If you get this loop right, your product already has strong value.
