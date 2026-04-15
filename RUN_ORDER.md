# Run Order — AI Video Summarizer

Follow this sequence to run the full pipeline.

---

## Prerequisites

1. Install Python 3.8 or later.
2. Install FFmpeg and make sure it is available on your system PATH.
3. Install project dependencies:

```bash
pip install -r requirements.txt
```

---

## Notebook Execution Sequence

Run each notebook in the order below. Each notebook saves its output to disk so the next notebook can pick it up.

| Step | Notebook | Description |
|------|----------|-------------|
| 1 | `01_video_download.ipynb` | Downloads the video from a URL using yt-dlp |
| 2 | `02_audio_extraction.ipynb` | Extracts audio from the video as a .wav file |
| 3 | `03_transcription.ipynb` | Transcribes the audio using OpenAI Whisper |
| 4 | `04_transcript_segmentation.ipynb` | Splits the transcript into semantic chunks |
| 5 | `05_embedding_generation.ipynb` | Generates vector embeddings for each chunk |
| 6 | `06_importance_ranking.ipynb` | Ranks chunks by importance |
| 7 | `07_summarization.ipynb` | Generates a text summary from top chunks |
| 8 | `08_highlight_detection.ipynb` | Extracts timestamped highlights |
| 9 | `09_full_pipeline_demo.ipynb` | Runs the entire pipeline end-to-end |

---

## Example Input

```python
video_url = "https://youtu.be/mOqhhDXUgUo?si=F5jKEu9oINgNkrwm"
```

---

## Notes

- Notebooks 1–8 are modular — each one can be run and inspected independently.
- Notebook 9 runs the full pipeline in one go using the same demo URL.
- All intermediate results are saved as files inside the `output/` directory.
