# OSINT Self-Audit

A digital footprint assessment of my own online presence, using only public, open-source information.
Completed as part of the VirtualWorks Ethical Hacking Internship (OSINT practice).

**Author:** Maryam Batool  
**Date:** 22 December 2026

## Tools and methods

| Phase | Tool |
|---|---|
| Search dorking | Google (`site:`, `filetype:`, `intitle:`) |
| Breach check | Have I Been Pwned |
| Username enumeration | WhatsMyName |
| Metadata analysis | ExifTool |

## Key results

- 8 findings recorded, including one rated **High**: an indexed PDF résumé exposing contact details and home city
- No breaches found for the checked email address on Have I Been Pwned
- One confirmed username match on WhatsMyName (GitHub)
- The inspected image was a screenshot and contained no GPS or camera metadata

## Contents

- [`OSINT_Investigation_Report.pdf`](OSINT_Investigation_Report.pdf): full report with risk ratings and recommendations
- [`evidence/`](evidence): supporting screenshots

## Ethics and privacy

This was a self-investigation. No accounts were accessed, no passwords were tried and nobody was contacted.
Sensitive details and other people's photos have been redacted or blurred.
