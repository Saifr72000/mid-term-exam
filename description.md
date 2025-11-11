# Mid-Term Exam

## Sustainability Audit Paper

### Summary

- **Weight:** 40% of final grade
- **Grading:** Letter grade (A–F)
- **Delivery:** Inspera
- **Deadline:** 17 November ([course page](https://www.ntnu.edu/studies/courses/IDG3000#tab=omEksamen))

---

### Goal

Write an academic paper that audits all municipal websites in one Norwegian county (fylke).

Your paper must:

- Evaluate performance and carbon footprint of these websites.
- Check if they use green hosting (renewable energy).
- Connect your findings to learning outcomes from Lectures 1–5. This may include:
  - Metrics and profiling
  - Auditing and reproducibility
  - Architectures and hosting tradeoffs
  - Transparency tools
  - Sustainability guidelines

---

### What you must do

- Select one of the “fylke”s from the list we used for Oblig 2 (hopefully the same one matching the municipality you analysed in Oblig 2).
- Audit **every municipality website** in that fylke:
  - Use your Oblig 2 script. Consider improving your script to be able to add checks for green hosting (Green Web Check API) and detect `carbon.txt` if present.
  - Collect all the metrics needed for the analysis (same as the script) and any other additional metric.  
    Examples: page weight, requests, JS bytes, CO₂ estimates (OneByte + SWD models).
  - Check hosting sustainability: use Green Web Check and Green Web Directory; document evidence (screenshots, API results).
- Write a short academic paper in **ACM format** using **Overleaf**.

---

### Paper structure

- **Abstract (150–250 words):** What you did, why, how, and main findings.
- **Introduction:** Why sustainable web matters; your research question.
- **Related Work / Background:** Brief mention of WSG, green hosting, and sustainability audits.
- **Method:** How you audited (tools, scripts, models, hosting checks).
- **Results:** Key metrics (tables, graphs).
- **Discussion:** What the results mean; link to Lectures 1–5 concepts.
- **Conclusion:** Main takeaways and recommendations.

---

### Deliverables

- **Paper:** PDF exported from Overleaf (ACM format).
- **Evidence folder:** All audit files (Lighthouse JSONs, spreadsheets, hosting check results).
- **Repro instructions:** How to run your script and regenerate results.

---

### Length

- **Paper:** up to 6 pages (excluding references).
- **Evidence:** Complete but concise.

---

### Grading (A–F)

- Clarity and structure of the paper.
- Correctness and completeness of metrics and hosting checks.
- Quality of analysis (discussion linked to Lectures 1–5).
- Use of evidence (tables, graphs, reproducibility).
- Academic writing quality (language, references, formatting).

---

### Tools you may use

- Lighthouse CLI (cold runs).
- `@tgwf/co2` for CO₂ estimates.
- Green Web Check, `carbon.txt`, Green Web Directory.
- Your own scripts from Oblig 2.

---

### Inspiration

You may read the following paper for methodology, structure and inspiration:

> Król, Karol. 2025. "Sustainability Audit of University Websites in Poland: Analysing Carbon Footprint and Sustainable Design Conformity" _Applied Sciences_ 15, no. 15: 8666.  
> <https://doi.org/10.3390/app15158666>

> _Note:_ MDPI is not considered a top-tier publisher, but the paper is useful for process and ideas.
