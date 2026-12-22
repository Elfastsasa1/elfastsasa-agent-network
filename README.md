# Elfastsasa Agent Network — Cognizant skeleton (local only)

Static agentic website skeleton for the Cognizant Open Agentic Web Challenge
(deadline 2027-01-11 23:00 WIB). NOT published yet; publishing (GitHub repo +
GitHub Pages) and Devpost registration need Sugeng's approval.

## Files
- `index.html` — chat UI + delegation trace + BYOK settings + peer loader
- `runtime.js` — browser runtime: manifest/network validation (fail closed),
  bounded delegation, BYOK (localStorage only, key only to selected router),
  peer consent before third-party contact, private context deny-by-default,
  Keenable keyless researcher with untrusted-data guardrails + 429 fallback
- `agent-manifest.json` — networks[], front_man, hocon path, router metadata, peer policy
- `elfastsasa.network.json` — Neuro SAN-style network: coordinator, researcher,
  builder, reviewer, storyteller
- `links.json` — peer-network link map (version 1, empty bindings for now)

## Run locally
```bash
cd site && python3 -m http.server 8765
# open http://localhost:8765
```
Without BYOK, researcher live search works keyless. Add an OpenAI-compatible
router + model + key in Settings for full LLM answers.

## Remaining for submission
- Publish: public repo + HTTPS site (GitHub Pages), verify CORS + Keenable
  keyless from the real origin, logged-out check
- LLM-planned delegation (skeleton uses heuristic routing), streaming if time
- Peer demo against a real second network; Indonesian/English toggle polish
- Devpost registration (Sugeng account), description, screenshots
- Video <2 min on YouTube, Sugeng explaining himself (not AI-generated)
- Decide Otari vs BYOK-only by 5 Jan; target submit 10 Jan 2027
