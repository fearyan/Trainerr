# Trainerr – Personal Fitness Tool (LangFlow + Astra DB + Streamlit)

An AI-powered personal fitness assistant built with Streamlit. It stores user profiles and notes in DataStax Astra DB, generates personalized macros with a LangFlow flow, and answers fitness questions using your profile context.

Core features
- Personal profile: name, age, weight, height, gender, activity level
- Goals management: Muscle Gain, Fat Loss, Stay Active
- Macros: generate calories, protein, fats, carbs via AI and edit/save
- Notes: add/delete notes (vectorized for retrieval in Astra DB)
- Ask AI: context-aware Q&A using your profile and notes


## Architecture at a glance
- UI: Streamlit (`main.py`)
- AI orchestration: LangFlow flows
	- `flows/Macro Flow.json` (endpoint: macros) → used to generate nutrition targets
	- `flows/AskAIV2.json` → used for contextual Q&A
- Data: DataStax Astra DB via Data API (`db.py`)
	- Collections: `personal_data`, `notes` (auto-created on startup)
- App logic
	- Profiles CRUD and defaults (`profiles.py`)
	- Update ops and notes vectorization (`form_submit.py`)
	- LangFlow API helpers and flow callers (`ai.py`)


## Prerequisites
- Python 3.10+
- A DataStax Astra DB Serverless database (Vector/JSON)
	- Data API endpoint URL
	- Application token
- A LangFlow deployment
	- Application token with access to the two flows above
	- OpenAI API key configured in LangFlow (flows use OpenAI components)


## Environment variables
Copy `sample.env` to `.env` and fill the values.

Required
- ASTRA_DB_APPLICATION_TOKEN: Astra DB application token (for Data API)
- ASTRA_ENDPOINT: Astra DB Data API endpoint (e.g., https://<db_id>-<region>.apps.astra.datastax.com)
- LANGFLOW_TOKEN: LangFlow application token

Optional (recommended)
- OPENAI_API_KEY: Used inside LangFlow components when calling OpenAI models

Notes
- `ai.py` contains a hardcoded `LANGFLOW_ID` that must match your LangFlow app ID: `34c16f5c-70e4-4bb6-9c51-89a41a653efd`. If you deploy your own flows, update this ID (and optionally the endpoint name) or mirror the same IDs in your LangFlow instance.


## Install and run (Windows PowerShell)
Use a virtual environment, install dependencies, then run the Streamlit app.

```powershell
# 1) Create & activate venv
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2) Install dependencies
pip install -r requirements.txt

# 3) Copy env and fill values
copy sample.env .env
# Edit .env to add your tokens and endpoints

# 4) Start the app
streamlit run main.py
```


## How it works
- Startup and data
	- `db.py` initializes a cached Astra DB client and ensures `personal_data` and `notes` collections exist.
	- `profiles.py` bootstraps a default profile (id=1) the first time; `main.py` caches this in session.
- Macros (AI)
	- In the Macros section, “Generate with AI” calls `ai.get_macros`, which invokes your LangFlow “macros” endpoint (`flows/Macro Flow.json`) via Data API gateway and returns a JSON object like:
		- `{ "calories": 0, "protein": 0, "fat": 0, "carbs": 0 }`
	- You can adjust and save these values back to Astra.
- Notes and retrieval
	- Adding a note stores `{ user_id, text, $vectorize: text, metadata }` in `notes`. The `$vectorize` field enables server-side embeddings in Astra DB for semantic search.
- Ask AI
	- Sends your profile and notes context into the `flows/AskAIV2.json` LangFlow pipeline. The flow routes math questions to a calculator tool and otherwise uses an OpenAI model to respond.


## Data model (simplified)
- Collection: `personal_data`
	- Document id: `_id` (e.g., 1)
	- `general`: { name, age, weight, height, gender, activity_level }
	- `goals`: ["Muscle Gain" | "Fat Loss" | "Stay Active", ...]
	- `nutrition`: { calories, protein, fat, carbs }
- Collection: `notes`
	- `user_id`: profile id
	- `text`: freeform note
	- `$vectorize`: same text (enables Astra Vectorize)
	- `metadata.injested`: timestamp


## File map
- `main.py` – Streamlit UI (forms, macros, notes, Ask AI)
- `ai.py` – Calls LangFlow flows (local JSON flow and hosted API)
- `db.py` – Astra DB client and collection wiring
- `profiles.py` – Default profile, profile and notes fetch
- `form_submit.py` – Update profile fields, add/delete notes
- `flows/AskAIV2.json` – Q&A flow graph
- `flows/Macro Flow.json` – Macros generation flow graph
- `prompts/*` – Prompt templates used in flows
- `sample.env` – Example environment variables


## Customizing flows
- Use the included flow JSONs in your LangFlow instance.
- Ensure your LangFlow app ID and endpoint names match `ai.py`:
	- `LANGFLOW_ID` = your LangFlow application id
	- Macro endpoint path = `.../run/macros` (from “endpoint_name” in the flow)
	- `AskAIV2.json` is run locally via `run_flow_from_json`; it loads the JSON from `flows/` relative to the project root.
- Make sure OpenAI credentials are available inside LangFlow (secrets or environment).


## Common issues and fixes
- Module not found (astrapy, streamlit, langflow): install the missing package with pip.
- Astra DB connection errors: verify ASTRA_ENDPOINT and ASTRA_DB_APPLICATION_TOKEN in `.env`.
- Macro generation returns errors or empty data: confirm LANGFLOW_TOKEN is valid and the “macros” endpoint exists for your `LANGFLOW_ID`.
- Ask AI not answering: check `OPENAI_API_KEY` availability in LangFlow and that `flows/AskAIV2.json` is present locally.
- Single-user demo: the app uses a hardcoded profile id of 1. For multi-user support, extend session/user management and profile ids accordingly.


## Development tips
- Streamlit reruns on widget interactions. Persistent state is kept in `st.session_state`.
- `@st.cache_resource` in `db.py` ensures the Astra client is created once per session.
- Keep your `.env` file private and never commit secrets.


## License
MIT License

