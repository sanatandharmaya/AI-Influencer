# AI Influencer Model Generator — Desktop UI Screen List v1

## 1. Purpose

This document defines the **desktop/local UI screen list** for the AI Influencer Model Generator.

The goal is to convert the local-first architecture and database design into a practical product interface that can be built step by step.

This screen list is designed for:

- local single-user use
- studio/internal team use
- desktop app or local web app
- React + Electron / Tauri / local browser UI
- MVP first, then advanced expansion

---

## 2. Product Navigation Overview

The product should be organized into a clear left-side primary navigation.

## Primary navigation
- Dashboard
- Characters
- Presets
- Generation Studio
- Jobs
- Gallery
- Exports
- Models & LoRAs
- Settings

## Secondary/utility navigation
- Notifications / system status
- Storage usage
- GPU status
- Help
- About
- Logs

---

## 3. UI Structure Pattern

A consistent UI pattern is recommended across the application.

## Standard screen layout
- Left sidebar: main navigation
- Top bar:
  - current page title
  - search when relevant
  - quick actions
  - GPU / queue status
- Main content area:
  - page content
- Right side drawer or modal:
  - details
  - edit forms
  - metadata
  - advanced settings

## Core UI behavior
- most create/edit actions open in drawer or modal
- destructive actions require confirmation
- long-running tasks show queue status
- every generation-related screen should show:
  - active model
  - active workflow
  - GPU status
  - running jobs count

---

## 4. Screen List Summary

### Main screens
1. Dashboard
2. Character List
3. Character Create/Edit
4. Character Detail
5. Preset Library
6. Preset Create/Edit
7. Generation Studio
8. Generation Job Queue
9. Job Detail
10. Gallery
11. Image Detail / Review
12. Export Center
13. Models & LoRAs
14. Workflow Manager
15. Settings
16. Logs / Diagnostics

### Optional future screens
17. LoRA Training Center
18. Content Pack Builder
19. Batch Automation Center
20. Safety Review Center

---

## 5. Screen-by-Screen Specification

## 5.1 Dashboard

### Purpose
Provide a quick overview of the local app state and recent creative activity.

### Main goals
- show recent generations
- show recent characters
- show queue status
- show storage and GPU health
- provide shortcuts into workflow

### Main sections
- welcome / quick start panel
- recent characters
- recent generations
- running jobs widget
- favorite outputs
- storage usage
- installed models summary
- quick actions

### Widgets
#### A. Quick actions
- New Character
- Open Generation Studio
- Resume Last Project
- Import References
- Open Gallery

#### B. Recent characters
Card list:
- thumbnail
- name
- niche/style
- last used date
- quick open button

#### C. Recent outputs
Grid:
- last generated images
- click opens detail

#### D. Job status
Small panel:
- queued count
- running count
- failed count
- completed today

#### E. System status
- GPU detected
- current model loaded
- storage used
- cache size
- output folder path

### Main actions
- open character
- continue last generation
- open failed job
- clear temp cache
- jump to settings

---

## 5.2 Character List Screen

### Purpose
View and manage all saved influencer characters.

### Layout
- top bar with search
- filters row
- main grid/list view
- right-side quick preview panel optional

### Filters
- status
- niche
- aesthetic
- recent usage
- has references
- has LoRA
- favorite

### Columns or card fields
- avatar/thumbnail
- name
- display name
- niche
- style
- number of references
- default model
- last generated date
- status

### Actions
- create character
- edit character
- archive character
- duplicate character
- open detail
- open in generation studio

### Empty state
- illustration or placeholder
- button: Create First Character

---

## 5.3 Character Create/Edit Screen

### Purpose
Create or update a reusable character profile.

### Form sections

#### Section A: Basic identity
- character name
- display name
- slug
- description
- status

#### Section B: Visual profile
- age range
- gender presentation
- ethnicity/look
- skin tone
- face shape
- eye profile
- hair profile
- body type

#### Section C: Creative profile
- niche
- personality tone
- aesthetic style
- style notes
- content boundaries

