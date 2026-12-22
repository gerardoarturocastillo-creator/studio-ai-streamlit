🎬 Studio AI — Self-Hosted Generative Media Suite

Studio AI is an all-in-one, self-hosted generative AI web application built with Streamlit. It provides a clean, responsive Python frontend that orchestrates local image, video, audio, and prompt-enhancement pipelines powered by ComfyUI and Ollama.

✨ Key Features

• Unified Multi-Workflow Interface: Clean navigation designed to switch seamlessly between Text-to-Image, Image-to-Image, Background Removal, Text-to-Video, Image-to-Video, Video Character Replacement, Text-to-Speech, and Music Generation.
• Real-Time GPU Execution Tracking: Connects directly to ComfyUI's HTTP & WebSocket APIs to stream live node progress, preview steps, and handle cancellation (interrupt) without blocking the UI.
• Persistent Session & Browser State: Combines st.session_state with browser local storage so active GPU jobs survive accidental page refreshes and automatically lock controls while rendering.
• Local LLM Prompt Engineering: Integrates with Ollama to translate, expand, and refine prompts locally before dispatching workflows.
• Automatic Aspect-Ratio & Media Handling: Normalizes image dimensions (Pillow), preserves native audio tracks, and renders responsive portrait (9:16) and widescreen (16:9) video players with fullscreen preview dialogs.

🏗️ Architecture Overview

• Frontend & State (Streamlit): Custom Slate/Indigo theme, compact CSS layout, and persistent session/local storage.
• LLM Engine (Ollama): Local prompt translation and expansion before workflow dispatch.
• GPU Engine (ComfyUI): Dynamic JSON workflow injection over HTTP (/prompt, /upload) and real-time progress streaming via WebSockets (/ws).

🚀 Getting Started


Prerequisites

• Python 3.10+
• A running local or network instance of ComfyUI (http://127.0.0.1:8188)
• (Optional) Ollama running locally (http://127.0.0.1:11434) for prompt translation and expansion

Installation

1. Clone the repository:
git clone https://github.com/gerardoarturocastillo-creator/studio-ai-streamlit.git
cd studio-ai-streamlit
2. Create a virtual environment and install dependencies:
python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
3. Configure your endpoints:
Copy config.example.py to config.py and set your ComfyUI and Ollama server addresses.
4. Run the Streamlit app:
streamlit run app.py

🎨 Theme & UI Customization

The app uses a dark Slate & Indigo palette configured in .streamlit/config.toml paired with lightweight custom CSS (estilos.css) for compact spacing, centered media cards, and responsive video containers.

🛠️ Tech Stack

• Frontend & State: Streamlit, Custom CSS, streamlit-local-storage
• AI Orchestration: ComfyUI REST & WebSocket API, Ollama API
• Media Processing: Pillow (PIL), FFmpeg, rembg

📄 License

This project is open-source and available under the MIT License.
