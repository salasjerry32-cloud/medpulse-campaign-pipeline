# medpulse-campaign-pipeline
AI-assisted B2B marketing campaign workflow with human-in-the-loop QA and ROI tracking.
# Project 1: AI-Assisted Campaign Pipeline (MedPulse RCM)

A Marketing Operations portfolio project demonstrating how one structured B2B campaign brief can be turned into multi-channel drafts (Email, LinkedIn, Sales Follow-Up) and A/B test hypotheses using AI—with a mandatory **Human QA Gate** and documented time-saved ROI.

## Workflow Architecture
1. **Trigger:** Structured campaign row in `data/medpulse_campaigns.json` (`Status = Ready for Draft`).
2. **AI Engine:** Google AI Studio / Gemini generates segmented copy using `prompts/campaign_prompt.md`.
3. **Human QA Gate:** 5-point compliance & brand-voice checklist blocks approval until verified.
4. **Output:** Ready-to-stage Email, LinkedIn, Sales snippet, and 2 A/B test hypotheses.

## Proof / ROI Summary (Baseline vs. Automated + QA)
| Task | Manual Baseline | Automated + QA | Time Saved |
| :--- | :--- | :--- | :--- |
| Brief Intake & UTM Setup | 15m | 3m | 80% |
| Segment Tailoring & Multi-Channel Copy | 50m | 9m | 82% |
| Compliance & Brand Voice QA | 20m | 7m | 65% |
| Draft Staging & Handoff | 15m | 5m | 67% |
| **Total Cycle Time** | **100m** | **24m** | **76% Reduction** |

## Repository Structure
- `data/medpulse_campaigns.json` — Fictional B2B healthcare campaign dataset (3 rows).
- `prompts/campaign_prompt.md` — Grounded Gemini system prompt & Human QA checklist.