#### Section D: Generation defaults
- default model
- default LoRA
- default workflow
- default width
- default height
- default steps
- default CFG
- default sampler
- default seed mode

#### Section E: Prompt defaults
- default positive prompt
- default negative prompt

#### Section F: Notes
- internal notes
- project notes

### Side panel or bottom section
- reference images uploader
- quick preset assignments
- favorite presets selector

### Actions
- save draft
- save and open detail
- save and open generation studio
- cancel
- delete/archive character

---

## 5.4 Character Detail Screen

### Purpose
Single character workspace and overview page.

### Main sections
- character header
- character summary card
- reference image gallery
- assigned presets
- recent jobs
- favorite outputs
- settings summary
- notes

### Header content
- character thumbnail
- name
- display name
- status
- tags
- quick actions

### Quick actions
- Edit Character
- Generate Images
- Upload Reference
- Assign Preset
- Duplicate Character
- Archive

### Reference image section
- grid of reference images
- mark primary
- activate/deactivate image
- delete image
- add label
- see quality score

### Recent jobs section
Table:
- job id
- date
- workflow
- status
- output count

### Favorite outputs
- top picked images for this character

---

## 5.5 Preset Library Screen

### Purpose
Manage reusable generation presets.

### Preset categories
- pose
- outfit
- scene
- lighting
- camera
- style
- combined preset

### Layout
- category tabs
- search
- filter chips
- preset list/grid
- preview drawer

### Preset card fields
- preset name
- preset type
- short description
- tags
- built-in or custom
- active/inactive

### Actions
- create preset
- edit preset
- duplicate preset
- delete/deactivate preset
- assign to character
- preview prompt fragment

---

## 5.6 Preset Create/Edit Screen

### Purpose
Create prompt and parameter presets.

### Form sections
- preset type
- name
- slug
- description
- positive prompt fragment
- negative prompt fragment
- tags
- parameter JSON or advanced options
- active toggle
- system/custom marker if admin mode exists

### Optional parameter controls
- width
- height
- steps
- CFG
- sampler
- style strength
- reference strength

### Actions
- save preset
- test in generation studio
- duplicate
- cancel

---

## 5.7 Generation Studio Screen

### Purpose
Main creative workspace for producing influencer images.

### This is the most important screen in the product.

### Layout recommendation
Three-column layout works well.

#### Left panel: Inputs
- character selector
- workflow selector
- model selector
- LoRA selector
- mode selector

#### Center panel: Prompt and parameters
- positive prompt
- negative prompt
- prompt helpers
- preset chips
- generation settings
- submit button

#### Right panel: Live preview / history / selected references
- selected references
- last outputs
- active queue summary
- parameter snapshot

### Core fields
#### Character and model
- character selector
- default autofill
- model selector
- LoRA selector
- workflow selector

#### Scene controls
- pose preset
- outfit preset
- background/scene preset
- lighting preset
- camera preset
- expression preset

#### Prompt controls
- positive prompt
- negative prompt
- prompt preview
- randomize variation
- lock identity traits

#### Generation settings
- width
- height
- aspect ratio preset
- steps
- CFG
- sampler
- seed
- batch size
- reference strength
- face lock strength
- upscale after generate toggle

#### Reference panel
- selected character references
- upload temporary reference
- choose primary reference
- enable multi-reference mode

### Modes
- text-to-image
- image-to-image
- inpaint
- same face / new outfit
- same face / new location
- same face / new pose
- variation mode

### Main actions
- generate
- save as preset
- save parameter set
- reset fields
- open queue
- open latest results

---

## 5.8 Generation Job Queue Screen

### Purpose
Track long-running and completed jobs.

### Layout
- status summary cards on top
- jobs table below
- filter bar
- quick detail drawer

### Filters
- status
- character
- workflow
- model
- date range
- failed only
- favorites only

### Table columns
- job uid
- character
- workflow
- model
- status
- batch size
- started at
- completed at
- duration
- output count

