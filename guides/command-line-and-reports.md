[ytdlpchopid](../README.md) / [Guides](README.md) / Command line and reports

# Command line and reports

- [What The CLI Does](#what-the-cli-does)
- [Source Types](#source-types)
- [Report Anatomy](#report-anatomy)
- [What The Current System Is Good At](#what-the-current-system-is-good-at)
- [What It Is Still Weak At](#what-it-is-still-weak-at)
- [What Is Already Vendored Or Integrated](#what-is-already-vendored-or-integrated)
- [Secrets](#secrets)
- [Bottom Line](#bottom-line)
- [Local security scanning](#local-security-scanning)

## What The CLI Does

The main CLI is:

- [`bin/ytdlpchopid`](../bin/ytdlpchopid)

The old Bash workflow is still present:

- [`bin/yt_audio_id.sh`](../bin/yt_audio_id.sh)

But the Python CLI is the real app now.

Typical full run:

```bash
source .env
bin/ytdlpchopid identify \
  --comments \
  --focus-comments \
  --songrec \
  --acoustid \
  --ai-heuristics \
  --forensic-matrix \
  --whisper \
  --musicbrainz \
  --panako \
  --audfprint \
  -o out/investigation \
  'https://www.youtube.com/watch?v=...'
```

Heavier run with stem separation:

```bash
source .env
bin/ytdlpchopid identify \
  --comments \
  --songrec \
  --acoustid \
  --ai-heuristics \
  --forensic-matrix \
  --demucs \
  --demucs-python .venv-demucs/bin/python3 \
  --whisper \
  --musicbrainz \
  --panako \
  --audfprint \
  --full-source-fingerprint \
  -o out/full-free \
  'https://www.youtube.com/watch?v=...'
```

Spotify bridge run:

```bash
source .env
bin/ytdlpchopid identify \
  --songrec \
  --acoustid \
  --ai-heuristics \
  --forensic-matrix \
  --whisper \
  --musicbrainz \
  --spotify-youtube-search 5 \
  -o out/spotify \
  'https://open.spotify.com/track/...'
```

## Source Types

### YouTube

The richest source type in the repo.

Possible evidence:

- downloaded media
- metadata
- comments
- OCR
- clip-based audio recognition
- transcript clues
- forensic matrix scoring

### Spotify

Spotify is treated as metadata-first.

The app can use:

- public page metadata
- public preview audio when available
- optional YouTube candidate search

This makes Spotify useful for canonical track identity even though it is not a normal downloadable audio source for `yt-dlp`.

### Local Files

If `ffmpeg` can decode it, the app can score it.

This is the cleanest path for forensic work because it avoids site extraction issues.

## Report Anatomy

Important machine-readable sections:

- `identity_assessment`
- `synthetic_assessment`
- `forensic_matrix`
- `scorecard`
- `clips`
- `transcripts`
- `ocr`

The top report fields worth reading first are:

- `identity_score`
- `synthetic_score`
- `confidence_score`
- `known_family_score`
- `family_label`
- `top_evidence_for`
- `top_evidence_against`

If you are debugging why the app made a call, the most useful blocks are:

- `lane_scores`
- `lane_confidences`
- `forensic_matrix.confidence_lane`
- `forensic_matrix.spectral_artifact_lane`
- `forensic_matrix.lyrics_speech_lane`
- `forensic_matrix.structural_lane`

## What The Current System Is Good At

- identifying mainstream catalog tracks
- proving when a Spotify page and public audio source agree
- separating well-supported identity cases from unresolved cases
- surfacing synthetic-style artifact evidence without automatically overclaiming
- preserving evidence for later threshold tuning

## What It Is Still Weak At

- long atmospheric mixes with no public registration
- hard synthetic claims when only one lane fires
- family attribution for unknown generators
- fully reliable lyrics/speech scoring from noisy or short ASR excerpts
- deep MIR features that are only vendored today and not fully wired yet

## What Is Already Vendored Or Integrated

Core tools:

- `python3`
- `bash`
- `yt-dlp`
- `ffmpeg`
- `ffprobe`
- `fpcalc`

Optional but important:

- `songrec`
- `curl`
- `jq`
- `gzip`
- `whisper`
- `tesseract`
- Java for `Panako`

Integrated source trees:

- [`external/Panako`](../external/Panako)
- [`external/audfprint`](../external/audfprint)
- [`external/demucs`](../external/demucs)
- [`external/essentia`](../external/essentia)

Current status:

- `Panako` is integrated
- `audfprint` is wired in a basic local form
- `Demucs` is used for stem separation
- `Essentia` is vendored for future deeper MIR and forensic work

## Secrets

Local secrets live in:

- `.env`

Template:

- [`.env.example`](../.env.example)

Current env vars of interest:

- `ACOUSTID_API_KEY`
- `ACOUSTID_USER_KEY`

## Bottom Line

This repo is no longer just “a tool that tries to name songs.”

It is an identification system with a second, explicit evidence model for synthetic-likelihood. The README should make that obvious, because that is now the real shape of the app.

## Local security scanning

Run `./scripts/security-scan-local.sh` for local Semgrep CE and the Trivy scanners that fit this repository. The installed pre-commit hook runs Semgrep on staged source/config files only; Trivy runs on demand or in CI. This public repository also runs Semgrep CE in GitHub Actions on changes and weekly. See [security-scanning.md](../docs/security-scanning.md). Use `./scripts/update-security-tools.sh` to refresh local scanner data and the Trivy database.

[All guides](README.md) · [Back to ytdlpchopid](../README.md)
