# TTB Label Verification

[![CI](https://github.com/thisisyoussef/ttb-label-verification/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thisisyoussef/ttb-label-verification/actions/workflows/ci.yml)

A prototype for reviewing alcohol labels against Certificate of Label Approval (COLA) applications. A reviewer has to find details such as alcohol content, net contents, and the government warning in label images, then check them against the application and applicable rules. The prototype puts the declared values, extracted text, and check results side by side so the reviewer can make the final decision.

**[Try the live demo](https://ttb-label-verification-production-f17b.up.railway.app/)**

Use either prototype sign-in button. Open **Toolbench → Samples**, load a label, then select **Verify Label**. Expand a result row to see the evidence behind it. For batch review, open **Toolbench → Actions → Open batch review** to try the CSV and image intake. [Evaluator guide](docs/EVALUATOR_GUIDE.md)

## Architecture

```mermaid
flowchart TD
    UI["React review UI"] --> API["Express review API"]
    API --> OCR["Tesseract OCR"]
    API --> VLM["Vision model extraction"]
    API --> OCV["Targeted read of the government warning"]
    OCR --> Merge["Reconcile extracted fields"]
    VLM --> Merge
    Merge --> Rules["TypeScript field and cross-field rules"]
    OCV --> Rules
    API -->|Declared application fields| Rules
    Rules --> Report["Verification report with field evidence"]
    Report --> Reviewer["Reviewer inspects evidence and decides"]
```

The review API runs OCR, vision extraction, and a targeted warning read in parallel. The reconciler combines evidence field by field. The report builder compares that evidence with the application, applies rules, and rolls the checks up into a recommendation. Single-label and batch review use the same report pipeline. [Extraction orchestration](src/server/llm/llm-trace.ts) · [Report builder](src/server/review/review-report.ts) · [Regulatory mapping](docs/REGULATORY_MAPPING.md)

## Evaluation

The April 17, 2026 cloud run scored **27/28 under the rubric**, with **18 review referrals**. The corpus contains 28 public COLA records, each with an expected verdict of `approve`. The rubric counts either `approve` or `review` as a match for expected `approve`, and requires `reject` for expected `reject`. The output counts below show how often the system made a recommendation without a review referral. [Corpus CSV](evals/batch/cola-cloud/cola-cloud-all.csv) · [Scoring rule](scripts/evals/remote-eval.ts#L371-L374)

| Rubric matches | Approve | Review | Reject | Mean latency | p95 latency |
| --- | --- | --- | --- | --- | --- |
| 27/28 | 9 | 18 | 1 | 5.2 s | 9.5 s |

The lone rejection had a failed government-warning check. The run log includes each verdict, latency, and flagged check. [Cloud run log](docs/evals/2026-04-17-cola-cloud-all-production-run.txt) · [Full eval results](docs/EVAL_RESULTS.md#3-artifact-backed-2026-04-17-single-label-sweep)

To rerun the same corpus against your running API and its configured model, use:

```bash
BASE_URL=http://127.0.0.1:8787 npx tsx scripts/evals/remote-eval.ts --slice=cola-cloud-all
```

## Run locally

Use Node.js 20.19+ on the 20.x line, or Node.js 22.12+, npm, and Tesseract with English data. Install Tesseract with `brew install tesseract` on macOS or `sudo apt-get install tesseract-ocr tesseract-ocr-eng` on Debian or Ubuntu.

```bash
git clone https://github.com/thisisyoussef/ttb-label-verification.git
cd ttb-label-verification
npm ci
cp .env.example .env
```

Set `GEMINI_API_KEY` in `.env` for cloud extraction, then run:

```bash
npm run dev
```

Open the UI at <http://127.0.0.1:5176>. The API listens on port 8787, with liveness at `/api/health` and provider mode at `/api/capabilities`. The local option uses Ollama with `qwen2.5vl:3b`. See the setup guide for local provider settings and how to constrain outbound access. [Environment template](.env.example) · [Ollama setup](docs/process/RAILWAY_OLLAMA_SETUP.md)

## Tests and CI

```bash
npm test
npm run lint
npm run eval:golden
npm run typecheck
npm run build
```

Vitest covers validators, API contracts, and review flows. The golden eval command validates the manifests and runs fixture-backed single-label and batch evals with no model credentials. GitHub Actions runs these checks on pull requests and on pushes to `main` and `production`. [Pipeline tests](src/server/review/review-pipeline.e2e.test.ts) · [Golden evals](evals/llm) · [CI runs](https://github.com/thisisyoussef/ttb-label-verification/actions/workflows/ci.yml)

## Design decisions and tradeoffs

- **Keep model output at the evidence boundary.** Typed extraction feeds deterministic comparisons and verdict rules. An optional resolver can move eligible field checks from `review` to `pass`. Blocker failures stay subject to the rule engine. The reviewer sees uncertain reads and decides how to proceed. [Report builder](src/server/review/review-report.ts)
- **Show the first report before refining.** The intake can stream an OCR preview. After the first report, the client can request a second pass for eligible rows, then merge improved evidence as it arrives. This keeps the extra model call off the first-result path. [OCR preview](src/client/useOcrPreview.ts) · [Refine flow](src/client/useRefineReview.ts)
- **Give the government warning a separate read.** Small print and wraparound text can make whole-label extraction unreliable. The warning path can compare the general extraction with targeted OCR evidence and refer uncertain reads for review. [Warning checks](docs/GOVERNMENT_WARNING.md) · [Observed failure cases](docs/EVAL_RESULTS.md#4-recurring-false-reject-families)

## What’s next

Expand the existing negative-case slice with labeled warning defects and low-quality images. Report false approvals, false rejections, and review referrals separately, alongside p95 latency, so it is clear what each change does to reviewer workload. [Negative fixtures](evals/batch/cola-cloud/supplemental-negative-reject.csv) · [Eval runner](scripts/evals/remote-eval.ts)

[MIT License](LICENSE)
