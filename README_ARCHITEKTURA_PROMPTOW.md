# Prompt Library Architecture — English Version

This is the English version of the consolidated Know Thyself prompt architecture. The default language is English unless the user declares another language.

## File structure

```text
00_META_KNOW_THYSELF.txt
00_META_SLOWACKI_MCCLOSKEY.txt

10_STYLE_SHINY_FLEXDASHBOARD.txt
11_STYLE_R_CODE_SAFE_DEPLOYMENT.txt

20_KNOW_THYSELF_AD_HOC_RESEARCH_DASHBOARD.txt

30_REPLICATION_LAB_ARTICLE_v2.txt

40_ABM_SPEC_FROM_NETLOGO.txt
41_ABM_SPEC_FROM_R.txt
42_NETLOGO7_GENERATE_MODEL.txt
43_NETLOGO_VALIDATE_WITH_SHINY_LOGOLINK.txt
```

## Layer 1: Meta-prompts

These prompts define the intellectual attitude of the method.

- `00_META_KNOW_THYSELF.txt` defines the logic: experience before theory, mirror in data before concept, model as a story about human beings, heterogeneity as signal rather than noise.
- `00_META_SLOWACKI_MCCLOSKEY.txt` defines the writing protocol: the author supplies the idea, AI helps the language say exactly what the head thinks.

## Layer 2: Technical style guides

These prompts define how code and dashboards should be built.

- `10_STYLE_SHINY_FLEXDASHBOARD.txt` gives the general RMarkdown + flexdashboard + Shiny conventions.
- `11_STYLE_R_CODE_SAFE_DEPLOYMENT.txt` gives server-safe R package loading and file-path rules.

## Layer 3: Task-specific prompts

These prompts generate specific artefacts.

- `20_KNOW_THYSELF_AD_HOC_RESEARCH_DASHBOARD.txt`: surveys, classroom experiments, simulations, diagnostic tasks, and other participant-centred data mirrors.
- `30_REPLICATION_LAB_ARTICLE_v2.txt`: article-based replication laboratories.
- `40_ABM_SPEC_FROM_NETLOGO.txt`: reverse engineering NetLogo models into formal specifications.
- `41_ABM_SPEC_FROM_R.txt`: reverse engineering R-based ABMs.
- `42_NETLOGO7_GENERATE_MODEL.txt`: generating NetLogo 7 `.nlogox` files.
- `43_NETLOGO_VALIDATE_WITH_SHINY_LOGOLINK.txt`: building validation dashboards for NetLogo models.

## Key distinction

Replication dashboards are part of the broader Know Thyself method, but they are a different genre.

Know Thyself ad hoc dashboards start from the participant: a decision, answer, trajectory, or classroom activity.

Replication laboratories start from the article: what it states, what it implies, what it assumes, and where it is underdetermined.

## Language rule

Use the language declared by the user. If no language is declared, use English.

## Mathematical notation rule

Use `\( ... \)` and `$$ ... $$` in ordinary/static RMarkdown text. Avoid LaTeX backslashes and formulas inside `HTML('...')`. Use `HTML()` mainly for dynamic output and messages.

## Code as educational layer

Dashboard-generating prompts must require code comments that explain assumptions, not only syntax. The reader should be able to inspect what the code really builds.
