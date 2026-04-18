# AI Influencer Model Generator — API Spec v1

## 1. Purpose

Defines the **local backend API contract** between:
- Frontend (React / Desktop UI)
- Backend (FastAPI)

This is designed for:
- local-first usage
- REST-based communication
- simple and scalable structure
- easy migration to SaaS later

---

## 2. API Design Principles

- RESTful structure
- JSON request/response
- consistent naming
- predictable endpoints
- no authentication (local use)
- versioned base path

Base URL:
```
http://localhost:8000/api/v1
```

---

## 3. Core Resource Groups

- Characters
- References
- Presets
- Workflows
- Models & LoRAs
- Generation Jobs
- Outputs
- Gallery
- Exports
- Settings
- System

---

## 4. Character APIs

### Create Character
POST /characters

Body:
```
{
  "name": "model_01",
  "display_name": "Aanya",
  "age_min": 22,
  "age_max": 26,
  "ethnicity_look": "Indian",
  "skin_tone": "fair",
  "niche": "luxury fashion"
}
```

Response:
```
{ "id": 1, "slug": "model_01" }
```

---

### Get Characters
GET /characters

Query:
- search
- status
- niche

---

### Get Character Detail
GET /characters/{id}

---

### Update Character
PUT /characters/{id}

---

### Delete/Archive Character
DELETE /characters/{id}

---

## 5. Reference Image APIs

### Upload Reference
POST /characters/{id}/references

Form-data:
- file
- label
- type

---

### List References
GET /characters/{id}/references

---

### Delete Reference
DELETE /references/{id}

---

## 6. Preset APIs

### Create Preset
POST /presets

### List Presets
GET /presets?type=pose

### Update Preset
PUT /presets/{id}

### Delete Preset
DELETE /presets/{id}

---

## 7. Model APIs

### List Models
GET /models

### Register Model
POST /models

### List LoRAs
GET /loras

---

## 8. Workflow APIs

### List Workflows
GET /workflows

---

## 9. Generation APIs

### Create Job
POST /generation/jobs

Body:
```
{
  "character_id": 1,
  "workflow": "txt2img",
  "prompt": "...",
  "negative_prompt": "...",
  "width": 768,
  "height": 1024,
  "steps": 30,
  "cfg_scale": 7,
  "batch_size": 4
}
```

---

### Get Jobs
GET /generation/jobs

---

### Get Job Detail
GET /generation/jobs/{id}

---

### Cancel Job
POST /generation/jobs/{id}/cancel

---

### Retry Job
POST /generation/jobs/{id}/retry

---

## 10. Output APIs

### Get Outputs by Job
GET /generation/jobs/{id}/outputs

---

### Get Output Detail
GET /outputs/{id}

---

### Mark Favorite
POST /outputs/{id}/favorite

---

### Archive Output
POST /outputs/{id}/archive

---

## 11. Gallery APIs

### Get Gallery
GET /gallery

Filters:
- character
- favorite
- date

---

## 12. Export APIs

### Export Images
POST /exports

Body:
```
{
  "output_ids": [1,2,3],
  "format": "instagram_portrait"
}
```

---

### Get Exports
GET /exports

---

## 13. Settings APIs

### Get Settings
GET /settings

---

### Update Setting
PUT /settings/{key}

---

## 14. System APIs

### Health Check
GET /system/health

Response:
```
{
  "status": "ok",
  "gpu": "available",
  "queue": "idle"
}
```

---

### GPU Status
GET /system/gpu

---

### Logs
GET /system/logs

---

## 15. Standard Response Format

### Success
```
{
  "success": true,
  "data": {...}
}
```

### Error
```
{
  "success": false,
  "error": {
    "code": "JOB_FAILED",
    "message": "Inference failed"
  }
}
```

---

## 16. Pagination Format

```
{
  "items": [...],
  "total": 120,
  "page": 1,
  "page_size": 20
}
```

---

## 17. Future Extensions

- WebSocket for real-time job updates
- Streaming generation preview
- Multi-user auth layer
- Remote API mode

---

## 18. Final Recommendation

Keep v1 APIs:
- simple
- predictable
- thin layer over DB + services

Avoid:
- over-engineering
- too many nested endpoints
- premature optimization

Focus on:
- character → generate → review → export flow
