# NOVA-02 Scam Court — TECH3500 Project 2

Four role-specific local LLM agents review a suspicious message: Evidence → Prosecutor → Defender → Judge. FastAPI exposes the backend, LangGraph manages shared state and feedback, and a Hono Worker serves the public interface and proxies bounded API requests.

## Honest operating limits

- This is an educational message-triage prototype, **not a fraud detector or proof of sender legitimacy**.
- The agents use one shared Qwen2.5-1.5B-Instruct Q4_K_M model with separate prompts and structured handoffs. They are not four separately trained models.
- One human-requested or Judge-requested revision is allowed by the public API. A deterministic verifier checks structure, evidence IDs, source spans, and hashes—not semantic truth.
- A model call has a 35-second timeout; the run budget is checked between calls at 180 seconds. The frontend requests cancellation after 230 seconds. Cancellation waits for a current bounded call.
- Public interface hosting is persistent; **live inference still requires the owner's PC, llama-server, FastAPI server, and temporary tunnel to stay running**. A restarted Quick Tunnel gets a new address, requiring an updated Site `BACKEND_URL` and deployment.
- No paid API key or instructor credential is used. The model is stored outside the repository under `%LOCALAPPDATA%\NOVA02\models`.
- The recorded walkthrough is an actual saved synthetic-message run, explicitly marked as replay—not live inference.

## Public links

Live app: https://nova02-scam-court-ricardo.dimpledsunflower64.chatgpt.site

GitHub: https://github.com/moranri/nova02-scam-court

Download **NOVA02_Project2_Source.zip** from this repository and extract it first. The ZIP contains the complete backend/, site/, tests/, report/ and evidence/ directories. Run the setup below from the extracted project folder; the GitHub root provides the archive and submission documents. See `SUBMISSION_STATUS.txt` for presentation requirements.

## Setup

1. Install Python 3.12+ and Node.js 20+.
2. Create a virtual environment and run `pip install -r requirements.txt`.
3. Obtain the official llama.cpp Windows CPU runtime and the public Qwen model described in `MODEL_PROVENANCE.json`. Keep binaries and model weights outside the Git repository.
4. Start the local model:

   `llama-server -m <model.gguf> --host 127.0.0.1 --port 11435 -c 4096 -t 6 --parallel 1 --alias nova-local`

5. From the project root start the API:

   `python -m uvicorn backend.app:app --host 127.0.0.1 --port 8766 --no-access-log`

6. Check `http://127.0.0.1:8766/api/health`; `model_ready` must be true.
7. For public connectivity use a tunnel to **port 8766 only**, never expose the unrestricted model port. The public Worker proxies only the allowlisted API routes to its server-side `BACKEND_URL` setting.
8. Frontend build: `cd site`, `npm ci`, `npm run build`. The deployable Worker is `site/dist/server/index.js`.

On this PC, `START_FINAL.ps1` starts/checks the model and API using the installed task runtime. A tunnel and Site environment update remain separate, visible operations.

## Tests and evidence

- `python -m pytest -q tests --junitxml=evidence/unit-tests.xml` — deterministic tests with a stub model, no live LLM calls.
- `python evaluate_live.py` — three fictional messages against the actual local model. Saves outputs, role events, timings, token counts, and hashes in `evidence/verified`. Existing results are reused rather than overwritten.
- Earlier `evidence/live-*.json` files are initial prompt-version results. The revised prompts use `evidence/verified` and must not be conflated with the first attempt.
- Live rubric expectations are manually selected concern tiers, **not verified phishing ground truth**. Three examples cannot establish general accuracy.

## Privacy and security

Do not paste passwords, personal records, or real private messages into a public demo. Common email/SSN/key-like strings are redacted, but this is not a comprehensive PII scrubber. Results and source fragments remain in RAM for up to 30 minutes, protected by an unpredictable per-run token. The token is kept in the current browser tab, not in URLs. Production request logs do not include message bodies. The server retains at most one active run and allows 20 created runs/hour globally.

Agents cannot execute code, visit pasted links, contact senders, or mutate accounts. Safe next steps are a fixed, reviewed list. Archive only source and synthetic evaluation data, excluding `.env`, virtual environments, model weights, executable binaries, and tokens.

## AI-use disclosure and contributors

Ricardo Moran is the student project owner and presenter. ChatGPT/Codex assisted with implementation, design, test execution, documentation and report drafting. Automated results were obtained by the coding assistant; student rehearsal, independent review and the required in-class presentation must still occur. No peer testing or division of work by other students is claimed.
