# Rakshak AI

A speech-analysis prototype that puts a transcript, English translation and acoustic visualisations on one dashboard. Explore a sample recording alongside the scenario cards to see how the interface presents changes over time.

**FastAPI · Whisper · librosa · JavaScript · Canvas**

> [!IMPORTANT]
> Use fictional scenarios or recordings shared with explicit permission. Scores are experimental heuristics. They cannot establish distress, intent, a diagnosis or the facts of an incident. Do not use them to make clinical, legal or emergency decisions.

## Explore the dashboard

| View | What to look for |
| --- | --- |
| Transcript | Compare the source text with the English translation and check both against the recording. |
| Spectrogram and timeline | Locate a change in intensity or a pause, then replay the surrounding speech. |
| Feature panels | Review the displayed measurements and highlighted words in context. |
| Scenario cards | See how sample prompts are presented to an operator. |

## Run the local API

Use Python 3.10+ in a fresh virtual environment and make sure `ffmpeg` is on your PATH. From the repository root, run

```sh
python -m pip install fastapi uvicorn python-multipart openai-whisper librosa numpy scipy soundfile
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open [the dashboard](http://127.0.0.1:8000/) and check [the health route](http://127.0.0.1:8000/health). The first analysis may download the Whisper `base` model. The [Vercel configuration](vercel.json) routes visitors to the static frontend. Run the Python service separately for audio processing.

## Source guide

- [main.py](main.py) serves the dashboard, example scenarios and analysis routes.
- [logic.py](logic.py) loads the speech model, processes audio and calculates the displayed scores.
- [scenarios.py](scenarios.py) holds demonstration cases.
- [app.js](frontend/app.js) controls the interface and [spectrogram.js](frontend/spectrogram.js) draws the visualisations.
