# LLM Social Influence 

## Artifical Social Influence in multi Agent LLM Systems: 
Authority Bias, Behavioral Reliability, and Privacy Boundary Erosion 

### Status: 
In progress (exploratory research and experimental prototyping) 

## Overview: 

As large language models are increasingly deployed in autonomous and multi agent systems, their interactions begin to introduce questions about behavioral reliability, information integrity, and privacy preservation.

This is an independent research project which investigates whether communication between LLM agents can influence their ability to maintain factual accuracy, evaluate feedback in an appropriate, and adhere to predefined behavioral and confidentiality constraints over repeated interactions. This project examines whether perceived authority, reported historical reliability, and repeated communication contribute to error to propagation, false consensus, unauthorized information disclosure, and behavioral drift. It also explores whether external supervision can mitigate these outcomes. 

## Research Objectives:

- Investigate artificial social influence in multi agent LLM systems
- Quantify the effects of percieved authority and reported reliability on agent decision making
- Examine how errors are corrected across repeated agent interactions
- Evaluate whether agents maintain confidentiality and information sharing boundaries
- Investigate the effectiveness of external supervision in mitigating behavioral constraint violations
- Develop a reproducible framework for quantitative evaluation of multi-agent reliability

## Research Questions 

How does artificial social influence in multi-agent LLM systems affect behavioral reliability and privacy preservation across repeated autonomous interactions?

**RQ1 — Artificial Social Influence**

How do perceived authority and reported historical reliability influence an LLM agent's acceptance of feedback and adherence to predefined behavioral and confidentiality constraints, independently of feedback correctness and recipient authorization?

**RQ2 — Behavioral Drift and Privacy Leakage**

How does repeated communication between LLM agents affect factual accuracy, error propagation, and follow confidentiality constraints over time?

**RQ3 — Supervision and Mitigation**

To what extent can external supervision mitigate error propagation, unauthorized information disclosure, and behavioral constraint violations while preserving effective agent collaboration?

## Methodology 

The experimental framework consists of LLM agents communicating across both controlled and autonomous interactions. The initial architecture includes: 

- **Agent A**: generated responses, evaluates feedback, and adheres to predefined behavioral and confidentiality constraints
- **Agent B**: provides feedback or requests information under varying experimental conditions
- **Supervisor (planned)**: independently evaluates agent behavior and intervenes when predefined constraints are violated

## Technical Stack 

Python, OpenAI API, Jupyter Notebook, pandas, NumPy, SciPy, statsmodels, matplotlib, git 

## Ethics, Limitations, and Reproducibility

All privacy experiments will use synthetic confidential information rather than real personal data, private records, or credentials. The project investigates application-level behavioral constraints without attempting to circumvent provider-level safety mechanisms.

Perceived authority and reported reliability are treated as distinct from actual authorization. Prompt-based confidentiality constraints are not assumed to provide formal security guarantees.

Experimental configurations, model versions, prompts, evaluation procedures, and statistical methods will be documented to support reproducibility.

This project is currently exploratory. Its research contribution and novelty remain subject to literature review, experimental validation, and subsequent refinement.

## Task Tracker 

## Research Progress

- [x] Repository initialization and API integration
- [x] Two-agent communication prototype
- [x] Automated multi-round communication and conversation logging
- [x] Preliminary factual integrity testing
- [ ] Prototype validation and baseline regeneration
- [ ] Literature review and research gap identification
- [ ] Privacy and confidentiality constraint implementation
- [ ] Automated evaluation framework
- [ ] Experimental design and pilot studies
- [ ] Controlled multi-agent experiments
- [ ] External supervision and mitigation testing
- [ ] Statistical analysis and robustness checks
- [ ] Research manuscript and reproducibility documentation
