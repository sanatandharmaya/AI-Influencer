# AI Influencer Model Generator — Database Schema v1

## 1. Purpose

This document defines the **v1 local database schema** for the AI Influencer Model Generator.

The schema is designed for:

- local-first usage
- single-user or small internal team usage
- SQLite as the initial database
- future migration to PostgreSQL if needed
- clear support for:
  - character profiles
  - reference images
  - presets
  - workflows
  - generation jobs
  - outputs
  - exports
  - settings
  - logs
  - optional LoRA/model management

---

## 2. Database Choice

## 2.1 Initial recommendation
Use **SQLite** for v1 because:

- simple local setup
- no separate DB server required
- easy backup and restore
- good enough for single-machine use
- works well with FastAPI + SQLAlchemy

## 2.2 Upgrade path
Later, migrate to **PostgreSQL** if you need:

- multiple concurrent users
- networked access
- more complex reporting
- more advanced search
- future cloud migration

---

## 3. Design Principles

The schema should follow these principles:

- keep core entities separate
- avoid overloading one table with too many JSON blobs
- allow flexible metadata where variation is expected
- store file paths, not binary image data
- track generations and outputs separately
- preserve reproducibility
- support future add-ons without major redesign

---

## 4. Main Entity Overview

The v1 schema includes these main entities:

- `characters`
- `character_reference_images`
- `character_tags`
- `character_presets`
- `presets`
- `workflows`
- `models`
- `loras`
- `generation_jobs`
- `generation_outputs`
- `job_events`
- `exports`
- `app_settings`
- `audit_logs`

Optional future tables:
- `training_datasets`
- `lora_training_jobs`
- `similarity_scores`
- `content_packs`

---

## 5. Relationship Summary

```text
characters
 ├── character_reference_images
 ├── character_tags
 ├── character_presets
 ├── generation_jobs
 └── generation_outputs

presets
 └── character_presets

workflows
 └── generation_jobs

models
 ├── loras
 └── generation_jobs

generation_jobs
 ├── generation_outputs
 └── job_events

generation_outputs
 └── exports
```

---

## 6. Core Tables

## 6.1 `characters`

Stores reusable AI influencer identities.

### Purpose
This is the main profile table for saved characters.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| slug | TEXT | Yes | Unique stable identifier |
| name | TEXT | Yes | Internal/project name |
| display_name | TEXT | No | Optional friendly name |
| description | TEXT | No | Notes about the character |
| status | TEXT | Yes | active / archived / draft |
| age_min | INTEGER | No | Lower age range |
| age_max | INTEGER | No | Upper age range |
| gender_presentation | TEXT | No | Visual presentation only |
| ethnicity_look | TEXT | No | Appearance category |
| skin_tone | TEXT | No | Descriptive, not normative |
| body_type | TEXT | No | Optional |
| face_shape | TEXT | No | Optional |
| eye_profile | TEXT | No | Color/shape notes |
| hair_profile | TEXT | No | Style/color notes |
| niche | TEXT | No | Fashion, travel, luxury, etc. |
| personality_tone | TEXT | No | Captions/content style support |
| aesthetic_style | TEXT | No | Editorial, luxury, casual, etc. |
| default_positive_prompt | TEXT | No | Baseline reusable prompt |
| default_negative_prompt | TEXT | No | Baseline negative prompt |
| default_model_id | INTEGER | No | FK to models |
| default_lora_id | INTEGER | No | FK to loras |
| default_width | INTEGER | No | Preferred generation width |
| default_height | INTEGER | No | Preferred generation height |
| default_steps | INTEGER | No | Default steps |
| default_cfg_scale | REAL | No | Default CFG |
| default_sampler | TEXT | No | Sampler name |
| default_seed_mode | TEXT | No | fixed / random / reuse-last |
| notes | TEXT | No | Internal remarks |
| created_at | DATETIME | Yes | Record creation |
| updated_at | DATETIME | Yes | Last update |
| archived_at | DATETIME | No | Soft delete/archive support |

### Constraints
- `slug` must be unique
- `status` allowed values:
  - draft
  - active
  - archived

---

