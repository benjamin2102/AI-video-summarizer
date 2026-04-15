# AI Video Summarizer

An AI-powered pipeline that takes a video URL as input and produces a **concise text summary**, **key highlights with timestamps**, and **topic segmentation** — all inside structured Jupyter Notebooks.

---

## System Architecture

```
Video URL
   │
   ▼
┌──────────────────────┐
│  01 Video Download   │  ← yt-dlp
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  02 Audio Extraction │  ← ffmpeg
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  03 Transcription    │  ← OpenAI Whisper
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  04 Segmentation     │  ← 20–40 sec chunks
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  05 Embeddings       │  ← Sentence Transformers
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  06 Importance Rank  │  ← cosine similarity
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  07 Summarization    │  ← BART
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  08 Highlights       │  ← timestamp extraction
└──────────┴───────────┘
```

---

## Project Structure

```
ai_video_summarizer/
├── notebooks/
│   ├── 01_video_download.ipynb
│   ├── 02_audio_extraction.ipynb
│   ├── 03_transcription.ipynb
│   ├── 04_transcript_segmentation.ipynb
│   ├── 05_embedding_generation.ipynb
│   ├── 06_importance_ranking.ipynb
│   ├── 07_summarization.ipynb
│   ├── 08_highlight_detection.ipynb
│   └── 09_full_pipeline_demo.ipynb
├── requirements.txt
├── README.md
└── RUN_ORDER.md
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/ai_video_summarizer.git
cd ai_video_summarizer
```

### 2. Install FFmpeg

- **Windows:** Download from https://ffmpeg.org/download.html and add to PATH
- **macOS:** `brew install ffmpeg`
- **Linux:** `sudo apt install ffmpeg`

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

### Run notebooks step-by-step

Open each notebook in order (see `RUN_ORDER.md` for the full sequence):

```
01_video_download.ipynb  →  02_audio_extraction.ipynb  →  ...  →  08_highlight_detection.ipynb
```

### Run the full pipeline at once

Open and execute `09_full_pipeline_demo.ipynb` — it runs every stage in one notebook.

### Example input

```python
video_url = "https://youtu.be/mOqhhDXUgUo?si=F5jKEu9oINgNkrwm"
```

### Example output

**Summary:**

> "This lecture explains self-supervised learning and contrastive learning techniques."

**Highlights:**

```
02:14 — introduction to representation learning
05:30 — SimCLR architecture explanation
09:12 — training results discussion
```

---

## Tech Stack

| Component | Tool |
|-----------|------|
| Video Download | yt-dlp |
| Audio Extraction | ffmpeg |
| Speech-to-Text | OpenAI Whisper |
| Embeddings | Sentence Transformers (all-MiniLM-L6-v2) |
| Summarization | BART (facebook/bart-large-cnn) |
| Language | Python 3.8+ |
| Interface | Jupyter Notebooks |

---

## Requirements

- Python 3.8+
- FFmpeg installed and on PATH
- Internet connection (for video download and first-time model downloads)
- ~4 GB disk space for ML models

---

## License

This project is just for demonstration.
