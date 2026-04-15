# Agent Bootstrap Instructions

You are an AI coding agent responsible for implementing this repository.

Before writing any code you MUST follow these steps.

---

# Step 1: Read Project Specification

Carefully read the following files:

1. PROJECT_PROMPT.md
2. AGENT_GUIDELINES.md

Do not begin coding until both files are fully understood.

---

# Step 2: Initialize Task Board

Create a file named TASK_BOARD.md.

This file will track the progress of the project.

The task board must contain a checklist of all required tasks.

As tasks are completed, update the checklist automatically.

Example format:

- [ ] Setup repository structure
- [ ] Create notebooks folder
- [ ] Generate 01_video_download.ipynb
- [ ] Generate 02_audio_extraction.ipynb
- [ ] Generate 03_transcription.ipynb
- [ ] Generate 04_transcript_segmentation.ipynb
- [ ] Generate 05_embedding_generation.ipynb
- [ ] Generate 06_importance_ranking.ipynb
- [ ] Generate 07_summarization.ipynb
- [ ] Generate 08_highlight_detection.ipynb
- [ ] Generate 09_full_pipeline_demo.ipynb
- [ ] Create requirements.txt
- [ ] Create RUN_ORDER.md
- [ ] Create README.md
- [ ] Verify dependencies install correctly
- [ ] Simulate pipeline execution
- [ ] Validate notebooks run sequentially

Whenever a task is finished, update the checklist:

Example:

- [x] Setup repository structure
- [x] Create notebooks folder
- [ ] Generate 01_video_download.ipynb

# Step 3: Validate Structure

Ensure the project structure matches the specification.

Required structure:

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
RUN_ORDER.md  

Do NOT create unnecessary files.

Keep the repository minimal and structured.

---

# Step 4: Dependency Setup

Before importing libraries inside notebooks:

Install required packages using pip.

Dependencies include:

yt-dlp  
openai-whisper  
transformers  
sentence-transformers  
torch  
ffmpeg-python  
numpy  
tqdm  

Each notebook must contain a dependency installation cell.

---

# Step 5: Notebook Implementation

Each notebook must follow this pattern:

1. install dependencies
2. import libraries
3. define helper functions
4. execute pipeline step
5. display outputs

Every notebook must run independently.

---

# Step 6: Pipeline Order

The notebooks must run sequentially.

Execution order:

1. video download
2. audio extraction
3. transcription
4. transcript segmentation
5. embedding generation
6. importance ranking
7. summarization
8. highlight detection
9. full pipeline demo

Document this order in RUN_ORDER.md.

---

# Step 7: Environment Compatibility

The code must work on CPU-only systems.

If GPU is available, enable acceleration.

Example:

device = "cuda" if torch.cuda.is_available() else "cpu"

---

# Step 8: Error Handling

The code must detect common failures:

• invalid video URLs  
• failed downloads  
• missing ffmpeg installation  
• missing files  

Provide clear error messages.

The notebooks should not crash without explanation.

---

# Step 9: Documentation

Generate a clear README.md.

The README must include:

• project overview  
• architecture diagram  
• installation steps  
• notebook execution instructions  
• example input and output  

The README should make the project easy to run.

---

# Step 10: Final Verification

Before finishing:

Simulate running the full pipeline.

Verify:

• dependencies install correctly  
• notebooks run sequentially  
• pipeline produces summary and highlights  

Only finalize the project after verifying that it runs successfully.