### Row actions
- open detail
- retry job
- cancel job
- open outputs
- duplicate settings into generation studio

---

## 5.9 Job Detail Screen

### Purpose
See everything about a single generation run.

### Sections
- job summary
- prompt snapshot
- parameter snapshot
- event timeline
- outputs grid
- error/debug panel
- performance stats

### Job summary fields
- job uid
- status
- character
- workflow
- model
- LoRA
- resolution
- batch size
- seed
- start/end time
- duration

### Actions
- retry same job
- clone settings into studio
- export outputs
- mark outputs favorite
- inspect raw metadata

---

## 5.10 Gallery Screen

### Purpose
Central visual library of generated outputs.

### Layout
- filter toolbar
- image grid
- sort options
- bulk action bar

### Filters
- character
- model
- workflow
- date
- favorite
- archived
- export status
- score range

### Sort options
- newest
- oldest
- highest score
- favorites first
- by character

### Grid card elements
- thumbnail
- character name
- created date
- favorite icon
- status badge
- score if available

### Bulk actions
- favorite selected
- archive selected
- export selected
- delete selected
- tag selected

---

## 5.11 Image Detail / Review Screen

### Purpose
Review a single image deeply.

### Layout
- large preview
- side metadata panel
- footer actions

### Main sections
#### Preview area
- full-size image
- zoom
- pan
- compare mode if alternate exists

#### Metadata panel
- character
- job
- workflow
- model
- LoRA
- prompt
- negative prompt
- seed
- dimensions
- score
- face similarity score
- file path

#### Review controls
- favorite toggle
- archive toggle
- add note
- rate manually
- tag image
- mark best face
- mark reusable reference

### Actions
- open source job
- export image
- regenerate with same settings
- send settings to generation studio
- create preset from this image
- use as reference image

---

## 5.12 Export Center Screen

### Purpose
Manage final delivery-ready image exports.

### Sections
- export presets
- recent exports
- export queue/history
- storage paths

### Export preset options
- Instagram portrait
- Instagram square
- Story
- reel cover
- contact sheet
- zip bundle
- metadata included toggle
- watermark toggle

### Recent exports table
- export id
- type
- source count
- destination
- created time

### Actions
- export selected images
- open export folder
- repeat export preset
- remove export history entry

---

## 5.13 Models & LoRAs Screen

### Purpose
Manage available local models, LoRAs, and compatibility.

### Tabs
- Base Models
- LoRAs
- VAEs
- ControlNet / adapters
- Compatibility

### Base models list columns
- name
- family
- path
- size
- supports img2img
- supports inpaint
- active

### LoRA list columns
- name
- type
- linked character
- linked model
- default strength
- active

### Actions
- register model
- edit metadata
- deactivate model
- validate file path
- assign default to character

---

## 5.14 Workflow Manager Screen

### Purpose
Manage available local generation workflows.

### Layout
- workflows table
- details panel
- version and path info
- test button

### Fields
- workflow name
- slug
- type
- engine
- version
- file path / JSON config
- active

### Actions
- add workflow
- edit workflow
- deactivate workflow
- open definition path
- validate workflow
- duplicate workflow

---

## 5.15 Settings Screen

### Purpose
Configure the local app.

### Tabs
- General
- Storage
- Generation Defaults
- Performance
- UI
- Backup
- Advanced

### General tab
- app theme
- app language
- startup page
- date/time format

### Storage tab
- database path
- output path
- temp path
- model path
- workflow path
- cache size
- clear cache action

### Generation Defaults tab
- default model
- default workflow
- default resolution
- default batch size
- default upscaler
- default export preset

### Performance tab
- GPU device
- VRAM mode
- max parallel jobs
- thumbnail generation toggle
- live preview toggle

### Backup tab
- enable auto backup
- backup frequency
- backup destination
- include outputs toggle
- include models toggle

### Advanced tab
- raw config editor
- diagnostics
- reindex metadata
- rebuild thumbnails
- repair DB references

