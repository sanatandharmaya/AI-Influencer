# AI Influencer — Character Reference Upload + Face Consistency v1

## 1. Purpose

This module enables:
- uploading reference images
- linking them to a character
- improving face consistency in generation

This is the **bridge between random faces → consistent influencer identity**

---

## 2. Core Features

### 2.1 Upload Reference Images
- upload multiple images per character
- store locally
- preview thumbnails

### 2.2 Reference Management
- assign to character
- mark primary image
- delete / reorder images

### 2.3 Metadata
- angle (front / side / 3/4)
- expression (smile / neutral)
- lighting type
- tags

### 2.4 Face Consistency Input
- pass references into ComfyUI workflow
- enable img2img / IP-Adapter / ControlNet (future)

---

## 3. Backend Changes

## 3.1 New Table: character_references

```sql
CREATE TABLE character_references (
  id INTEGER PRIMARY KEY,
  character_id INTEGER,
  file_path TEXT,
  is_primary BOOLEAN DEFAULT 0,
  angle TEXT,
  expression TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 3.2 API Endpoints

### Upload
POST /characters/{id}/references/upload

### List
GET /characters/{id}/references

### Delete
DELETE /references/{id}

### Set Primary
POST /references/{id}/set-primary

---

## 3.3 File Storage

Local path:
```
/data/characters/{character_id}/references/
```

Example:
```
data/characters/1/references/img_001.png
```

---

## 4. Frontend Changes

## 4.1 Characters Page

Add:
- Upload button
- Image grid
- Primary badge
- Delete button

---

## 4.2 Generation Studio

Add:
- "Use references" toggle
- preview selected reference images

---

## 5. ComfyUI Integration (v1)

### Option 1 (simple)
- use first reference as img2img input

### Option 2 (better)
- use IP-Adapter node (future)

---

## 6. Basic Workflow Change

Current:
```
prompt → txt2img
```

New:
```
reference image → conditioning → generation
```

---

## 7. Minimal Implementation (MVP)

Start with:

- upload 3–5 images
- store locally
- pick 1 primary image
- send as img2img input

---

## 8. Future Enhancements

- multi-reference blending
- face embedding storage
- automatic face alignment
- LoRA training integration

---

## 9. Folder Structure

```
backend/
  data/
    characters/
      1/
        references/
          img_001.png
          img_002.png
```

---

## 10. Final Recommendation

Do NOT overcomplicate v1.

Start with:
- upload
- store
- select primary
- use in generation

This alone gives **major consistency improvement**.
