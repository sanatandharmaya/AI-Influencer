# AI Influencer Fullstack Starter — Run Guide and Setup Checklist

## 1. Purpose

This guide helps you run the **full local stack** successfully:

- ComfyUI
- FastAPI backend
- React frontend
- SQLite local database
- end-to-end generation test

It is designed to reduce setup mistakes and make first run easier.

---

## 2. What You Need Before Starting

## Software
- Python **3.10 or 3.11**
- Node.js **18+**
- npm
- Git
- NVIDIA GPU drivers installed
- ComfyUI installed locally

## Hardware
Recommended minimum:
- NVIDIA GPU with **12 GB VRAM**
- **16 GB RAM**
- **500 GB SSD**

Better:
- **RTX 4070 / 4080 / 4090**
- **32 GB RAM**
- **1 TB SSD**

---

## 3. Project Components

You will run 3 things:

1. **ComfyUI**
2. **Backend** (`FastAPI`)
3. **Frontend** (`React + Vite`)

### Local URLs
- ComfyUI: `http://127.0.0.1:8188`
- Backend API: `http://127.0.0.1:8000`
- Backend docs: `http://127.0.0.1:8000/docs`
- Frontend: `http://127.0.0.1:5173`

---

## 4. Recommended Folder Layout on Your PC

Example:

```text
D:\AIInfluencerProject\
├── ComfyUI\
├── ai_influencer_fullstack_starter\
│   ├── backend\
│   └── frontend\
```

This is not mandatory, but it keeps setup simple.

---

## 5. Step 1 — Prepare ComfyUI

## 5.1 Install ComfyUI
If not already installed:

```bash
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
pip install -r requirements.txt
python main.py
```

Open:
`http://127.0.0.1:8188`

## 5.2 Put model files in correct folders

Inside ComfyUI:

```text
ComfyUI/
└── models/
    ├── checkpoints/
    ├── loras/
    ├── vae/
    ├── controlnet/
    └── embeddings/
```

At minimum, add:
- one realistic checkpoint in `checkpoints/`

## 5.3 Important workflow update
In your fullstack starter, open:

```text
backend/examples/workflows/txt2img_basic_api.json
```

Replace:

```json
"ckpt_name": "YOUR_MODEL_NAME.safetensors"
```

with your actual checkpoint filename, for example:

```json
"ckpt_name": "juggernautXL_v9.safetensors"
```

This step is required.

---

## 6. Step 2 — Prepare Backend

Open terminal in:

```text
ai_influencer_fullstack_starter/backend
```

## 6.1 Create virtual environment

### Windows
```bash
python -m venv .venv
.venv\Scripts\activate
```

### Mac/Linux
```bash
python -m venv .venv
source .venv/bin/activate
```

## 6.2 Install dependencies
```bash
pip install -r requirements.txt
```

## 6.3 Optional `.env`
Create `.env` from `.env.example` if you want custom values.

Example:

```env
APP_NAME=AI Influencer Backend
APP_ENV=development
DATABASE_URL=sqlite:///./data/app.db
API_PREFIX=/api/v1
COMFYUI_BASE_URL=http://127.0.0.1:8188
```

## 6.4 Run backend
```bash
uvicorn app.main:app --reload
```

Open:
- API root: `http://127.0.0.1:8000`
- Swagger docs: `http://127.0.0.1:8000/docs`

## 6.5 First backend checks
Verify:
- server starts without import errors
- `data/app.db` gets created
- `/docs` opens successfully

---

## 7. Step 3 — Prepare Frontend

Open a new terminal in:

```text
ai_influencer_fullstack_starter/frontend
```

## 7.1 Install dependencies
```bash
npm install
```

## 7.2 Run frontend
```bash
npm run dev
```

Open:
`http://127.0.0.1:5173`

## 7.3 First frontend checks
Verify:
- dashboard opens
- sidebar renders
- no blank page
- no red error overlay

---

## 8. Correct Start Order

Always start in this order:

1. **ComfyUI**
2. **Backend**
3. **Frontend**

This avoids connection failures during job submission.

---

## 9. First End-to-End Test

## 9.1 Open frontend
Go to:
`http://127.0.0.1:5173`

## 9.2 Create a character
Open **Characters** and create one test character.

Example:
- Name: `model_01`
- Display Name: `Aanya`
- Niche: `Luxury Fashion`
- Ethnicity Look: `Indian`
- Skin Tone: `Fair`

Save it.

## 9.3 Open Generation Studio
Go to **Generation Studio**.

Use a simple test prompt:

```text
beautiful 24-year-old Indian woman, elegant face, long black hair, luxury fashion photography, natural sunlight, realistic, highly detailed
```

Negative prompt:

```text
blurry, low quality, extra fingers, distorted face, watermark
```

Recommended first test settings:
- Width: `768`
- Height: `1024`
- Steps: `30`
- CFG: `7`
- Seed: `123456789`
- Batch: `1`
- Run immediately via ComfyUI: `true`

## 9.4 Submit
Click **Run Generation**.

