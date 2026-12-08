# Mouse Behavior Annotation Tool

Local-first, containerised video annotation platform for quantifying clinically relevant behavioural patterns in mice, with structured dataset export for downstream analysis and machine learning.

This repository accompanies:

> Hossenbaccus L\*, Taylor WP\*, Teimouri Nezhad S, Taylor JM, Dunberry S, Haird C, Liaghat A, Hopkins SE, Jeyanathan V, Rudolf T, Paz AJ, Botting H, Steacy LM, Chouiali F, Walker T, Sanz J, Garvey S, Martin JG, Schinköthe J, Ellis AK, Kaufmann E. **Development and translational validation of a novel mouse model for cat allergic rhinitis.** *Journal of Allergy and Clinical Immunology*, 2026.

The official archival copy of this repository is maintained by Dr. Joaquin Sanz (University of Zaragoza) at [github.com/JSanzR/mouse-behaviour-analysis-tools](https://github.com/JSanzR/mouse-behaviour-analysis-tools).

## Overview

This tool was developed to support behavioural quantification of nasal rubbing events in mice exposed to inhaled allergens. The platform accelerates manual behavioural annotation while producing structured, reusable datasets suitable for downstream statistical analysis and future machine learning model development.

The system is designed for reproducibility, accessibility, and extensibility. It runs entirely locally using Docker containers, requires no Python installation on the host system, and provides a browser-based interface for efficient annotation.

Primary objectives:

1. Accelerate manual annotation of clinically relevant behaviour
2. Generate structured, mouse-level datasets suitable for future automated behavioural classification

## Scientific Context

Manual behavioural annotation of laboratory mice from continuous video recordings is time-consuming and prone to inefficiencies due to:

* large video file sizes
* multi-animal recordings requiring sequential review per mouse
* web playback latency
* lack of structured export formats linking annotations to experimental metadata

This tool addresses these challenges by:

* isolating mouse-specific video regions via fixed ROI cropping
* generating web-optimised proxy media
* embedding experimental metadata (mouse IDs, treatment groups) at task import
* exporting analysis-ready CSV datasets with mouse-resolved behavioural events

Importantly, this tool does **not** perform automated behavioural classification. It supports efficient manual annotation and dataset generation for downstream modelling.

## System Architecture

The platform uses a two-service architecture orchestrated via Docker Compose.

| Service | Port | Description |
|---|---|---|
| **Processor** | 8501 | Streamlit dashboard for ingestion, preprocessing, and export |
| **Label Studio** | 8080 | Annotation interface (heartexlabs/label-studio v1.12.1) |

### 1. Processor service

Custom web dashboard responsible for:

* video ingestion and metadata registration
* metadata parsing via filename conventions and `mouse_map.csv` lookup
* ROI definition and cropping
* proxy media generation
* optional motion pre-scan to flag active video segments (frame-to-frame pixel change)
* Label Studio project creation and task import via REST API
* annotation export and CSV dataset formatting

Technology stack:

* Python 3.9 (Docker base image `python:3.9-slim`)
* Streamlit 1.29.0
* FFmpeg, installed as the Debian system package shipped with the base image

### 2. Annotation service

[Label Studio](https://labelstud.io/) 1.12.1 provides the annotation interface. The processor communicates with Label Studio via REST API.

Key API functions:

* create/update project with XML label configuration
* import video tasks with embedded metadata
* create local file storage connections
* retrieve annotation results via snapshot export

Authentication: the API token is auto-retrieved from the Label Studio SQLite database (see `src/utils/label_studio.py`), with fallback to username/password session login via CSRF.

## Data Storage Model

**Philosophy: Local Compute, Local Truth.** A shared `workspace/` directory serves as the primary data layer. The filesystem acts as the database; no SQL/NoSQL setup is required.

```
workspace/
  raw/                        # Input videos (the "Inbox")
    {video_name}/             # Per-video artifact folder (created at registration)
      {video_name}.json       # Metadata sidecar
      {video_name}_proxy.mp4  # Web-optimised video proxy
      {video_name}_audio.mp3  # Audio proxy for waveform rendering
  processed/                  # Per-mouse cropped video clips + JSON sidecars
  outputs/                    # Exported CSV datasets
  mouse_map.csv               # Group/treatment/mouse-ID lookup table
```

This structure ensures reproducibility and transparent dataset generation.

## Metadata System

Each registered video has a JSON sidecar created during ingestion:

```json
{
  "group": "Group 5",
  "treatment": "Control",
  "date": "Dec2",
  "mouse_ids": ["213696", "212754", "212274", "213665"],
  "original_file": "Control_Dec2-024.M4V",
  "full_path": "/workspace/raw/Control_Dec2-024.M4V"
}
```

Metadata is embedded into Label Studio tasks at import and preserved through the export pipeline.

### Mouse map

A CSV file (`workspace/mouse_map.csv`) defines group-to-mouse mappings:

```csv
Group,Treatment,Cage1,Cage2,Cage3,Cage4
Group 1,Saline-3,212753,211673,213656,214286
Group 2,Fel d 1-6,213695,211674,213657,213106
```

### Metadata linkage hierarchy

1. **Filename parsing** — treatment and date extracted from the naming convention (e.g., `Control_Dec2-024.M4V`)
2. **`mouse_map.csv` lookup** — treatment matched to group, resolving all 4 mouse IDs
3. **Folder structure fallback** — group name matched against parent directory names

## Region-of-Interest Cropping

Because animals occupy fixed cage positions, object detection is unnecessary. Instead, a "draw once, crop all" approach is used.

Workflow:

1. User defines 4 ROIs on the first frame via an interactive canvas (`streamlit-drawable-canvas`)
2. Processor applies ROI coordinates to the entire video
3. Per-mouse video clips are generated using FFmpeg, with the four crops processed in parallel via `concurrent.futures.ThreadPoolExecutor`

Benefits:

* deterministic cropping
* reduced computational complexity
* no object tracking errors
* reusable training clips for future ML work

Equivalent FFmpeg cropping command:

```bash
ffmpeg -i input.mp4 \
  -filter_complex "crop=w:h:x:y" \
  -c:v libx264 -c:a aac -preset veryfast -crf 23 \
  output.mp4
```

## Proxy Media Generation

Large video files slow browser playback and annotation. To improve performance, lightweight proxy media are generated.

**Video proxy**

* Resolution: 720p
* Codec: H.264 (libx264), CRF 26, audio stripped
* Command: `ffmpeg -y -i input -vf scale=-2:720 -c:v libx264 -crf 26 -preset veryfast -an -movflags +faststart output.mp4`

**Audio proxy**

* Format: MP3, mono, 44100 Hz, 64 kbit/s
* Command: `ffmpeg -y -i input -vn -ac 1 -ar 44100 -b:a 64k output.mp3`
* If the source has no audio track, a silent track of matching duration is generated instead.

Purpose:

* waveform rendering
* synchronised playback

Proxy generation improves responsiveness and annotation throughput.

## Annotation Modes

Two annotation modes are supported via separate Label Studio projects.

**Multi-mouse mode (primary workflow)**

Annotates the full cage view. The researcher labels all 4 mice in a single pass using positional labels: `Rubbing (M1)`, `Rubbing (M2)`, `Rubbing (M3)`, `Rubbing (M4)`. This reduces annotation time from 4× to 1× video duration.

Advantages:

* faster annotation
* preserves spatial context

**Single-mouse mode**

Annotates cropped mouse-specific clips.

Advantages:

* simplified annotation
* ideal for dataset construction

Both modes export mouse-resolved behavioural events. See [`docs/labelling_guide.md`](docs/labelling_guide.md) for detailed annotation instructions including hotkeys and interface tips.

## Export Pipeline

Annotations are exported as structured tabular data (CSV). Positional labels (`M1`–`M4`) are mapped back to specific mouse IDs from the registered metadata.

Export columns:

```
MouseID, Label_Name, Group, Date, Treatment, Behavior,
Rub_Start_Time, Rub_End_Time, Duration_Seconds,
Video_File, Annotator_ID, Task_ID, Status
```

Example export:

```csv
MouseID,Label_Name,Group,Date,Treatment,Behavior,Rub_Start_Time,Rub_End_Time,Duration_Seconds,Video_File,Annotator_ID,Task_ID,Status
213696,Mouse 1,Group 5,Dec2,Control,Rubbing,42.21,196.98,154.77,Control_Dec2-024_proxy.mp4,1,7,Submitted
212754,Mouse 2,Group 5,Dec2,Control,Rubbing,401.99,600.98,198.99,Control_Dec2-024_proxy.mp4,1,7,Submitted
```

## Dataset Generation

The system produces reusable structured datasets. Output includes:

* per-mouse behavioural annotations
* aligned metadata
* reusable cropped video clips

This enables downstream machine learning development. Future extensions:

* automated classification
* behaviour prediction
* dataset expansion

## Installation

### Prerequisites

* [Docker Desktop](https://www.docker.com/products/docker-desktop) installed and running.

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/Jackmactaylor/mouse-behaviour-analysis-tools.git
   cd mouse-behaviour-analysis-tools
   ```

2. Start the environment:
   ```bash
   docker compose up -d
   ```

3. Access the tools:
   - **Processor Dashboard:** [http://localhost:8501](http://localhost:8501)
   - **Label Studio:** [http://localhost:8080](http://localhost:8080)

Default Label Studio credentials: `user@example.com` / `password123` (configurable in `docker-compose.yml`).

## Workflow Guide

### 1. Ingestion (registration)

1. Copy your raw video files into `workspace/raw/`.
2. Open the **Processor Dashboard** ([http://localhost:8501](http://localhost:8501)).
3. Go to the **Ingestion** page.
4. Select a video, verify the auto-parsed metadata (Mouse IDs, Treatment, Date), and click **Save Metadata & Register**.
5. A JSON sidecar is created, making the video available for labelling or cropping.

### 2. Labelling (multi-mouse) — primary workflow

1. Go to the **Labelling Queue** page → **Raw Videos (Multi-Mouse)** tab.
2. Select registered videos. Enable proxy generation (recommended for faster playback).
3. Click **Upload Raw Videos to Label Studio**.
4. Open Label Studio and label all 4 mice using positional labels (e.g., `Rubbing (M1)`).

### 3. Optional: ROI cropping (single-mouse)

1. Go to the **ROI Processing** page.
2. Select a registered video and draw 4 ROI boxes on the first frame.
3. Click **Crop & Process** (4 clips generated in parallel).
4. Go to **Labelling Queue** → **Processed Clips** tab to upload individual clips.

### 4. Export results

1. Go to the **Data Export** page.
2. Select the Label Studio project.
3. Click **Export Data**.
4. A CSV is saved to `workspace/outputs/`, ready for statistical analysis.

## Remote Access (Tailscale)

To access the pipeline from another computer, use [Tailscale](https://tailscale.com/) for a secure, zero-config VPN.

1. Install Tailscale on both the host machine and the client machine.
2. Get the Tailscale IP of the host (e.g., `100.x.y.z`).
3. Edit `docker-compose.yml`:
   - Update `CSRF_TRUSTED_ORIGINS` in the `label-studio` service:
     ```yaml
     - CSRF_TRUSTED_ORIGINS=http://localhost:8080 http://100.x.y.z:8080
     ```
   - Update `LABEL_STUDIO_PUBLIC_URL` in the `processor` service:
     ```yaml
     - LABEL_STUDIO_PUBLIC_URL=http://100.x.y.z:8080
     ```
4. Restart: `docker compose up -d`
5. Access via `http://100.x.y.z:8501` (Dashboard) and `http://100.x.y.z:8080` (Label Studio).

## Reproducibility

The system ensures reproducibility via:

* containerised deployment
* version-controlled configuration
* structured data storage
* deterministic preprocessing pipeline

## Repository Contents

```
src/                    # Python application code
  app.py                #   Streamlit dashboard (5 pages)
  setup_workspace.py    #   Workspace directory initializer
  components/           #   UI components (ROI selector, Label Studio XML configs)
  utils/                #   Core logic (video processing, metadata, Label Studio API, export)
docker/                 # Dockerfile and container configuration
  processor/
    Dockerfile
    requirements.txt
docs/                   # Labelling guide
tests/                  # Validation and debugging scripts
workspace/              # Data layer (raw videos, processed clips, exports; not tracked in git)
docker-compose.yml      # Service orchestration
CITATION.cff            # Citation metadata
LICENSE                 # MIT License
README.md               # This file
```

## Version Information

| Component | Version |
|---|---|
| Python | 3.9 |
| Docker base image | python:3.9-slim |
| Label Studio | 1.12.1 |
| Streamlit | 1.29.0 |
| ffmpeg-python | 0.2.0 |
| pandas | 2.1.4 |
| FFmpeg | Debian system package from the base image |

## Intended Use

This tool is designed for:

* behavioural neuroscience
* immunology studies
* allergy and infection models
* translational animal research

## Citation

If used in research, please cite:

Hossenbaccus L\*, Taylor WP\*, Teimouri Nezhad S, Taylor JM, Dunberry S, Haird C, Liaghat A, Hopkins SE, Jeyanathan V, Rudolf T, Paz AJ, Botting H, Steacy LM, Chouiali F, Walker T, Sanz J, Garvey S, Martin JG, Schinköthe J, Ellis AK, Kaufmann E. Development and translational validation of a novel mouse model for cat allergic rhinitis. *Journal of Allergy and Clinical Immunology*, 2026.

Machine-readable citation metadata is provided in [`CITATION.cff`](CITATION.cff), which also powers GitHub's "Cite this repository" button.

### Development and translational validation of a novel mouse model for cat allergic rhinitis

Lubnaa Hossenbaccus, PhD<sup>1,2\*</sup>, Wil P. Taylor, BHSc<sup>3\*</sup>, Sara Teimouri Nezhad, MSc<sup>3,4</sup>, Jack M. Taylor, BCmpH<sup>5</sup>, Savannah Dunberry, BSc<sup>4,6</sup>, Cortney Haird, MLT<sup>1,2</sup>, Andisheh Liaghat, MSc<sup>3</sup>, Sarah E. Hopkins, BSc<sup>3</sup>, Vidthiya Jeyanathan, MSc<sup>3</sup>, Tyson Rudolf, BHSc<sup>3</sup>, Adrian J. Paz, DCS<sup>7</sup>, Hannah Botting<sup>2</sup>, Lisa M. Steacy, BSc<sup>2</sup>, Fazila Chouiali, MSc<sup>7</sup>, Terry Walker, BA<sup>2</sup>, Joaquin Sanz, PhD<sup>8,9</sup>, Sarah Garvey, RPN<sup>2</sup>, James G. Martin, MD, DSc<sup>4,6</sup>, Jan Schinköthe, DVM, PhD<sup>10</sup>, Anne K. Ellis, MD, MSc<sup>1,2,3,#</sup>, Eva Kaufmann, DVM, PhD<sup>3,4,6,11,#</sup>

\* These authors contributed equally.

\# Corresponding authors: eva.kaufmann@mcgill.ca (mouse model) and anne.ellis@kingstonhsc.ca (clinical study)

Mailing address: Dr. Eva Kaufmann, RI-MUHC, Rm EM3.2218, 1001 Blvd Decarie, Montreal, QC, H4A 3J1, Canada

**Affiliations**

1. Department of Medicine, Queen’s University, Kingston, ON, Canada
2. Allergy Research Unit, Kingston Health Sciences Centre, Kingston, ON, Canada
3. Department of Biomedical and Molecular Sciences, Queen’s University, Kingston, ON, Canada
4. Meakins-Christie Laboratories, Research Institute of the McGill University Health Centre, Montreal, QC, Canada
5. School of Computing, Queen’s University, Kingston, ON, Canada
6. Department of Medicine, McGill University, Montreal, QC, Canada
7. Histopathology Platform, Centre for Translational Biology, Research Institute of the McGill University Health Centre, Montreal, QC, Canada
8. Institute BIFI for Biocomputation and Physics of Complex Systems, University of Zaragoza, Zaragoza, Spain
9. Department of Theoretical Physics, University of Zaragoza, Zaragoza, Spain
10. Institute of Veterinary Pathology, Faculty of Veterinary Medicine, Leipzig University, Leipzig, Germany
11. Faculty of Dental Medicine and Oral Health Sciences, McGill University, Montreal, QC, Canada

## Contact

**Archival copy and repository maintenance**
Joaquin Sanz
Institute BIFI for Biocomputation and Physics of Complex Systems, University of Zaragoza
jsanz@bifi.es

**Corresponding author (mouse model)**
Eva Kaufmann
Meakins-Christie Laboratories, Research Institute of the McGill University Health Centre
eva.kaufmann@mcgill.ca

**Software development**
Jack M. Taylor, School of Computing, Queen's University

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
