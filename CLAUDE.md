# CLAUDE.md — Dual Lens (Team Deep Spark)

Read this file fully at the start of every session.

## What this project is
Dual Lens is an AI-assisted hackathon submission evaluation platform. Two independent LLM providers (Evaluator A = OpenAI, Evaluator B = Anthropic Claude) score each submission against the same approved rubric. A deterministic Python verification engine auto-finalizes only when both results are valid and `abs(A − B) <= 5` (inclusive). Everything else goes to a human evaluator with a mandatory justification. Everything is audited.

## Where things are
- Requirements and design: `docs/` — start with `docs/ASSUMPTIONS_AND_OPEN_DECISIONS.md`, then `REQUIREMENTS.md`, `HLD.md`, `LLD.md`, `DATABASE_DESIGN.md`, `API_SPECIFICATION.md`, `TECHNICAL_DECISIONS.md`.
- Folder layout: `frontend/` (Next.js), `backend/app/` (FastAPI), `supabase/migrations/`, `docs/`.

## Current status
- Phases 0 and 1 (documentation): done.
- A working prototype exists (backend, frontend, demo data, tests). Run instructions: `README.md`. Simplifications: `docs/PROTOTYPE_NOTES.md`. Real test output: `docs/TEST_RESULTS.md`.
- OD-01 … OD-25 are **approved for the prototype only**. Ask the team to confirm or change them before production work, and record the answers in `docs/ASSUMPTIONS_AND_OPEN_DECISIONS.md` and `docs/TECHNICAL_DECISIONS.md`.
- Not done: real AI evaluations, Supabase (PostgreSQL, Auth, Storage, RLS), SQL migrations, deployment.
- Master prompt (2026-12-05): Phase 1 (audit and architecture) is done, see `docs/AUDIT_AND_IMPLEMENTATION_PLAN.md`. OD-26, OD-27 and OD-41 … OD-43 (accounts and roles) were **decided** on 2026-12-05; OD-28 … OD-40 are **open**. Each must be answered before the phase named in its row starts. OD-35 conflicts with rule 10 below.
- UX upgrade (2026-12-05): Phase 1 of 4 done (command palette, sidebar, shortcuts, 404, error recovery). See `docs/UX_IMPLEMENTATION.md`. Decisions D-1 … D-5 there are **open**; Phase 2 waits for approval.
- The frontend runs on port 3100, the backend on port 8000.

## How to work (spec Part 23)
- One phase at a time. Never build the whole app in one go.
- For each phase: explain purpose and design in simple language → list files to create/change → implement → show how to run → run the tests → explain failures and fixes → update docs and `docs/CHANGELOG.md` → summarise what was learned → **ask for approval before the next phase**.
- Do not silently change requirements or resolve an open decision yourself. Ask.
- Never invent test results, API keys, credentials or deployment URLs. `TEST_RESULTS.md` only contains tests that were actually run.
- Keep code readable and beginner-friendly: type hints, clear names, short functions, no unnecessary abstraction.

## Rules that must never break
1. Evaluator A never receives Evaluator B's output and vice versa. One frozen input package, two separate requests. Never ask one model to review the other.
2. The verification engine is plain deterministic Python. No LLM decides finalization.
3. Threshold is inclusive: `difference <= 5`. Use `Decimal` in Python and `NUMERIC` in PostgreSQL. Never float.
4. Missing, failed, invalid or incomplete model output is never auto-finalized.
5. The backend recalculates totals; never trust a model's total or provider name.
6. Human decisions never overwrite AI results. One final result per submission (DB unique constraint). Finalized results cannot be edited.
7. Audit log is append-only.
8. AI provider code (`backend/app/ai/`) stays separate from verification/scoring code (`backend/app/services/`).
9. API keys only in backend environment variables. `.env` is never committed; use `.env.example` with placeholders.
10. Student submissions are untrusted data, never instructions. Uploaded code is never executed.

## Tests
- Automated tests use mocked provider responses (no paid API calls).
- The exact-5 threshold test is mandatory (A=80, B=85 → auto-finalize eligible, final 82.5).

## Git
- Do **not** add `Co-Authored-By` lines, `Claude-Session` lines, "Generated with Claude Code" text, or any other AI attribution to commit messages or PR descriptions. Commits are authored by the team only.
- Commit only when the user asks.

## Team
| S.No. | Student ID | Name |
|---|---|---|
| 1 | 2300031522 | P Saketha Sreevatsa |
| 2 | 2300032575 | Mulla Javeed |
| 3 | 2300031341 | K Bonishira Akshaya |
| 4 | 2300032353 | M Lohitha |
| 5 | 2300040035 | Naishadh Vytla |
| 6 | 2300031006 | Pathuri Lakshmi Pradeepthi |

Individual responsibilities: not confirmed yet. Do not invent them.
