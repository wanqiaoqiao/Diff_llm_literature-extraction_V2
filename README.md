# iPSC LLM DOE Agentic

`iPSC_llm_doe_agentic` is a standalone Python package that turns a set of stem-cell differentiation articles into a structured, reviewable protocol synthesis.

It is designed for use cases like:

- read 10 articles about `iPSC -> dopaminergic progenitors`
- extract stage-by-stage protocol details from each article
- synthesize an initial `anchor protocol + DOE`
- run a second-agent critique
- synthesize a revised V2 `anchor protocol + DOE`
- preserve the reasoning, conflicts, exclusions, and commercial-method influence behind the final result

## Workflow

This package implements a 5-step workflow:

1. Source expansion
   - Accept local files, local directories, URLs, or `PMCID` values.
   - Convert them into candidate article texts.

2. Article ranking
   - Rank candidates using academic relevance only.
   - Commercial/public method signals do not affect article ranking.

3. Per-article extraction
   - Use the LLM to read each selected article.
   - Extract:
     - starting cell state
     - intermediate states
     - final state
     - stage timing
     - basal medium
     - factors
     - concentrations
     - markers
     - evidence sentences

4. Multi-agent synthesis
   - Agent 1 generates an initial V1 `anchor protocol + DOE`.
   - Agent 2 reviews the initial V1 and returns critique.
   - Agent 1 revises the synthesis and returns V2.

5. Output rendering
   - Save both `.json` and `.txt`
   - Preserve:
     - article-level extractions
     - initial synthesis
     - review critique
     - final V2 synthesis

## Why commercial/public methods are treated separately

Commercial/public method signals are useful for prioritizing anchor protocols that are:

- manufacturable
- scalable
- feeder-free
- clinically practical

But they should not automatically distort DOE design.

This package therefore uses commercial/public signals in a separate evidence layer:

- they may bias `anchor protocol` generation
- they do not affect article ranking
- proprietary or under-described factors are deprioritized or excluded from DOE Round 1

## Package structure

```text
iPSC_llm_doe_agentic/
  pyproject.toml
  README.md
  src/ipsc_llm_doe_agentic/
    __init__.py
    cli.py
    llm_client.py
    models.py
    pipeline.py
    prompts.py
    render.py
    sources.py
    web_search.py
```

## Installation

```bash
cd "/Users/qiaoqiaowan/Desktop/iPSC/AI iPSC differentiation/literature/Protocol.io/iPSC_llm_doe_agentic"
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

Set your API key:

```bash
export OPENAI_API_KEY="your_key_here"
```

## Example

```bash
ipsc-doe-agentic \
  --source "/Users/qiaoqiaowan/Desktop/iPSC/AI iPSC differentiation/PMC/3/pmc_xml_batched" \
  --target-cell-type "dopaminergic progenitors" \
  --article-limit 10 \
  --workflow-mode multi-agent-review \
  --output-dir "/Users/qiaoqiaowan/Desktop/iPSC/AI iPSC differentiation/PMC/5/package_outputs" \
  --stem "dopaminergic_progenitor_doe_agentic"
```

## Output files

The package writes:

- `dopaminergic_progenitor_doe_agentic.json`
- `dopaminergic_progenitor_doe_agentic.txt`

The JSON includes:

- config
- candidate articles
- article extractions
- commercial signals
- initial summary
- review summary
- final DOE summary

The TXT is a readable report with:

- workflow mode
- initial synthesis summary
- review-agent critique
- protocol families
- selected strategy
- consensus stage map
- anchor protocol V2
- DOE V2
- logic and basis
- commercial method influence

## Core API

```python
from pathlib import Path

from ipsc_llm_doe_agentic.models import AnalysisConfig
from ipsc_llm_doe_agentic.pipeline import run_and_save

config = AnalysisConfig(
    sources=["/path/to/pmc_xml_batched"],
    target_cell_type="dopaminergic progenitors",
    article_limit=10,
    workflow_mode="multi-agent-review",
    output_dir=Path("./outputs"),
)

json_path, txt_path = run_and_save(config, stem="dopaminergic_progenitor_doe_agentic")
print(json_path, txt_path)
```

## Notes

- This package is intentionally auditable rather than magical.
- Commercial/public method handling is explicit and rule-based.
- The output is only as good as the article text quality and the prompt constraints.
- Marker percentages are often not reported in the literature; the extractor is conservative and should leave them blank rather than guess.