## 6.2 `character_reference_images`

Stores face/body/style reference images linked to a character.

### Purpose
Reference images are used for identity locking and consistency.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| character_id | INTEGER | Yes | FK to characters |
| label | TEXT | No | Front face, side pose, best face, etc. |
| file_path | TEXT | Yes | Local absolute or managed relative path |
| thumbnail_path | TEXT | No | Optional thumbnail |
| image_type | TEXT | Yes | face / upper-body / full-body / style |
| is_primary | BOOLEAN | Yes | Whether it is the default reference |
| is_active | BOOLEAN | Yes | Usable in generation |
| quality_score | REAL | No | Manual or auto score |
| face_score | REAL | No | Optional face clarity score |
| pose_note | TEXT | No | Optional note |
| source_type | TEXT | No | uploaded / generated / imported |
| metadata_json | TEXT | No | Flexible metadata |
| created_at | DATETIME | Yes | Record creation |

### Index suggestions
- index on `character_id`
- index on `is_primary`

---

## 6.3 `character_tags`

Allows multiple tags for each character.

### Purpose
Useful for filtering, grouping, and future search.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| character_id | INTEGER | Yes | FK to characters |
| tag | TEXT | Yes | e.g. luxury, ethnic, travel |
| created_at | DATETIME | Yes | Record creation |

### Constraint
- unique combination of `(character_id, tag)`

---

## 6.4 `presets`

Stores reusable generation presets.

### Purpose
Used for pose presets, outfit presets, lighting presets, scene presets, camera presets, and combined templates.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| preset_type | TEXT | Yes | pose / outfit / scene / lighting / camera / style / combined |
| name | TEXT | Yes | Preset name |
| slug | TEXT | Yes | Unique slug |
| description | TEXT | No | Notes |
| positive_prompt_fragment | TEXT | No | Injected prompt text |
| negative_prompt_fragment | TEXT | No | Injected negative text |
| parameter_json | TEXT | No | Width, height, cfg, steps, strengths, etc. |
| tags_json | TEXT | No | Search/filter tags |
| is_system | BOOLEAN | Yes | Built-in or user-created |
| is_active | BOOLEAN | Yes | Usable in UI |
| created_at | DATETIME | Yes | Record creation |
| updated_at | DATETIME | Yes | Last update |

### Constraints
- `slug` unique

---

## 6.5 `character_presets`

Maps presets to characters.

### Purpose
Lets a character have preferred or default presets.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| character_id | INTEGER | Yes | FK to characters |
| preset_id | INTEGER | Yes | FK to presets |
| relation_type | TEXT | Yes | default / favorite / restricted / recommended |
| created_at | DATETIME | Yes | Record creation |

### Constraint
- unique combination of `(character_id, preset_id, relation_type)`

---

## 6.6 `workflows`

Stores generation workflow definitions.

### Purpose
Represents available AI workflows such as txt2img, img2img, face-lock, inpaint, or upscale.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| name | TEXT | Yes | Workflow name |
| slug | TEXT | Yes | Unique slug |
| workflow_type | TEXT | Yes | txt2img / img2img / inpaint / upscale / face-lock |
| engine | TEXT | Yes | comfyui / diffusers / custom |
| definition_path | TEXT | No | File path if external workflow file exists |
| definition_json | TEXT | No | Optional inline config |
| version | TEXT | No | Version string |
| description | TEXT | No | Notes |
| is_active | BOOLEAN | Yes | Available in UI |
| created_at | DATETIME | Yes | Record creation |
| updated_at | DATETIME | Yes | Last update |

### Constraint
- `slug` unique

---

## 6.7 `models`

Stores available base models/checkpoints.

### Purpose
Tracks local installed image generation models.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| name | TEXT | Yes | Human-readable model name |
| slug | TEXT | Yes | Unique slug |
| model_family | TEXT | Yes | SDXL / Flux / custom |
| file_path | TEXT | Yes | Local model path |
| file_size_mb | INTEGER | No | Useful for diagnostics |
| format | TEXT | No | safetensors / ckpt / diffusers |
| default_vae_path | TEXT | No | Optional VAE file |
| supports_img2img | BOOLEAN | Yes | Capability flag |
| supports_inpaint | BOOLEAN | Yes | Capability flag |
| supports_lora | BOOLEAN | Yes | Capability flag |
| notes | TEXT | No | Internal notes |
| is_active | BOOLEAN | Yes | Usable in app |
| created_at | DATETIME | Yes | Record creation |
| updated_at | DATETIME | Yes | Last update |

