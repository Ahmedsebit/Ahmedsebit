<p align="center">
  <a href="https://ahmedsebit.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
      <img src="assets/header-light.svg" alt="Ahmed Yusuf Sebit: Senior Applied Researcher & GenAI Engineer" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ahmedsebit.github.io"><img src="https://img.shields.io/badge/Website-ahmedsebit.github.io-0d1b36?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://ahmedsebit.github.io/documents/Ahmed_Yusuf_Sebit_CV.pdf"><img src="https://img.shields.io/badge/CV-PDF-1f5f99?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="CV"></a>
  <a href="https://ahmedsebit.github.io/engineering/cost-efficient-judge/"><img src="https://img.shields.io/badge/Paper-MSJAR%20Vol.%2023%20(first%20author)-1f5f99?style=flat-square&logo=bookstack&logoColor=white" alt="Paper"></a>
  <a href="https://www.linkedin.com/in/ahmedamedy"><img src="https://img.shields.io/badge/LinkedIn-ahmedamedy-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ahmedamedy@gmail.com"><img src="https://img.shields.io/badge/Email-ahmedamedy%40gmail.com-0d1b36?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

From 2022 to 2026 I built production GenAI for Outlook at Microsoft: agent orchestration, retrieval-grounded generation, safety review, and multi-judge LLM evaluation. Before that, 5+ years of backend engineering at Safaricom, Lori Systems, BRCK and Open Gazettes. I care about AI systems whose quality and safety are **measured, not assumed**.

## Now

- 📄 Just published three working papers from my [Personal Search Agent Lab](https://github.com/Ahmedsebit/personal_search_agent_lab), with all code and evidence archived on Zenodo ([doi:10.5281/zenodo.25783496](https://doi.org/10.5281/zenodo.25783496))
- 🔬 Next: blind human audits of the benchmark's machine-made labels, and an independent paraphrase set written by people
- ✍️ Writing up a judge-based study of personalised relevance in email drafting
- 🧭 Designing E012, a preregistered study of proactive search: what to surface before someone asks

## Selected work

**Research**
- 📄 **[Cost-Efficient LLM-as-a-Judge](https://ahmedsebit.github.io/engineering/cost-efficient-judge/)**: predicts section-level user edits instead of scoring drafts. **83%** agreement with real edits, **82%** fewer tokens, at most **3** LLM calls per evaluation. *First author, MSJAR Vol. 23.*
- 🔬 **[Personal Search Agent Lab](https://github.com/Ahmedsebit/personal_search_agent_lab)**: 9 preregistered retrieval experiments with pass marks frozen before results, and three working papers ([![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25783496.svg)](https://doi.org/10.5281/zenodo.25783496)):
  - **[Gates Before Results](https://ahmedsebit.github.io/research/gates-before-results/)**: an engine, not the author, decides whether a change is adopted. Most stages raised the average; none after the baseline was adopted.
  - **[A Synthetic Personal-Search Benchmark That Publishes Its Own Audit](https://ahmedsebit.github.io/research/synthetic-benchmark-audit/)**: what the benchmark can't measure, and why machine-made labels failed before human review.
  - **[Paraphrase Twins](https://ahmedsebit.github.io/research/paraphrase-twins/)**: dense retrieval cut the wording gap **0.664 → 0.157**, but every neural stage lowered the wording that already worked.
- 📊 *Fair and Diverse Top-k Ranking under Exact Exposure Constraints*: co-author, MSJAR 2026.

**Production (Microsoft)**
- ✉️ **[Outlook AI drafting](https://ahmedsebit.github.io/engineering/outlook-ai-drafting/)**: agent orchestration, retrieval-grounded generation, and safety review with conditional regeneration.
- ⚖️ **[Multi-judge evaluation](https://ahmedsebit.github.io/engineering/llm-as-a-judge/)** across 25 quality and safety dimensions; **+6.5% NDCG@10** from reranking in Outlook search (significant, 800 queries per arm).
- 🛡️ Inventor on a filed patent application on prompt-injection prevention.

**Open source**
- [`llm_as_a_judge_email`](https://github.com/Ahmedsebit/llm_as_a_judge_email): grounded LLM-as-a-Judge for emails, returning ship / revise / block with reasons
- [`agree-kw-demo`](https://github.com/Ahmedsebit/agree-kw-demo): runtime permission revocation and enforcement for AI agents
- [`search_agent_mini_projects`](https://github.com/Ahmedsebit/search_agent_mini_projects): BM25, fusion, reranking and layered judges, rebuilt small enough to copy

## Latest writing

<!-- BLOG-POST-LIST:START -->
- [What judge fidelity measures (and what it doesn't)](https://ahmedsebit.github.io/journal/what-judge-fidelity-measures/)
- [Why predict edits instead of scoring drafts](https://ahmedsebit.github.io/journal/why-predict-edits/)
- [AI Safety & Robustness: safety checks that actually run](https://ahmedsebit.github.io/research/ai-safety/)
- [LLM Evaluation: how should judges be designed, composed, and trusted?](https://ahmedsebit.github.io/research/llm-evaluation/)
- [Personalised AI Systems: serving the user as they are now](https://ahmedsebit.github.io/research/personalised-ai/)<!-- BLOG-POST-LIST:END -->

<sub>Updated daily from [my site's feed](https://ahmedsebit.github.io/feed.xml).</sub>

<details>
<summary><b>Experience</b></summary>

| | Role | |
|---|---|---|
| **Microsoft** | Software Engineer: production GenAI for Outlook | 2022 – 2026 |
| **Lori Systems** | Software Engineer, Cargo Platform | 2020 – 2022 |
| **BRCK** | Backend Engineer, Moja Business | 2019 – 2020 |
| **Safaricom** | Backend Engineer, MySafaricom microservices | 2018 – 2019 |
| **Open Gazettes / Andela** | Backend Engineer: Elasticsearch legal search | 2017 – 2019 |
| **Pathologists Lancet Kenya** | IT Officer → Team Lead → Systems Integration Engineer | 2012 – 2017 |

MSc Computer Science, University of East London (2026) · BSc Information Technology, JKUAT (2012)
</details>

<details>
<summary><b>Stack</b></summary>

**GenAI & agents:** Azure OpenAI · Semantic Kernel · LangChain · Promptflow · RAG · agent orchestration<br>
**Evaluation & safety:** LLM-as-a-Judge · multi-judge evaluation · dataset design · NDCG · significance testing · prompt-injection defence<br>
**Retrieval:** BM25 · dense retrieval · reciprocal-rank fusion · cross-encoder reranking · Elasticsearch<br>
**Backend & cloud:** Python · C#/.NET · Java · Node.js · PostgreSQL · Redis · Docker · Kubernetes · Azure · AWS
</details>
