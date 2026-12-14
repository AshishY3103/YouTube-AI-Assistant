# YouTube RAG AI Assistant

An AI-powered Chrome extension that lets you **chat with a YouTube video** and **generate a structured video summary**. It uses **Retrieval-Augmented Generation (RAG)**, a **FastAPI** backend, **LangChain**, **ChromaDB**, and **Google Gemini models**.

> This is a single-video RAG learning project. Answers are grounded in available transcript excerpts, not in the video's audio or visuals directly.

## Features

- Detect the currently open YouTube watch video in a Chrome side panel.
- Process available YouTube captions into timestamped transcript chunks.
- Generate embeddings and persist chunks in ChromaDB.
- Ask questions using similarity retrieval followed by Gemini-generated answers.
- Summarize the indexed video with a multi-step summarization pipeline.
- Display chat messages with formatted headings and lists.
- Show animated progress messages while waiting for an answer.
- Show temporary notifications for processing status, with buttons that turn green after successful operations.
- Clear on-screen chat without deleting the vector index.

## Tech stack

| Layer | Technology |
| --- | --- |
| Browser UI | Chrome Extension (Manifest V3), HTML, CSS, JavaScript |
| Backend API | Python, FastAPI, Uvicorn |
| Transcript | `youtube-transcript-api` |
| RAG orchestration | LangChain |
| Text splitting | `RecursiveCharacterTextSplitter` |
| Vector storage | ChromaDB (`langchain-chroma`) |
| AI | Google Gemini (chat and embedding models, as configured in your services) |

## How it works

### Indexing

1. The extension detects the video ID from the current YouTube URL.
2. `POST /process-video` retrieves available transcript segments.
3. LangChain splits the transcript into chunks and preserves video ID and approximate timestamp metadata.
4. An embedding model converts chunks into vectors, which are saved in ChromaDB.
5. Previously indexed chunks can be reused to avoid unnecessary embedding requests.

### Question answering

1. The user enters a question in the side panel.
2. `POST /ask` retrieves similar transcript chunks filtered by video ID.
3. The selected chunks are included as context for Gemini.
4. The generated answer is displayed in the chat.

### Summarization

`POST /summarize` reads indexed transcript chunks in chronological order, summarizes sections, combines partial summaries, and returns a structured overview with key topics and takeaways.

## Project structure

```text
youtube-rag-assistant/
├── extension/
│   ├── manifest.json
│   ├── background.js
│   ├── sidepanel.html
│   ├── sidepanel.css
│   └── sidepanel.js
└── backend/
    ├── main.py
    ├── requirements.txt
    ├── .env                  # create locally; do not commit
    ├── services/
    │   ├── __init__.py
    │   ├── youtube_service.py
    │   ├── chunking_service.py
    │   ├── embedding_service.py
    │   ├── vector_service.py
    │   ├── llm_service.py
    │   ├── rag_service.py
    │   └── summary_service.py
    └── database/
        └── chroma_db/       # generated local vector data
```

## Getting started

### Prerequisites

- Google Chrome with extension developer mode available
- Python 3.10+ (use a version compatible with your installed dependencies)
- A Google Gemini API key with access to the models configured in your code
- An internet connection and a YouTube video with accessible captions

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/youtube-rag-ai-assistant.git
cd youtube-rag-ai-assistant/backend
```

Replace `YOUR_USERNAME` with your GitHub username or use your actual repository URL.

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

Make sure your `requirements.txt` includes the Google Gemini LangChain integration used by your implementation (typically `langchain-google-genai`), as well as FastAPI, Uvicorn, ChromaDB, LangChain text splitters, `youtube-transcript-api`, and `python-dotenv`.

### 4. Configure Gemini

Create `backend/.env`:

```dotenv
GOOGLE_API_KEY=your_gemini_api_key_here
```

Use the environment variable name expected by your actual Gemini service implementation. Configure both `services/llm_service.py` and `services/embedding_service.py` to use your selected Gemini models. **Do not commit the API key.**

### 5. Start FastAPI

From `backend/`:

```bash
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Test the API at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

### 6. Load the Chrome extension

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode**.
3. Select **Load unpacked** and choose the `extension/` folder.
4. Open a YouTube video and click the extension icon to open the side panel.
5. Select **Process Video**, then **Ask** or **Summarize Video**.

The extension should be configured to call `http://127.0.0.1:8000` and have the corresponding localhost host permission in `manifest.json`.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Check backend availability |
| `POST` | `/process-video` | Fetch, chunk, embed, and index a video |
| `GET` | `/video-status/{video_id}` | Check whether video chunks are present |
| `POST` | `/ask` | Retrieve relevant chunks and generate an answer |
| `POST` | `/summarize` | Generate a structured video summary |

Example request to `/ask`:

```json
{
  "video_id": "dQw4w9WgXcQ",
  "question": "What are the main ideas discussed in this video?"
}
```

The example video ID is only for illustrating the request format; results depend on the video's accessible transcript.

## Security and limitations

- Keep Gemini credentials in the backend `.env`, never in extension JavaScript.
- Add `.env`, `venv/`, `__pycache__/`, and `backend/database/chroma_db/` to `.gitignore`.
- Transcript retrieval depends on YouTube caption availability, language, and access restrictions.
- Summaries may require several model calls, increasing latency and API usage.
- Retrieved chunks are approximate context; answers may still contain errors. Verify important claims against the video.
- The initial implementation checks for stored chunks; a partially completed index may need reprocessing.
- Progress labels in the current UI are timer-based indicators, not confirmed backend processing events.
- This project targets the current single YouTube video, not cross-video knowledge retrieval.

## Future improvements

- Clickable timestamp links to relevant video sections
- Backend-driven progress updates
- More accurate timestamp alignment
- Robust indexing-completion tracking and retries
- Chat history persistence and configurable model selection

## License

No license has been specified yet. Add a `LICENSE` file if you want to define reuse permissions.
