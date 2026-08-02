## Live tool

[Open the vendor RFP scoring tool]https://anthonycm.github.io/Assignment_4A/

If the live link is ever down, download `[filename].html` from this repo
and open it directly in any browser. No install or server required.

# EDR Vendor RFP Fit Scoring Tool

A single-file HTML tool for scoring EDR (endpoint security) vendor RFP responses against a weighted rubric, built for a real vendor decision among SentryPoint Security, NorthGuard Endpoint, and VantageShield Enterprise Security.

## What it does

Enter a vendor's RFP details and the tool produces a live fit score and recommendation:

- **SOC 2 Type II is a hard gate.** If it is not checked, the vendor is immediately marked Disqualified and no weighted score is calculated, regardless of how strong its other numbers are.
- If SOC 2 Type II is checked, the tool calculates a weighted composite score out of 100 across six other categories:
  - SLA critical response time, 25%
  - Gaming floor kiosk compatibility, 20%
  - Cost per endpoint per year, 15%
  - Deployment timeline, 15%
  - Support hours, 10%
  - Uptime guarantee, 10%
  - FedRAMP authorization, 5% bonus
- A per-category breakdown table shows the input, weight, subscore, and weighted points for each category so the total is checkable by hand.
- The composite score maps to a tier: 80 and above is Strong Fit, 60 to 79 is Consider with Conditions, below 60 is Not Recommended. Disqualified is visually distinct from Not Recommended since it means the vendor was gated out, not just scored poorly.
- Three preset buttons load the SentryPoint, NorthGuard, and VantageShield RFP profiles for quick testing, and a reset button clears all fields.

## How to open it

No server, build step, or install required. Just open [edr_vendor_rfp_fit_scoring_tool.html](edr_vendor_rfp_fit_scoring_tool.html) directly in a web browser, for example by double-clicking the file or dragging it into a browser window.

## Repository contents

- `edr_vendor_rfp_fit_scoring_tool.html`, the scoring tool itself
- `EDR_Vendor_Comparison_and_Rubric.docx`, the source vendor comparison and draft rubric the tool is based on
- `vendor_notes_sentrypoint.txt`, `vendor_notes_northguard.txt`, `vendor_notes_vantageshield.txt`, raw per-vendor RFP notes
- `my_criteria_rough_notes.txt`, the original unweighted decision criteria notes
- `grasp-briefs/`, the GRASP briefs for each build stage
- `reflection.md`, placeholder for a written reflection on the process
