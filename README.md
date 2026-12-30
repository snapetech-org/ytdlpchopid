# ytdlpchopid

`ytdlpchopid` is an audio identification and evidence-scoring engine.

It does two separate jobs on purpose:

- identify the track, if it can
- score how much synthetic-style / AI-mediated evidence is present, if identity is weak or absent

Those are not the same question, and this repo no longer treats them as one question.

[CLI](guides/command-line-and-reports.md#what-the-cli-does) · [Source types](guides/command-line-and-reports.md#source-types) · [Reports](guides/command-line-and-reports.md#report-anatomy) · [Secrets](guides/command-line-and-reports.md#secrets) · [Limitations](guides/command-line-and-reports.md#what-it-is-still-weak-at) · [All guides](guides/README.md)

## Read the two results separately

A confident track match identifies a recording. A synthetic-style score describes the signals found in the audio and metadata. Either result can be uncertain even when the other looks decisive. Treat the score as a reason to inspect evidence, not proof of authorship.

| What to check | Where to look |
| --- | --- |
| What recording did the tool find? | [Identity matching](guides/identity-and-scoring.md#how-identity-works) and [source differences](guides/command-line-and-reports.md#source-types) |
| What evidence contributed to the score? | [Provenance](guides/identity-and-scoring.md#lane-1-provenance), [spectral artifacts](guides/identity-and-scoring.md#lane-2-spectral-artifacts) and [structure](guides/identity-and-scoring.md#lane-4-structure) |
| Does a small change affect the answer? | [Confidence and stability](guides/identity-and-scoring.md#confidence-and-perturbation-stability) |
| What should be retained for review? | [Report fields](guides/command-line-and-reports.md#report-anatomy) and [known weaknesses](guides/command-line-and-reports.md#what-it-is-still-weak-at) |

## First analysis

Use a local recording with known metadata. Read the [CLI examples](guides/command-line-and-reports.md#what-the-cli-does) and choose options for the available evidence. Review the match, supporting signals and missing inputs before enabling a remote provider. Keep provider keys in your local environment and redact identifiers from shared reports.

## Project layout

The [Python CLI](bin/ytdlpchopid) is the current entry point. The [implementation](ytdlpchopid/) and [integration notes](guides/command-line-and-reports.md#what-is-already-vendored-or-integrated) describe how the different analyzers contribute to the report.

## Guides

<a id="1-identity"></a><a id="2-synthetic-likelihood"></a><a id="confidence-and-perturbation-stability"></a><a id="core-output-model"></a><a id="how-identity-works"></a><a id="how-synthetic-scoring-works"></a><a id="lane-1-provenance"></a><a id="lane-2-spectral-artifacts"></a><a id="lane-3-descriptor-priors"></a><a id="lane-4-structure"></a><a id="lane-5-lyrics-and-speech"></a><a id="lane-6-generator-family"></a><a id="lane-overview"></a><a id="two-independent-decisions"></a><a id="what-this-repo-is-actually-about"></a><a id="why-this-matters"></a>

**[Identity and scoring](guides/identity-and-scoring.md)**

<a id="bottom-line"></a><a id="local-files"></a><a id="local-security-scanning"></a><a id="report-anatomy"></a><a id="secrets"></a><a id="source-types"></a><a id="spotify"></a><a id="what-is-already-vendored-or-integrated"></a><a id="what-it-is-still-weak-at"></a><a id="what-the-cli-does"></a><a id="what-the-current-system-is-good-at"></a><a id="youtube"></a>

**[Command line and reports](guides/command-line-and-reports.md)**

[Issues](https://github.com/snapetech-org/ytdlpchopid/issues)
