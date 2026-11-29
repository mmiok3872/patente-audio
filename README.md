# patente-audio

Audio asset staging for the Patente B quiz app. PRIVATE until the owner approves public hosting.

## Layout
- `wave2/manifest.json` — wave 2 manifest: ids 18322-18425 (app order after 18321; 18328/18339/18360/18366 do not exist), topic definizioni, 49 vero / 51 falso. Fields per id: id, order, answer, it_read_text, ar_explanation (no صح/غلط prefix, machine-checked), clip names, audio_index 38-137.
- `wave2/manifest.md` — human-readable summary of the same.
- `wave2/samples/` — reference clips for the voice/format spec: IT = Erinome (question verbatim, no answer spoiler), AR = Leda Egyptian (explanation of the official answer). MP3 mono 24 kHz 32 kbps (~4 KB/s).

## Conventions
- Future waves: `wave<N>/` with the same manifest shape; 200 clips per wave (~33 min, ~7.8 MB).
- Clips are fetched at runtime via the GitHub API (repo-scoped fine-grained PAT) until the repo goes public; after that, jsDelivr or raw.githubusercontent without auth.
- Nothing user-specific or secret belongs in this repo.