### Constraint
- `slug` unique

---

## 6.8 `loras`

Stores available LoRA adapters.

### Purpose
Tracks style or character LoRAs available for generation.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| model_id | INTEGER | No | FK to compatible base model |
| character_id | INTEGER | No | FK if tied to a character |
| name | TEXT | Yes | LoRA name |
| slug | TEXT | Yes | Unique slug |
| file_path | TEXT | Yes | Local path |
| strength_default | REAL | No | Default application strength |
| lora_type | TEXT | Yes | character / style / outfit / concept |
| version | TEXT | No | Version string |
| is_active | BOOLEAN | Yes | Available in app |
| metadata_json | TEXT | No | Optional config |
| created_at | DATETIME | Yes | Record creation |
| updated_at | DATETIME | Yes | Last update |

### Constraint
- `slug` unique

---

## 6.9 `generation_jobs`

Stores generation requests and job-level parameters.

### Purpose
One row represents one submitted generation job.

### Important distinction
A job may create **multiple output images**.
Therefore, outputs go into a separate table.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| job_uid | TEXT | Yes | External-safe unique identifier |
| character_id | INTEGER | No | FK to characters |
| workflow_id | INTEGER | Yes | FK to workflows |
| model_id | INTEGER | No | FK to models |
| lora_id | INTEGER | No | FK to loras |
| status | TEXT | Yes | queued / running / completed / failed / cancelled |
| source_image_path | TEXT | No | For img2img or inpaint |
| mask_image_path | TEXT | No | For inpaint |
| prompt_text | TEXT | Yes | Final prompt used |
| negative_prompt_text | TEXT | No | Final negative prompt |
| parameter_json | TEXT | No | Main runtime config |
| width | INTEGER | Yes | Output width |
| height | INTEGER | Yes | Output height |
| steps | INTEGER | No | Step count |
| cfg_scale | REAL | No | CFG |
| sampler | TEXT | No | Sampler name |
| seed | BIGINT | No | Main seed |
| batch_size | INTEGER | Yes | Number of images requested |
| reference_mode | TEXT | No | none / single / multi / face-lock |
| reference_strength | REAL | No | Weight of reference |
| queued_at | DATETIME | Yes | Time job created |
| started_at | DATETIME | No | Time processing started |
| completed_at | DATETIME | No | Time completed |
| failed_at | DATETIME | No | Time failed |
| cancelled_at | DATETIME | No | Time cancelled |
| error_message | TEXT | No | Last error if failed |
| created_by | TEXT | No | local-user or machine user |
| created_at | DATETIME | Yes | Record creation |
| updated_at | DATETIME | Yes | Last update |

### Constraints
- `job_uid` unique
- allowed `status` values:
  - queued
  - running
  - completed
  - failed
  - cancelled

### Index suggestions
- index on `status`
- index on `character_id`
- index on `queued_at`

---

## 6.10 `generation_outputs`

Stores each generated image belonging to a job.

### Purpose
Every final or intermediate usable image gets one row.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| job_id | INTEGER | Yes | FK to generation_jobs |
| character_id | INTEGER | No | FK to characters |
| output_index | INTEGER | Yes | 0-based or 1-based sequence |
| file_path | TEXT | Yes | Final output path |
| thumbnail_path | TEXT | No | Preview path |
| preview_path | TEXT | No | Medium preview path |
| width | INTEGER | No | Actual output width |
| height | INTEGER | No | Actual output height |
| seed_used | BIGINT | No | Final seed used |
| score | REAL | No | Overall manual/auto score |
| face_similarity_score | REAL | No | Optional |
| aesthetic_score | REAL | No | Optional |
| hand_quality_score | REAL | No | Optional |
| is_favorite | BOOLEAN | Yes | User-picked best image |
| is_archived | BOOLEAN | Yes | Hide from main gallery |
| prompt_snapshot | TEXT | No | For reproducibility |
| parameter_snapshot_json | TEXT | No | Snapshot of run parameters |
| metadata_json | TEXT | No | Flexible extra info |
| created_at | DATETIME | Yes | Record creation |

