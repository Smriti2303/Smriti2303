![Smriti Mahajan — software portfolio: business automation, document intelligence and data quality](assets/profile-banner.png)

# Smriti Mahajan

I build software around a practical question: **how can teams make routine work easier to verify, not merely easier to automate?** My portfolio spans full-stack applications, local document search, data quality, business-rule simulation, and automation evidence.

[Portfolio website](https://smriti2303.github.io/smriti-portfolio) · [LinkedIn](https://www.linkedin.com/in/smriti-mahajan-a22315256/) · [Project repositories](https://github.com/Smriti2303?tab=repositories)

## Featured work

### [PolicyDesk](https://github.com/Smriti2303/PolicyDesk) — Document intelligence

Search policies, inspect supporting passages, and open source pages with citations. The full local application adds document uploads, indexing, account-scoped search, and optional model integration.

[**Open live browser demo**](https://smriti2303.github.io/PolicyDesk/) · [Architecture](https://github.com/Smriti2303/PolicyDesk/blob/main/docs/architecture.md)

[![PolicyDesk interface with fictional policy sources and answer evidence](https://raw.githubusercontent.com/Smriti2303/PolicyDesk/main/docs/images/policydesk-overview.png)](https://github.com/Smriti2303/PolicyDesk)

### Business automation collection

Four complementary projects explore different parts of trustworthy operational workflows. Each is independently runnable; they are not presented as a connected production system.

| Project | Business problem | Evidence |
| --- | --- | --- |
| [PolicyDesk](https://github.com/Smriti2303/PolicyDesk) | Finding answers in long policy documents | Page-level citation and source inspection |
| [SheetGate](https://github.com/Smriti2303/SheetGate) | Defective spreadsheet imports | Rule failures, numeric reconciliation, reviewed exports |
| [RuleShift](https://github.com/Smriti2303/RuleShift) | Unclear effects of policy changes | Before/after replay, source mapping, dependency review |
| [FlowWitness](https://github.com/Smriti2303/FlowWitness) | Automation success messages without enough evidence | Missing/duplicate ID detection, timeline and hash checks |

<table>
<tr>
<td width="50%">
<a href="https://github.com/Smriti2303/SheetGate"><img src="https://raw.githubusercontent.com/Smriti2303/SheetGate/main/docs/screenshots/overview.png" alt="SheetGate dashboard with 32 input records, 25 accepted and 7 rejected"></a>
<p><strong><a href="https://github.com/Smriti2303/SheetGate">SheetGate</a></strong> · Spreadsheet preflight</p>
<a href="https://github.com/Smriti2303/SheetGate/actions/workflows/tests.yml"><img src="https://github.com/Smriti2303/SheetGate/actions/workflows/tests.yml/badge.svg" alt="SheetGate automated tests"></a>
</td>
<td width="50%">
<a href="https://github.com/Smriti2303/RuleShift"><img src="https://raw.githubusercontent.com/Smriti2303/RuleShift/main/docs/screenshots/overview.png" alt="RuleShift dashboard comparing approval thresholds and showing seven changed decisions"></a>
<p><strong><a href="https://github.com/Smriti2303/RuleShift">RuleShift</a></strong> · Policy impact replay</p>
<a href="https://github.com/Smriti2303/RuleShift/actions/workflows/tests.yml"><img src="https://github.com/Smriti2303/RuleShift/actions/workflows/tests.yml/badge.svg" alt="RuleShift automated tests"></a>
</td>
</tr>
<tr>
<td width="50%">
<a href="https://github.com/Smriti2303/FlowWitness"><img src="https://raw.githubusercontent.com/Smriti2303/FlowWitness/main/docs/screenshots/overview.png" alt="FlowWitness dashboard showing 27 verified IDs out of 30 source records and reconciliation exceptions"></a>
<p><strong><a href="https://github.com/Smriti2303/FlowWitness">FlowWitness</a></strong> · Automation evidence</p>
<a href="https://github.com/Smriti2303/FlowWitness/actions/workflows/tests.yml"><img src="https://github.com/Smriti2303/FlowWitness/actions/workflows/tests.yml/badge.svg" alt="FlowWitness automated tests"></a>
</td>
<td width="50%">
<h3>Explore the evidence</h3>
<p>The three new applications include Python APIs, responsive interfaces, fictional sample datasets, local run history, tests, and report exports.</p>
<ul>
<li><a href="https://github.com/Smriti2303/SheetGate/tree/main/docs/screenshots">SheetGate screen gallery</a></li>
<li><a href="https://github.com/Smriti2303/RuleShift/tree/main/docs/screenshots">RuleShift screen gallery</a></li>
<li><a href="https://github.com/Smriti2303/FlowWitness/tree/main/docs/screenshots">FlowWitness screen gallery</a></li>
</ul>
<p>Start with the individual project README files for installation and reproducible examples.</p>
</td>
</tr>
</table>

## Measurable demo results

![Computed demo results: SheetGate 25 accepted and 7 rejected of 32 rows; RuleShift 7 changed, 8 unchanged and 1 unverified of 16 requests; FlowWitness 27 unique matches of 30 source rows](assets/demo-evidence.png)

These numbers are computed from synthetic inputs. They demonstrate the behavior of the applications, not savings, deployed customer usage or production accuracy. All 24 backend tests passed, and the automated browser capture workflows ran successfully for the three projects.

## Technical skills demonstrated in projects

| Area | Technologies and approaches | Example |
| --- | --- | --- |
| Backend & APIs | Python, FastAPI, REST, input validation | [SheetGate](https://github.com/Smriti2303/SheetGate) |
| Frontend development | HTML, CSS, JavaScript, responsive dashboards | [RuleShift](https://github.com/Smriti2303/RuleShift) |
| AI / local document retrieval | RAG, local LLM integration, Ollama, FAISS | [PDF Query Chatbot](https://github.com/Smriti2303/pdf-query-chatbot), [Offline PDF Chatbot](https://github.com/Smriti2303/offline-pdf-chatbot) |
| Data & databases | SQLite, CSV/XLSX parsing, Oracle, reconciliation | [FlowWitness](https://github.com/Smriti2303/FlowWitness), [IT Asset Management](https://github.com/Smriti2303/IT-Asset-Management-system) |
| Delivery & testing | Docker configuration, GitHub Actions, unit tests, Playwright screenshot automation | [SheetGate CI](https://github.com/Smriti2303/SheetGate/actions), [Docker](https://github.com/Smriti2303/Docker) |

I focus on clear interfaces, explicit business logic, reproducible demos, source-grounded answers, and evidence that can be inspected independently. I am particularly interested in projects involving data-heavy dashboards, document workflows, and business process automation.

## More projects

<details>
<summary><strong>Document search and local AI experiments</strong></summary>

- [PDF Query Chatbot](https://github.com/Smriti2303/pdf-query-chatbot) — Streamlit, local retrieval, FAISS and document question answering.
- [Offline PDF Chatbot](https://github.com/Smriti2303/offline-pdf-chatbot) — FastAPI, ChromaDB and Ollama experiment.
- [PDF Chatbot with Ollama](https://github.com/Smriti2303/PDF_chatbot-ollama-)
- [ChatPDF trial](https://github.com/Smriti2303/chatpdf-trial)
- [AI Trends 2025](https://github.com/Smriti2303/AITrends2025)

</details>

<details>
<summary><strong>Business applications and web development</strong></summary>

- [IT Asset Management System](https://github.com/Smriti2303/IT-Asset-Management-system) — asset lifecycle, categorization and complaint tracking; PHP and Oracle.
- [Metro Navigation Application](https://github.com/Smriti2303/Metro-Navigation-Application) — Streamlit route and fare interface.
- [E-commerce project](https://github.com/Smriti2303/E-commerce-project)
- [HealthcareHub](https://github.com/Smriti2303/HealthcareHub)
- [Smiirestro](https://github.com/Smriti2303/Smiirestro)
- [Explore Space](https://github.com/Smriti2303/explore-space-app)
- [Personal portfolio website](https://github.com/Smriti2303/smriti-portfolio)

</details>

<details>
<summary><strong>Developer tooling, automation and experiments</strong></summary>

- [FastAPI](https://github.com/Smriti2303/Fast-API)
- [DevOps](https://github.com/Smriti2303/Devops)
- [Docker](https://github.com/Smriti2303/Docker)
- [Python YAML project](https://github.com/Smriti2303/Python-YAML-Project)
- [Test automation](https://github.com/Smriti2303/test-automation-s)
- [Bakery Docker project](https://github.com/Smriti2303/bakery-docker-project)
- [Computer vision starter kit](https://github.com/Smriti2303/DS-vision-project)
- [LeetCode / DSA](https://github.com/Smriti2303/leetcode-dsa)

</details>

## Contact

For software development, automation, dashboards and document intelligence collaborations, connect via [LinkedIn](https://www.linkedin.com/in/smriti-mahajan-a22315256/) or view the [portfolio website](https://smriti2303.github.io/smriti-portfolio).

