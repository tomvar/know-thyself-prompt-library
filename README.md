# Know Thyself Prompt Library — English Version

This repository contains the English version of the prompt library used to build Know Thyself educational dashboards, replication laboratories, AI-assisted writing workflows, and agent-based model tools.

This version uses English as the default language. If a user explicitly declares another language, that language should be used consistently throughout the generated artefact.

## What this repository is

The library has two functions.

First, it documents how AI is used in the writing and methodological development of the project. These prompts are included for transparency: they show how the author collaborates with AI when editing, disciplining, criticising, and clarifying scholarly arguments.

Second, it provides operational prompts that other users can reuse. These prompts help generate R/Shiny dashboards, replication laboratories, model specifications, validation dashboards, and educational reports.

The repository is therefore both a methodological record and a practical toolkit.

## Main division of prompts

### 1. Prompts for writing and AI transparency

These prompts do not generate dashboards. They define the intellectual relation between author and AI.

Files:

```text
00_META_KNOW_THYSELF.txt
00_META_SLOWACKI_MCCLOSKEY.txt
```

They explain the Know Thyself logic, protect the author's voice, and define AI as an explicit writing and research infrastructure rather than an invisible ghostwriter.

### 2. Prompts for generating dashboards and reports

These prompts are operational. They generate artefacts: ad hoc research dashboards, replication laboratories, ABM documentation, NetLogo tools, and validation dashboards.

Files:

```text
10_STYLE_SHINY_FLEXDASHBOARD.txt
11_STYLE_R_CODE_SAFE_DEPLOYMENT.txt
20_KNOW_THYSELF_AD_HOC_RESEARCH_DASHBOARD.txt
30_REPLICATION_LAB_ARTICLE_v2.txt
40_ABM_SPEC_FROM_NETLOGO.txt
41_ABM_SPEC_FROM_R.txt
42_NETLOGO7_GENERATE_MODEL.txt
43_NETLOGO_VALIDATE_WITH_SHINY_LOGOLINK.txt
```

## How to use the prompts

For a participant-centred survey, classroom experiment, simulation, diagnostic exercise, or short ad hoc research activity, use:

```text
20_KNOW_THYSELF_AD_HOC_RESEARCH_DASHBOARD.txt
```

Paste the prompt into the AI assistant together with a sample of the results. Work step by step: clarify the data structure, define the story of the dashboard, build one prototype tab, then extend the dashboard.

For a scientific article, use:

```text
30_REPLICATION_LAB_ARTICLE_v2.txt
```

Paste the prompt into the AI assistant together with the target article. Do not generate code immediately. First extract what is explicit, inferred, assumed, and ambiguous. Only after reviewing this stage should the assistant write code.

For an existing NetLogo or R-based agent-based model, use the appropriate ABM specification prompt.

## Language rule

Use the language declared by the user. If no language is declared, use English.

The selected language must be used consistently in:

- dashboard descriptions,
- UI labels,
- plot titles,
- code comments,
- tab names,
- messages and warnings.

## RMarkdown, HTML, and mathematical notation

In ordinary/static RMarkdown text, mathematical notation may use:

```text
\( ... \)
$$ ... $$
```

Inside `HTML('...')`, avoid LaTeX backslashes and mathematical formulas. Use HTML entities or plain text notation instead.

Use `HTML()` mainly for dynamically generated output, messages, or descriptions depending on user inputs or data. Place mathematical formulas in static RMarkdown whenever possible.

## Code as an educational layer

Generated code is not merely implementation. It is part of the educational artefact.

Every important block of code should explain:

1. what object is being created;
2. what assumption it encodes;
3. which part of the theory, experiment, survey, simulation, or article it corresponds to;
4. what would change if this block were modified;
5. how the reader can verify that the code creates what it claims to create.

Comments should reveal the mechanism, not merely describe syntax.

## Reproducibility and evolution

The prompt library is intentionally versioned. The version corresponding to a paper should be archived as a stable release. Later versions may evolve.

The archived release ensures reproducibility. The living repository preserves development.

## Suggested citation

For now:

```text
Kopczewski, T. (2026). Know Thyself Prompt Library: Replication Labs, Ad Hoc Research Dashboards, and ABM Tools. Working repository.
```

After the first archived release, replace this with the DOI-based citation.

## License

Recommended: CC BY 4.0 for prompts and documentation; MIT License for reusable code templates.
