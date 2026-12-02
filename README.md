# Urban Company Repeat-Booking Discovery Engine

An evidence-backed discovery engine investigating why Urban Company customers do or do not book another core home service within 90 days of a completed booking.

## Project Structure

- `engine/` — Public data collectors (`google_play.py`, `app_store.py`, `investor_relations.py`), normalizers (`normalizer.py`, `normalizer_v2.py`), LLM tagging pipeline (`tagger.py`, `run_expanded_tagging.py`), and reproducible analysis (`analyze_evidence.py`).
- `engine-app/` — 6-page Streamlit Discovery Engine (`app.py`, `data_loader.py`).
- `data/` — Raw, normalized, LLM-tagged, and 30-record human-annotated golden datasets (`1,522` total evidence items; `1,378` core-eligible excluding `144` InstaHelp items).
- `docs/` — Schema, source provenance (`sources.md`), AI decision log (`decisions.md`), bias & opportunity analyses, Level 2 metric decomposition, Level 3 segment & hypotheses, and Groq/Gemini `v3_2` golden evaluations.
- `tests/` — `193` unit tests covering privacy redaction, collectors, normalizers, taggers, golden-set validation, and the Streamlit app.

## Run the Streamlit Discovery Engine Locally

```bash
pip install -r engine-app/requirements.txt
streamlit run engine-app/app.py
```

All pages except **Live AI Tagging** work without API keys. To enable **Live AI Tagging**, set `GROQ_API_KEY` in your environment or `.streamlit/secrets.toml`.

## Deploy to Streamlit Community Cloud

- **Repository:** `Wwwabhi/urban-company-repeat-booking-engine`
- **Branch:** `main`
- **Main file path:** `engine-app/app.py`
- **Secrets (optional, for Live AI Tagging):** `GROQ_API_KEY = "your_groq_api_key_here"`

## Run Tests

```bash
python -m unittest discover tests
```