### Index suggestions
- index on `job_id`
- index on `character_id`
- index on `is_favorite`
- index on `created_at`

---

## 6.11 `job_events`

Tracks job progress history.

### Purpose
Useful for debugging, timeline view, and retry diagnostics.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| job_id | INTEGER | Yes | FK to generation_jobs |
| event_type | TEXT | Yes | queued / started / progress / completed / failed |
| event_message | TEXT | No | Human-readable message |
| event_payload_json | TEXT | No | Progress details |
| created_at | DATETIME | Yes | Event time |

### Index suggestion
- index on `job_id`

---

## 6.12 `exports`

Tracks exported images or bundles.

### Purpose
Allows history of exported files and export formats.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| export_uid | TEXT | Yes | Unique identifier |
| export_type | TEXT | Yes | single / batch / zip / contact-sheet |
| source_output_ids_json | TEXT | Yes | Referenced output IDs |
| destination_path | TEXT | Yes | Local export path |
| filename | TEXT | Yes | Final filename |
| include_metadata | BOOLEAN | Yes | Whether metadata copied |
| watermark_enabled | BOOLEAN | Yes | Whether export had watermark |
| export_preset | TEXT | No | Instagram portrait, square, story, etc. |
| created_at | DATETIME | Yes | Export time |

### Constraint
- `export_uid` unique

---

## 6.13 `app_settings`

Stores global local app settings.

### Purpose
Central location for machine-level and user-level configuration.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| setting_key | TEXT | Yes | Unique setting key |
| setting_value | TEXT | No | Serialized value |
| value_type | TEXT | Yes | string / int / float / bool / json |
| category | TEXT | No | performance / storage / UI / generation |
| description | TEXT | No | Human note |
| updated_at | DATETIME | Yes | Last update |

### Constraint
- `setting_key` unique

### Example keys
- `default_output_dir`
- `default_model_slug`
- `default_workflow_slug`
- `gpu_device`
- `vram_mode`
- `max_parallel_jobs`
- `thumbnail_quality`
- `auto_backup_enabled`

---

## 6.14 `audit_logs`

Stores important app and moderation actions.

### Purpose
Helps with troubleshooting and local safety tracking.

### Fields

| Column | Type | Required | Notes |
|---|---|---:|---|
| id | INTEGER / UUID | Yes | Primary key |
| log_type | TEXT | Yes | info / warning / error / safety |
| entity_type | TEXT | No | character / job / output / preset |
| entity_id | TEXT | No | Linked record id |
| action | TEXT | Yes | created / updated / deleted / blocked / failed |
| message | TEXT | No | Human-readable message |
| payload_json | TEXT | No | Extra structured data |
| created_at | DATETIME | Yes | Log time |

---

## 7. Optional Future Tables

## 7.1 `training_datasets`
For preparing LoRA datasets.

### Fields
- id
- character_id
- name
- source_folder_path
- processed_folder_path
- image_count
- caption_mode
- status
- created_at
- updated_at

---

## 7.2 `lora_training_jobs`
For local LoRA training workflows.

### Fields
- id
- dataset_id
- base_model_id
- output_lora_id
- status
- epochs
- learning_rate
- batch_size
- resolution
- started_at
- completed_at
- error_message
- created_at

---

## 7.3 `similarity_scores`
For future face consistency scoring history.

### Fields
- id
- output_id
- reference_image_id
- score_type
- score_value
- model_name
- created_at

---

## 8. SQLite DDL Example

This is a **practical starter version**, not the final production migration set.

