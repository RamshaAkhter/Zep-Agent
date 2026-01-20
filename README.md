# Zep Knowledge-Graph Chat (Streamlit)

A modular Streamlit chatbot that integrates **Zep Cloud** for long-term memory and RAG (Retrieval Augmented Generation). It features a separation of concerns between the UI and the agent logic, allowing for persistent chat memory and inspection of the Zep Knowledge Graph data.

This project demonstrates:
- **Persistent Memory:** Using Zep to store and retrieve conversation history.
- **Context Awareness:** Automatically fetching relevant user context before generating LLM responses.
- **Graph Inspection:** Fetching and viewing the raw Knowledge Graph JSON data associated with the user.
- **Async Handling:** Managing asynchronous Zep/OpenAI calls within a synchronous Streamlit environment.

---

## Features

- 💬 **Chat Interface:** Clean UI to interact with the bot.
- 🧠 **Long-term Memory:** Automatic context injection from Zep Cloud.
- 📂 **Modular Design:** Logic (`agent.py`) is separated from UI (`app.py`).
- 🕸️ **Graph Data View:** Inspect the underlying Knowledge Graph JSON returned by Zep.
- 📥 **Export History:** Download the conversation history as a Markdown file.
- ⚙️ **Background Persistence:** User and Assistant messages are persisted to Zep asynchronously to keep the UI snappy.

---

## Project Structure

```text
.
├── app.py              # Main Streamlit application (UI & State Management)
├── agent.py            # Backend logic (OpenAI & Zep Client wrappers)
├── requirements.txt    # Python dependencies
├── .env                # API Keys and configuration (Do not commit!)
└── README.md           # Documentation

```

---

## Prerequisites

* Python 3.10 or higher
* [Zep Cloud](https://www.getzep.com/) Account & API Key
* [OpenAI](https://platform.openai.com/) API Key

---

## Installation

### 1. Clone the repository

```bash
git clone <your-github-repo-url>
cd <repo-folder>

```

### 2. Create and activate a virtual environment

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

```

### 3. Install dependencies

Since this project relies on Streamlit, OpenAI, and Zep, run:

```bash
pip install -r requirements.txt
pip install streamlit openai zep-cloud

```

---

## Environment Configuration

Create a `.env` file in the project root folder. You can use the example below:

```env
# API Keys
OPENAI_API_KEY=sk-...
ZEP_API_KEY=z_...

# Configuration
OPENAI_MODEL=gpt-3.5-turbo
USER_ID=my_test_user
SHORT_HISTORY_MAX=6

```

⚠️ **Security Note:** Never commit your `.env` file to GitHub. Ensure `.env` is in your `.gitignore`.

---

## Running the Application

Run the Streamlit app:

```bash
streamlit run app.py

```

**How to use:**

1. **Initialize:** Use the "Configuration" expander to verify your keys and initialize the Zep/OpenAI clients.
2. **Chat:** Type in the chat box. The agent will respond using context from Zep.
3. **Inspect Graph:** Click "Refresh Graph?" to see the current Knowledge Graph data (JSON) extracted by Zep based on your conversation.
4. **Actions:** Use the sidebar/column buttons to export your chat log or force-save specific chunks to memory.

---

## Troubleshooting

* **Zep Client not initialized:** Ensure your `ZEP_API_KEY` is correct in the `.env` file and click the "Initialize / Re-init clients" button in the app.
* **Import Errors:** Make sure you have installed the `zep-cloud` SDK, not the older `zep-python` package.

---

## License

[MIT](https://choosealicense.com/licenses/mit/)