---

## 5.16 Logs / Diagnostics Screen

### Purpose
Help debug local issues and system problems.

### Sections
- app logs
- generation logs
- error logs
- model load diagnostics
- storage diagnostics
- queue diagnostics

### Features
- filter by severity
- search logs
- copy log entry
- export logs
- open related entity
- run quick diagnostics

### Quick diagnostics buttons
- check GPU
- validate model paths
- validate workflow definitions
- check missing output files
- verify DB integrity

---

## 6. Modal and Drawer Inventory

These should be reusable UI components.

### Common modals
- Create Character
- Edit Character
- Upload Reference Images
- Create Preset
- Confirm Delete
- Confirm Archive
- Export Options
- Assign Preset to Character
- Register Model
- Register LoRA
- Add Workflow
- Error Details

### Common drawers
- Quick Character Preview
- Quick Job Preview
- Image Metadata
- Preset Preview
- System Status
- GPU Status

---

## 7. MVP Screen Priority

For the first working version, build screens in this order:

### Phase 1
1. Character List
2. Character Create/Edit
3. Character Detail
4. Generation Studio
5. Generation Job Queue
6. Gallery
7. Image Detail
8. Settings

### Phase 2
9. Dashboard
10. Preset Library
11. Preset Create/Edit
12. Export Center
13. Models & LoRAs
14. Workflow Manager

### Phase 3
15. Logs / Diagnostics
16. Training and automation screens

---

## 8. Recommended Navigation Flow

A practical daily user flow should look like this:

1. Open Dashboard
2. Open a Character
3. Review references
4. Jump to Generation Studio
5. Submit generation job
6. Watch Queue
7. Review results in Gallery
8. Open Image Detail
9. Export selected results

This should feel like the main creative loop.

---

## 9. State and UX Recommendations

### Important UX rules
- preserve unsaved studio inputs when navigating
- show warnings before destructive actions
- display job progress clearly
- allow one-click “reuse these settings”
- allow easy jump from output -> source job -> character
- keep prompt fields readable and easy to copy
- support keyboard shortcuts for frequent actions

### Useful keyboard shortcuts
- `Ctrl/Cmd + N` = new character
- `Ctrl/Cmd + G` = open generation studio
- `Ctrl/Cmd + S` = save current form or draft
- `Ctrl/Cmd + E` = export selected
- `Ctrl/Cmd + F` = search on current screen

---

## 10. Suggested Reusable Components

To keep development clean, create these reusable UI components:

- CharacterCard
- CharacterHeader
- ReferenceImageGrid
- PresetCard
- PromptEditor
- ParameterPanel
- WorkflowSelector
- ModelSelector
- JobStatusBadge
- JobTable
- OutputImageCard
- ExportPresetCard
- MetadataPanel
- ConfirmActionModal
- SystemStatusWidget
- GPUStatusBadge

---

## 11. Future Screens

These are not required for the first product, but fit well later.

## 11.1 LoRA Training Center
- dataset prep
- training queue
- training config
- training history
- compare versions

## 11.2 Content Pack Builder
- generate themed image packs
- create Instagram week bundles
- style templates

## 11.3 Batch Automation Center
- generate 20 looks in one run
- queue preset bundles
- recurring generation recipes

## 11.4 Safety Review Center
- flagged prompts
- banned words
- blocked operations
- content audit

---

## 12. Final Recommendation

The most important UI screen by far is:

**Generation Studio**

The second most important are:
- Character Detail
- Job Queue
- Gallery
- Image Detail

If these five screens are designed well, the product becomes very usable even before all advanced features are built.

For the first local version, keep the interface:

- simple
- fast
- visual
- workflow-oriented
- optimized for repeat generation with the same character

---

## 13. Suggested Next Documents

After this screen list, the next best file is:

1. `generation-workflow-spec.md`
2. `api-spec-v1.md`
3. `sqlite-models-and-migrations-guide.md`
4. `mvp-development-plan-local.md`
