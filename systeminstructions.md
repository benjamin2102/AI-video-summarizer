# AI Video Summarizer – System Prompt Specification

## Project Goal

Build a Python-based AI system that summarizes long-form videos from internet URLs.

The system should take a video URL as input and generate:

1. A concise text summary
2. Key highlights with timestamps
3. Optional topic segmentation

The implementation must be created using **Jupyter Notebooks (.ipynb)** so the pipeline can be executed step-by-step.

The notebooks should be structured so that each stage of the pipeline can be run sequentially.

---

# Input Format

The system should accept a **video URL from the internet**.

Example execution inside notebook:

video_url = "https://www.youtube.com/watch?v=VIDEO_ID"

Supported video sources:

- YouTube
- Vimeo
- direct MP4 links

---

# Expected Output

Example output:

Summary:

"This lecture explains self-supervised learning and contrastive learning techniques."

Highlights:

02:14 — introduction to representation learning  
05:30 — SimCLR architecture explanation  
09:12 — training results discussion  

Optional:

Topics:

1. Introduction
2. Contrastive Learning
3. SimCLR Training

---

# System Pipeline Architecture

The system pipeline should follow this sequence:

Video URL  
↓  
Download Video  
↓  
Extract Audio  
↓  
Speech-to-Text Transcription  
↓  
Transcript Segmentation  
↓  
Embedding Generation  
↓  
Importance Ranking  
↓  
Summarization  
↓  
Highlight Detection  

Each stage should be implemented in separate notebook cells.

---

# Notebook Structure

The project should contain structured notebooks.

ai_video_summarizer/

notebooks/

01_video_download.ipynb  
02_audio_extraction.ipynb  
03_transcription.ipynb  
04_transcript_segmentation.ipynb  
05_embedding_generation.ipynb  
06_importance_ranking.ipynb  
07_summarization.ipynb  
08_highlight_detection.ipynb  
09_full_pipeline_demo.ipynb  

requirements.txt  
README.md  

---

# Notebook Responsibilities

## Notebook 1 — Video Download

Input:

video_url

Tasks:

- download video using yt-dlp
- store locally
- return video file path

---

## Notebook 2 — Audio Extraction

Tasks:

- extract audio from downloaded video
- convert to compatible format for speech recognition

Tool:

ffmpeg

Output:

audio file (.wav)

---

## Notebook 3 — Speech Transcription

Tasks:

- convert speech to text
- preserve timestamps

Recommended model:

OpenAI Whisper

Example transcript:

[00:00] Welcome to today's lecture  
[00:10] We will discuss contrastive learning  

---

## Notebook 4 — Transcript Segmentation

Tasks:

- split transcript into semantic chunks
- preserve timestamp alignment

Recommended chunk duration:

20–40 seconds

---

## Notebook 5 — Embedding Generation

Tasks:

- convert transcript chunks into embeddings

Recommended model:

Sentence Transformers

Output:

vector representation of each chunk

---

## Notebook 6 — Importance Ranking

Tasks:

- rank transcript segments by importance

Possible methods:

embedding similarity  
keyword scoring  
novelty detection  

---

## Notebook 7 — Summarization

Tasks:

- generate summary from top-ranked transcript segments

Recommended models:

BART  
or  
T5

Output:

5–10 sentence summary

---

## Notebook 8 — Highlight Detection

Tasks:

- identify timestamps of important segments

Example output:

02:14 — representation learning introduction  
05:48 — SimCLR architecture explanation  

---

## Notebook 9 — Full Pipeline Demo

This notebook should run the entire pipeline sequentially.

Steps:

1. input video URL
2. download video
3. extract audio
4. transcribe speech
5. segment transcript
6. generate embeddings
7. rank segments
8. summarize content
9. produce highlights

---

# Technical Stack

Language:

Python

Libraries:

torch  
transformers  
sentence-transformers  
yt-dlp  
ffmpeg-python  
numpy  
tqdm  

Speech model:

Whisper

---

# Error Handling Requirements

The system must handle:

- invalid URLs
- failed video downloads
- missing ffmpeg installation
- transcription errors
- missing dependencies

The notebook should display clear error messages instead of crashing.

---

# Reproducibility

The project must include:

requirements.txt

Example setup:

pip install -r requirements.txt

---

# Success Criteria

The project is successful if:

1. A user inputs a video URL.
2. The video is downloaded automatically.
3. The speech is transcribed.
4. A summary is generated.
5. Key highlights with timestamps are produced.

The full pipeline should run sequentially inside the notebooks.