# AutoResearch AI

**An agentic AI workflow for automated research discovery, ML experiment planning, and evidence-aware research reporting using n8n.**

![n8n](https://img.shields.io/badge/Workflow-n8n-EA4B71?logo=n8n&logoColor=white) ![OpenAI](https://img.shields.io/badge/LLM-GPT--4.1--mini-412991) ![Status](https://img.shields.io/badge/Status-Prototype-orange)

## Overview

AutoResearch AI is a tool-using research assistant that transforms a natural-language research question into a structured research plan. A central AI supervisor dynamically selects external tools, discovers scholarly publications and public datasets, proposes testable hypotheses, and prepares a research report.

The project demonstrates agentic orchestration, LLM-driven tool selection, iterative evaluation, and API integration without requiring a custom orchestration backend.

## Features

- **Autonomous research planning:** breaks down research objectives and selects relevant tools.
- **Literature discovery:** retrieves scholarly publication metadata through OpenAlex.
- **Dataset discovery:** searches public Hugging Face datasets.
- **Research gap analysis:** proposes potential gaps and testable hypotheses.
- **Experiment planning:** specifies models, data splits, random seeds, metrics, and hyperparameters.
- **Optional experiment execution:** integrates with an external ML execution service.
- **Iterative optimization:** instructs the supervisor to evaluate returned metrics and revise experiments up to twice.
- **Structured reporting:** distinguishes actual experimental results from proposed experiments and includes limitations and a human review checklist.

## Architecture

```mermaid
flowchart TD
    U[User research question] --> C[Chat Trigger]
    C --> A[Research Supervisor AI Agent]
    M[OpenAI GPT-4.1-mini] -. Language model .-> A
    A <-->|Literature discovery| L[OpenAlex API]
    A <-->|Dataset discovery| D[Hugging Face API]
    A <-->|Optional experiment execution| E[External ML service]
    A --> R[Structured research report]
    R --> H[Manual human review]
```

The supervisor chooses which tools to call and in what order. Evaluation and retries are guided by its system prompt rather than enforced by separate workflow nodes.

## Technology Stack

| Component | Technology |
| --- | --- |
| Workflow orchestration | n8n |
| Agent | n8n AI Agent |
| Language model | OpenAI GPT-4.1-mini |
| Literature retrieval | OpenAlex REST API |
| Dataset retrieval | Hugging Face Hub API |
| Experiment execution | Optional external HTTP service |
| Workflow configuration | JSON |

## Repository Structure

```text
AutoResearch-AI/
├── AutoResearch_AI_n8n.json   # Importable n8n workflow
└── README.md                  # Project documentation
```

## Getting Started

### Prerequisites

- An n8n Cloud or self-hosted instance supporting AI Agent and HTTP Request Tool nodes.
- An OpenAI API key with access to the configured model and sufficient API credits.
- Internet access to OpenAlex and Hugging Face.
- An external experiment execution service, only if actual ML training is required.

### Installation and Configuration

1. Download or clone this repository.
2. Open your [n8n](https://n8n.io/) instance and create a workflow.
3. Open the workflow menu and select **Import from File**.
4. Import `AutoResearch_AI_n8n.json`.
5. Open the **OpenAI Chat Model** node and configure your OpenAI credentials. Select an available compatible model if necessary.
6. For research-only operation, disconnect the **Experiment Runner** tool from the supervisor. Its default URL is a nonfunctional placeholder.
7. Check the literature and dataset tools. Configure API authentication or other access requirements if required by the providers.
8. Save the workflow, open the chat interface from the **Chat Trigger**, and submit a research question.

Keep API keys in n8n credentials, not in the exported JSON or Git repository.

## Example Usage

**Input**

```text
Investigate communication-efficient federated learning for non-IID clinical data.
Find relevant publications and public datasets, identify potential research gaps,
and propose an experimental methodology with suitable baselines and metrics.
Do not claim that experiments have been executed unless actual results are available.
```

**Expected report structure**

1. Research question and objectives
2. Relevant literature and evidence links
3. Potential research gaps and hypotheses
4. Candidate datasets and suitability considerations
5. Proposed experimental methodology
6. Actual results, if available, or an explicitly unexecuted experiment plan
7. Limitations and recommendations
8. Human review checklist

This is an illustrative output structure, not a verified execution result.

## Optional Experiment Execution

The workflow includes an HTTP POST tool named **Experiment Runner**. To enable it, deploy your own execution service and replace `https://example.invalid/run-experiment` with its endpoint. Configure authentication and reconnect the tool if previously disconnected.

The service should accept a declarative JSON experiment specification. For example:

```json
{
  "dataset": "approved-dataset-id",
  "model": "random_forest",
  "split": {"test_size": 0.2},
  "seed": 42,
  "metrics": ["accuracy", "f1"],
  "hyperparameters": {"n_estimators": 100}
}
```

The service should return execution status, measured metrics, and relevant error information. This is a suggested integration contract; the execution server is not included in this repository.

For safe operation, validate specifications server-side, allowlist datasets and models, enforce resource limits, isolate execution, and reject arbitrary commands. Do not send confidential research or patient data to public APIs.

## Agentic AI Concepts Demonstrated

| Concept | Implementation |
| --- | --- |
| Autonomous planning | Supervisor system prompt |
| Dynamic tool calling | LLM-selected HTTP tools |
| External knowledge retrieval | OpenAlex and Hugging Face searches |
| Feedback-driven refinement | Prompt-guided evaluation and retries |
| Bounded execution | Agent configured with 15 maximum iterations |
| Human oversight | Report review checklist |

## Limitations and Current Status

- This is a single-supervisor, multi-tool prototype, not a collection of independently implemented agents.
- The workflow has not been live-tested in n8n; node compatibility, credentials, and API access must be verified in the target environment.
- Literature retrieval returns publication metadata, not full-text paper analysis. Citations, novelty, and scientific claims require independent verification.
- Actual ML training requires a separately implemented execution service.
- Retry limits and review instructions are prompt-guided; there is no dedicated approval gate or persistent memory node.
- LLM outputs may contain errors. API costs, rate limits, and availability depend on external providers.

## Future Enhancements

- Specialized research, evaluation, and optimization agents.
- Full-text retrieval and citation verification.
- Vector-based research memory and persistent experiment history.
- Containerized ML execution and MLflow experiment tracking.
- Deterministic retry controls and human approval gates.
- Automated tests and evaluation benchmarks.

## Contributing

Issues and pull requests are welcome. Suggested contributions include improving tool reliability, adding reproducible experiment integrations, and strengthening evidence verification.

## Resources

- [n8n documentation](https://docs.n8n.io/)
- [OpenAI API documentation](https://platform.openai.com/docs/)
- [OpenAlex documentation](https://docs.openalex.org/)
- [Hugging Face Hub API](https://huggingface.co/docs/hub/api)

---
<img width="1543" height="768" alt="image" src="https://github.com/user-attachments/assets/976bdcde-18e3-44a2-9e38-f2bb227171a3" />


Built as a practical exploration of agentic AI for machine learning research automation.
