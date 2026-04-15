# AI Coding Agent Guidelines

These guidelines define how the AI coding agent should implement the project described in `PROJECT_PROMPT.md`.

The goal is to produce a clean, reproducible, beginner-friendly repository that runs without errors and is suitable for publishing on GitHub.

---

# 1. General Principles

The AI agent must prioritize:

• correctness  
• reproducibility  
• minimal complexity  
• beginner readability  

The system should run end-to-end without manual debugging.

The generated project must be:

• stable  
• bug-resistant  
• modular  
• easy to understand  
• suitable for GitHub portfolios

---

# 2. Keep File Count Low

Avoid unnecessary files.

The project must remain **compact and structured**.

Preferred structure:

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

Do NOT generate excessive helper files.

Keep the project simple and readable.

---

# 3. Notebook Design Rules

Each notebook must follow this structure:

1. Install required libraries
2. Import libraries
3. Define helper functions
4. Execute pipeline step
5. Show output

Every notebook must run **independently**.

Example first cell:
!pip install yt-dlp
!pip install openai-whisper
!pip install transformers
!pip install sentence-transformers
!pip install torch
!pip install ffmpeg-python
!pip install tqdm

The notebooks must NOT assume the user already installed dependencies.

---

# 4. Dependency Management

The agent must generate a **complete `requirements.txt` file**.

Example:
yt-dlp
openai-whisper
transformers
sentence-transformers
torch
ffmpeg-python
numpy
tqdm

The repository must run using:
pip install -r requirements.txt

---

# 5. Environment Optimization

The project should be optimized for different environments.

The code must support:

• CPU execution  
• GPU acceleration (if available)

The agent must implement safe model loading:

Example:
device = "cuda" if torch.cuda.is_available() else "cpu"

This ensures compatibility across machines.

---

# 6. Defensive Programming

The system must be resilient and handle errors gracefully.

Required checks:

• validate URL format  
• verify internet connectivity  
• confirm video download success  
• verify ffmpeg availability  
• check file existence before processing  

The pipeline must display helpful error messages instead of crashing.

Example:
if not os.path.exists(video_path):
raise FileNotFoundError("Video download failed.")


---

# 7. Bug Prevention

The agent must perform a **self-review after generating code**.

The agent should verify:

• missing imports  
• incorrect file paths  
• dependency conflicts  
• variable name errors  
• unused functions  

Before finishing the implementation, the agent must simulate running the pipeline step-by-step.

---

# 8. Execution Order File

The repository must include a clear guide named:

RUN_ORDER.md

This file must explain the notebook execution sequence.

Example:

1. Run `01_video_download.ipynb`
2. Run `02_audio_extraction.ipynb`
3. Run `03_transcription.ipynb`
4. Run `04_transcript_segmentation.ipynb`
5. Run `05_embedding_generation.ipynb`
6. Run `06_importance_ranking.ipynb`
7. Run `07_summarization.ipynb`
8. Run `08_highlight_detection.ipynb`
9. Run `09_full_pipeline_demo.ipynb`

This ensures users understand the workflow.

Example execution:
video_url = "https://youtu.be/mOqhhDXUgUo?si=F5jKEu9oINgNkrwm"
---

The README should make the project easy to reproduce.

---

# 10. GitHub Portfolio Quality

The repository must be polished and easy to understand.

Requirements:

• descriptive markdown documentation  
• structured notebooks  
• clean code formatting  
• reproducible setup  
• clear instructions  

The project should demonstrate:

• NLP skills  
• speech processing  
• transformer usage  
• ML pipeline engineering

---

# 11. Final Verification

Before completing the project, the agent must verify:

1. All dependencies install correctly
2. Each notebook runs without errors
3. The full pipeline notebook works end-to-end
4. The README instructions reproduce results

The project must run successfully on a fresh environment.

---

# 9. README Generation

The agent must create a professional `README.md`.

The README should include:

• project description  
• system architecture diagram  
• installation instructions  
• notebook execution steps  
• example input/output  
• dependency setup  

Example commands:
pip install -r requirements.txt

---

# 10. Code Quality Standards

All code must follow these rules:

• use clear variable names  
• add comments for complex logic  
• keep functions focused and modular  
• avoid unnecessary complexity  
• ensure code runs without errors  
• maintain notebook cell-by-cell execution  

The final project must be:

• clean  
• readable  
• professional  
• suitable for GitHub portfolios  

---

# 11. Final Output Requirements

The AI agent must produce:

1. A complete project folder structure  
2. Nine structured Jupyter notebooks  
3. A complete `requirements.txt` file  
4. A professional `README.md` file  
5. A clear `RUN_ORDER.md` file  

The entire project must run without errors from start to finish.

---

# 12. Self-Review Checklist

Before finalizing, the agent must verify:

- [ ] All notebooks run independently  
- [ ] `requirements.txt` is complete  
- [ ] `README.md` is professional and clear  
- [ ] `RUN_ORDER.md` explains the workflow  
- [ ] No missing imports or undefined variables  
- [ ] All file paths are correct  
- [ ] Error handling is implemented  
- [ ] Code runs on both CPU and GPU  
- [ ] The project is beginner-friendly  
- [ ] The project is suitable for GitHub publishing  
