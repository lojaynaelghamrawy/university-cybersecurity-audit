# University Cybersecurity Audit Checklist (BINF 711, Winter 2026)

An interactive, bilingual (English / العربية) cybersecurity audit checklist for a university client.

- **40 checklist items**, 10 per team member, across 6 functional domains
- Each item has: domain, exact control reference (NIST CSF 2.0 + NIST SP 800-53 Rev. 5 + ISO/IEC 27001:2022 Annex A), audit question, action items, risk/severity, urgency rank (1–5), remediation timeline, justification, rank rationale, why/how, responsible stakeholder, evidence required, status and a verified link
- Live filters (member, domain, risk, urgency rank, status, search), completed items auto-hide, pop-up official control text, dashboard, auto-sorted action plan (CSV / copy / print), English ↔ Arabic with right-to-left layout

## Run it
Open `index.html` in any browser. It is a single self-contained file with no server or install. Progress is saved in the browser's local storage. Use **Action plan → Export audit session** to move it to another laptop.

## Publish on GitHub Pages
1. Create a public repository and upload `index.html` (plus this README and the Excel file).
2. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
3. After about a minute, the checklist is live at `https://<your-username>.github.io/<repo-name>/`.

## Files
- `index.html`: interactive checklist (the 5% bonus deliverable)
- `Cybersecurity_Audit_Checklist_v3.xlsx`: spreadsheet version with User Guide, checklist, Prioritized Action Item, Dashboard and Arabic sheets

## Sources
- NIST CSF 2.0: https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf
- NIST SP 800-53 Rev. 5: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
- ISO/IEC 27001:2022: https://www.iso.org/standard/27001
- Control text was taken from NIST's official OSCAL catalogs: https://github.com/usnistgov/oscal-content