```sql
CREATE TABLE characters (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    slug TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    display_name TEXT,
    description TEXT,
    status TEXT NOT NULL DEFAULT 'draft',
    age_min INTEGER,
    age_max INTEGER,
    gender_presentation TEXT,
    ethnicity_look TEXT,
    skin_tone TEXT,
    body_type TEXT,
    face_shape TEXT,
    eye_profile TEXT,
    hair_profile TEXT,
    niche TEXT,
    personality_tone TEXT,
    aesthetic_style TEXT,
    default_positive_prompt TEXT,
    default_negative_prompt TEXT,
    default_model_id INTEGER,
    default_lora_id INTEGER,
    default_width INTEGER,
    default_height INTEGER,
    default_steps INTEGER,
    default_cfg_scale REAL,
    default_sampler TEXT,
    default_seed_mode TEXT,
    notes TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    archived_at TEXT
);

CREATE TABLE character_reference_images (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    character_id INTEGER NOT NULL,
    label TEXT,
    file_path TEXT NOT NULL,
    thumbnail_path TEXT,
    image_type TEXT NOT NULL,
    is_primary INTEGER NOT NULL DEFAULT 0,
    is_active INTEGER NOT NULL DEFAULT 1,
    quality_score REAL,
    face_score REAL,
    pose_note TEXT,
    source_type TEXT,
    metadata_json TEXT,
    created_at TEXT NOT NULL,
    FOREIGN KEY (character_id) REFERENCES characters(id)
);

CREATE TABLE presets (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    preset_type TEXT NOT NULL,
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    description TEXT,
    positive_prompt_fragment TEXT,
    negative_prompt_fragment TEXT,
    parameter_json TEXT,
    tags_json TEXT,
    is_system INTEGER NOT NULL DEFAULT 0,
    is_active INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE TABLE workflows (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    workflow_type TEXT NOT NULL,
    engine TEXT NOT NULL,
    definition_path TEXT,
    definition_json TEXT,
    version TEXT,
    description TEXT,
    is_active INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE TABLE models (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    model_family TEXT NOT NULL,
    file_path TEXT NOT NULL,
    file_size_mb INTEGER,
    format TEXT,
    default_vae_path TEXT,
    supports_img2img INTEGER NOT NULL DEFAULT 1,
    supports_inpaint INTEGER NOT NULL DEFAULT 0,
    supports_lora INTEGER NOT NULL DEFAULT 1,
    notes TEXT,
    is_active INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE TABLE loras (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    model_id INTEGER,
    character_id INTEGER,
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    file_path TEXT NOT NULL,
    strength_default REAL,
    lora_type TEXT NOT NULL,
    version TEXT,
    is_active INTEGER NOT NULL DEFAULT 1,
    metadata_json TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (model_id) REFERENCES models(id),
    FOREIGN KEY (character_id) REFERENCES characters(id)
);

CREATE TABLE generation_jobs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    job_uid TEXT NOT NULL UNIQUE,
    character_id INTEGER,
    workflow_id INTEGER NOT NULL,
    model_id INTEGER,
    lora_id INTEGER,
    status TEXT NOT NULL,
    source_image_path TEXT,
    mask_image_path TEXT,
    prompt_text TEXT NOT NULL,
    negative_prompt_text TEXT,
    parameter_json TEXT,
    width INTEGER NOT NULL,
    height INTEGER NOT NULL,
    steps INTEGER,
    cfg_scale REAL,
    sampler TEXT,
    seed INTEGER,
    batch_size INTEGER NOT NULL,
    reference_mode TEXT,
    reference_strength REAL,
    queued_at TEXT NOT NULL,
    started_at TEXT,
    completed_at TEXT,
    failed_at TEXT,
    cancelled_at TEXT,
    error_message TEXT,
    created_by TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (character_id) REFERENCES characters(id),
    FOREIGN KEY (workflow_id) REFERENCES workflows(id),
    FOREIGN KEY (model_id) REFERENCES models(id),
    FOREIGN KEY (lora_id) REFERENCES loras(id)
);

CREATE TABLE generation_outputs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    job_id INTEGER NOT NULL,
    character_id INTEGER,
    output_index INTEGER NOT NULL,
    file_path TEXT NOT NULL,
    thumbnail_path TEXT,
    preview_path TEXT,
    width INTEGER,
    height INTEGER,
    seed_used INTEGER,
    score REAL,
    face_similarity_score REAL,
    aesthetic_score REAL,
    hand_quality_score REAL,
    is_favorite INTEGER NOT NULL DEFAULT 0,
    is_archived INTEGER NOT NULL DEFAULT 0,
    prompt_snapshot TEXT,
    parameter_snapshot_json TEXT,
    metadata_json TEXT,
    created_at TEXT NOT NULL,
    FOREIGN KEY (job_id) REFERENCES generation_jobs(id),
    FOREIGN KEY (character_id) REFERENCES characters(id)
);
```

