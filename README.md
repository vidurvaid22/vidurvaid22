![Vidur Vaid · Software Engineering and Applied AI](assets/vidur.svg)

<p align="center"><a href="assets/resume.pdf"><strong>Resume</strong></a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/vidur-vaid-94142622b/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp; <a href="#portfolio"><strong>Portfolio</strong></a></p>

![Wolters Kluwer · Financial & Corporate Compliance](assets/wk.svg)

**Data Science Intern** &nbsp; / &nbsp; New York &nbsp; / &nbsp; 5 months

### Multi-Agent Architecture for Regulatory Change Management

**I orchestrated three LLM agents powered by Gemini 2.5 Pro** to extract, tag and map regulatory provisions from unstructured PDFs to a database of **roughly 850,000 client-relevant records**.

A filing can amend a subsection, cite its parent rule and reference several other provisions, all in one paragraph. The database often describes those same rules differently. I structured the handoffs between agents so each provision retained its place in the rule hierarchy and its role in the filing through matching and review.

![Three Gemini 2.5 Pro agents with Python, FastAPI and MCP, Streamlit for audit and review, Polars for data processing and SQLite for reference records](assets/branches.svg)

- **Extract and tag.** I converted unstructured PDFs into a parent filing record and linked rule records. The parent captured update type, filing and release dates, material change, document type, document ID and industry. For each provision, I preserved the section hierarchy and distinguished amendments from references.
- **Resolve citations.** Using Python, Polars and SQLite, I matched provisions by regulatory code, section and subsection before ranking candidates by title. That kept a similar title from outweighing a conflicting section number.
- **Make decisions auditable.** I built a Streamlit review interface so reviewers could compare the extracted citation with the proposed database match, inspect why a rule was excluded and check rule coverage for each filing.

<a name="portfolio" id="portfolio"></a>

![Featured builds](assets/projects.svg)

[![Repo-Aware Bug Fixer](assets/fixer.svg)](https://github.com/vidurvaid22/repo-aware-bug-fixer)

A pricing function added the quantity to the unit price. Three items at seven each came out to **10 instead of 21**. My agent reproduced the failure in Docker, proposed a patch with a local Qwen model and reran the tests before asking for approval.

```diff
-    return price + quantity
+    return price * quantity
```

The agent verified **3 of 3 repairs** in a controlled demo where each issue named the target file and function. [Inspect the draft PR](https://github.com/vidurvaid22/repo-aware-bug-fixer-demo/pull/4) · [Read the benchmark](https://github.com/vidurvaid22/repo-aware-bug-fixer/blob/main/docs/benchmarks.md)

[![PaperBull](assets/paper.svg)](https://github.com/vidurvaid22/paperbull)

Research a stock, inspect the inputs behind its score and place a simulated trade with **$100,000 in virtual funds**. I built the React interface and FastAPI backend, with PostgreSQL keeping positions and trade history intact across restarts.

[See the trading dashboard](https://github.com/vidurvaid22/paperbull/blob/main/docs/images/paper-trading.png) · [Run it locally](https://github.com/vidurvaid22/paperbull#quick-start)

[![GitWrapped](assets/wrapped.svg)](https://github.com/vidurvaid22/gitwrapped)

Which repository got most of your attention this year? Enter a GitHub username to explore an interactive annual recap and export a shareable card. I built it with Next.js, TypeScript and GitHub’s GraphQL API.

**[Try GitWrapped ↗](https://gitwrapped-sepia.vercel.app/)**

![Earlier Experience & Education](assets/background.svg)

### Solytics Partners · Software Engineering Intern

- Improved data processing efficiency by **22%** by moving Pandas ETL workflows to distributed PySpark pipelines.
- Increased frontend test coverage by **36%** with Jest tests for React rendering, state changes and asynchronous API calls.

### Rutgers University · IT Support Analyst

Provided technical support and troubleshooting for the IPO Surplus team.

### Education

**Rutgers University–New Brunswick** · May 2026  
B.A. in Computer Science · Minor in Economics