Expected flow:
- backend creates job
- backend calls ComfyUI
- ComfyUI runs workflow
- backend saves output records
- job status becomes `completed`

## 9.5 Check jobs
Open **Jobs** page.

Expected:
- latest job visible
- status `completed` or `failed`

## 9.6 Check gallery
Open **Gallery** page.

Expected:
- new output record visible
- ComfyUI `view_url` visible

---

## 10. Backend API Test Without Frontend

You can also test directly in Swagger.

Open:
`http://127.0.0.1:8000/docs`

### Try:
- `POST /api/v1/characters`
- `GET /api/v1/characters`
- `POST /api/v1/generation/jobs`
- `GET /api/v1/generation/jobs`
- `GET /api/v1/outputs`

This is useful for debugging whether the problem is frontend or backend.

---

## 11. Setup Checklist

## 11.1 ComfyUI checklist
- [ ] ComfyUI installed
- [ ] ComfyUI opens in browser
- [ ] realistic checkpoint file placed in `models/checkpoints`
- [ ] checkpoint name updated in backend workflow JSON
- [ ] test workflow runs directly in ComfyUI

## 11.2 Backend checklist
- [ ] Python venv created
- [ ] dependencies installed
- [ ] backend starts successfully
- [ ] SQLite DB created
- [ ] `/docs` opens
- [ ] `/api/v1/system/health` returns success

## 11.3 Frontend checklist
- [ ] npm packages installed
- [ ] frontend starts successfully
- [ ] dashboard opens
- [ ] characters page works
- [ ] generation studio loads

## 11.4 End-to-end checklist
- [ ] test character created
- [ ] generation job submitted
- [ ] job completes
- [ ] output appears in gallery
- [ ] favorite toggle works

---

## 12. Common Problems and Fixes

## Problem 1 — Backend cannot connect to ComfyUI
### Symptoms
- job fails immediately
- connection refused error
- timeout

### Fix
- make sure ComfyUI is running
- verify `COMFYUI_BASE_URL`
- open `http://127.0.0.1:8188` manually

---

## Problem 2 — Wrong checkpoint name
### Symptoms
- ComfyUI job fails
- workflow error about model loading

### Fix
Open:

```text
backend/examples/workflows/txt2img_basic_api.json
```

Set real model filename in:
```json
"ckpt_name"
```

---

## Problem 3 — Workflow node mismatch
### Symptoms
- backend error when injecting prompt or size
- missing node key

### Fix
Your ComfyUI exported workflow may use different node IDs.
Update mapping in:

```text
backend/app/integrations/comfyui/workflow_mapper.py
```

Match node IDs to your actual exported workflow.

---

## Problem 4 — No outputs saved
### Symptoms
- job completed but gallery empty

### Fix
- check backend logs
- check `outputs` table got rows
- verify ComfyUI history contains `images`
- verify backend parsed history correctly

---

## Problem 5 — CUDA out of memory
### Symptoms
- generation crashes
- GPU memory error

### Fix
Reduce:
- width/height
- batch size
- steps

Use:
- 768×1024
- batch 1
- steps 20–30

---

## Problem 6 — Frontend API errors
### Symptoms
- buttons fail
- fetch error
- CORS-like issues

### Fix
- confirm backend is running on `127.0.0.1:8000`
- confirm API base in frontend matches backend
- restart frontend after changes

---

## 13. Logs You Should Watch

## Backend terminal
Watch for:
- import errors
- DB errors
- request errors
- ComfyUI connection errors

## ComfyUI terminal
Watch for:
- model loading issues
- node execution errors
- VRAM errors
- missing workflow nodes

## Browser console
Watch for:
- frontend fetch failures
- runtime JS errors

---

## 14. Recommended First Stable Settings

For first successful run, use:

- Width: `768`
- Height: `1024`
- Steps: `30`
- CFG: `7`
- Seed: `123456789`
- Batch: `1`

Avoid on first test:
- multiple LoRAs
- ControlNet
- very high resolution
- batch > 1

---

## 15. What Success Looks Like

You are successful when:

1. frontend opens
2. backend docs open
3. ComfyUI is reachable
4. you create a character
5. one generation job completes
6. one output appears in gallery
7. favorite toggle works

That means your local base system is working.

---

## 16. Recommended Next Build Steps After First Run

After first successful run:

### Phase 1
- improve prompt presets
- add better output preview
- add output thumbnails
- add job retry button

### Phase 2
- add character reference upload
- add face consistency controls
- add img2img workflow
- add export system

### Phase 3
- add LoRA support
- add multi-reference conditioning
- add stronger gallery filtering
- add desktop packaging

---

## 17. Final Recommendation

Do not try to make everything advanced on day 1.

First, prove this loop works:

**Character → Generate → Job Complete → Gallery Output**

Once that works, everything else becomes much easier.

---

## 18. Quick Run Commands Summary

## ComfyUI
```bash
cd ComfyUI
python main.py
```

## Backend
```bash
cd ai_influencer_fullstack_starter/backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Frontend
```bash
cd ai_influencer_fullstack_starter/frontend
npm install
npm run dev
```