---

## 9. Recommended Indexes

For v1, create these indexes early:

```sql
CREATE INDEX idx_character_reference_images_character_id
ON character_reference_images(character_id);

CREATE INDEX idx_generation_jobs_status
ON generation_jobs(status);

CREATE INDEX idx_generation_jobs_character_id
ON generation_jobs(character_id);

CREATE INDEX idx_generation_jobs_queued_at
ON generation_jobs(queued_at);

CREATE INDEX idx_generation_outputs_job_id
ON generation_outputs(job_id);

CREATE INDEX idx_generation_outputs_character_id
ON generation_outputs(character_id);

CREATE INDEX idx_generation_outputs_is_favorite
ON generation_outputs(is_favorite);

CREATE INDEX idx_generation_outputs_created_at
ON generation_outputs(created_at);
```

---

## 10. File Storage Mapping Guidance

The database should store **file paths only**, not image binaries.

### Suggested path conventions
- character reference:
  - `data/characters/character_001/references/front-face-01.png`
- generated output:
  - `data/outputs/raw/job_20260411_001/output_01.png`
- thumbnails:
  - `data/outputs/thumbnails/job_20260411_001/output_01_thumb.webp`
- exports:
  - `data/outputs/exports/instagram-batch-001.zip`

### Why
- faster DB
- easier file management
- easier backups
- easier disk cleanup
- better portability

---

## 11. Metadata Strategy

Use structured columns for the most important fields.
Use JSON text only for flexible or evolving metadata.

### Good candidates for dedicated columns
- status
- dimensions
- prompt text
- seed
- score
- file path
- created timestamps

### Good candidates for JSON
- optional workflow-specific settings
- advanced inference flags
- extra scoring details
- plugin-specific outputs

---

## 12. Backup Strategy

For local use, plan database backups carefully.

### Recommended
- daily copy of `app.sqlite`
- periodic backup of:
  - `data/characters/`
  - `data/outputs/`
  - `data/models/`
  - `data/workflows/`

### Minimum backup set
- DB file
- character references
- generated outputs
- custom presets
- trained LoRAs

---

## 13. Migration Notes

When moving from SQLite to PostgreSQL later:

- replace SQLite autoincrement with proper PK strategy
- optionally move from integer ids to UUIDs
- convert JSON text fields to JSONB
- keep path-based storage model
- preserve slugs and job_uids as stable cross-system identifiers

---

## 14. Recommended v1 Implementation Order

Build tables in this order:

1. `characters`
2. `character_reference_images`
3. `presets`
4. `workflows`
5. `models`
6. `loras`
7. `generation_jobs`
8. `generation_outputs`
9. `job_events`
10. `exports`
11. `app_settings`
12. `audit_logs`

This order makes development easier.

---

## 15. Final Recommendation

For v1 local software, keep the schema focused and stable.

### Must-have tables for first implementation
- `characters`
- `character_reference_images`
- `presets`
- `workflows`
- `models`
- `generation_jobs`
- `generation_outputs`
- `app_settings`

### Add next
- `loras`
- `job_events`
- `exports`
- `audit_logs`

### Add later
- training and scoring tables

This gives you a schema that is:
- practical
- scalable enough for local use
- easy to develop against
- ready for future desktop or cloud expansion

---

## 16. Suggested Next Documents

After this file, the next most useful documents are:

1. `desktop-ui-screen-list.md`
2. `generation-workflow-spec.md`
3. `api-spec-v1.md`
4. `sqlite-models-and-migrations-guide.md`
