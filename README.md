# Agentic DevOps (MVP)

Local-first tool that analyzes a Python backend repo (FastAPI/Django), generates CI/CD artifacts for GitHub Actions + Docker + VPS deploy via SSH, validates artifacts locally, and prepares for PR-based delivery.

## Commands

- `devops-agent analyze <repo_ref>`
- `devops-agent plan <repo_ref> [--use-llm]`
- `devops-agent generate <repo_ref> [--use-llm]`
- `devops-agent validate <repo_ref> [--use-llm]`
- `devops-agent pr <repo_ref> [--use-llm] [--min-confidence 0.65] [--dry-run]`

`repo_ref` can be a local path or a Git URL.

## Sprint status

- Contracts locked in Pydantic
- Deterministic repo detector implemented
- Template-first rendering implemented
- YAML + Docker validation implemented
- PR automation implemented (branch/commit/push + GitHub PR API)
- Ollama planner integration with strict schema validation + fallback
- Reviewer findings + confidence scoring for PR gating
