# PodFlow Evaluation

An evaluation of PodFlow’s grounded artifact chat across 40 questions and five public reinforcement learning resources.

[Explore the interactive report](https://tanish-sarkar.github.io/podflow-evaluation/) · [View the PDF report](https://drive.google.com/file/d/11_mYSmXFD0z91M8MxRMDehlSIq0kRkex/view?usp=sharing) · [PodFlow repository](https://github.com/Tanish-Sarkar/PodFlow) · [Open PodFlow](https://podflow-tau.vercel.app)

## What is PodFlow?

PodFlow turns saved web pages and documents into versioned knowledge artifacts. Users can attach artifact versions to a conversation and ask questions grounded in the selected research, with citations to supporting evidence.

## Evaluation scope

The evaluation used 40 questions across five public resources about reinforcement learning environments and agents. It covered overview, direct, detail, synthesis, insufficient-evidence, and partially answerable questions.

Each question used a fresh conversation and a defined source scope. The test exercised PodFlow’s API, retrieval, evidence assessment, answer generation, citations, and persistence using an isolated PostgreSQL database and fixture authentication.

## Results

| Measure | Local Phi-4 Mini | Groq Qwen 3.8 27B |
| --- | ---: | ---: |
| Expected response behavior | 7 / 40 (17.5%) | 24 / 40 (60%) |
| Completed turns | 40 / 40 | 35 / 40 |
| Completed-turn latency, P50 | 27.5 s | 21.3 s |
| Completed-turn latency, P95 | 39.0 s | 34.7 s |
| Synthesis questions correctly answered | 0 / 5 | 0 / 5 |

Expected response behavior measures whether the system answered, abstained, or gave a partial answer as required by the question. The Groq result includes five provider-limited failures in its 40-question denominator.

Both configurations struggled with questions requiring evidence from multiple sources. The runs used different embedding paths and evidence judges, so the results do not isolate the effect of the answer model.

The signed-in production workspace and browser UI were outside this evaluation. Retrieval and citation metrics also have smaller sample sizes than the full question set.

Explore the interactive report for the methodology, question-level results, metric definitions, and limitations.

## Run the report locally

This repository contains a static website. Open `index.html` in a browser, or serve the directory with any static file server.

The report uses HTML, CSS, and JavaScript. It does not require the PodFlow backend to display the evaluation.

## Evaluation data

The golden dataset and machine-readable results are maintained in the main PodFlow repository:

- [Golden question set](https://github.com/Tanish-Sarkar/PodFlow/blob/main/docs/evals/rl-environments-golden-v1.json)
- [Full evaluation results](https://github.com/Tanish-Sarkar/PodFlow/blob/main/docs/evals/rl-eval-final.json)
- [Report and methodology](https://github.com/Tanish-Sarkar/PodFlow/blob/main/reports/rl-evaluation/report.md)
