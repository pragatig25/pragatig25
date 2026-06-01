<h1 align="center">Hi 👋, I'm Pragati Gupta</h1>
<h3 align="center">Senior Quality Engineer · AI-Native QE · Open-Source Builder</h3>

<p align="center">
  <a href="https://pragati-gupta.com"><img src="https://img.shields.io/badge/Portfolio-pragati--gupta.com-2D6A4F?style=for-the-badge&logo=safari&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/guptapragati1990/"><img src="https://img.shields.io/badge/LinkedIn-pragatig25-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:guptapragati1990@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/pragatig25"><img src="https://komarev.com/ghpvc/?username=pragatig25&label=Profile%20views&color=2D6A4F&style=for-the-badge" /></a>
</p>

---

I'm a Senior Quality Engineer working at the intersection of **safety-critical QE rigour** and **AI-native quality**. After a decade building CI/CD test pipelines for mission-critical simulation software at CAE, I now build the **evaluation harnesses, quality gates, and self-healing test infrastructure** that AI systems need to ship safely.

The hard problem in QE has shifted — from writing tests for deterministic code to validating non-deterministic AI systems. **That's what I build for.**

- 🔭 **Currently shipping** AI quality gates, LLM evaluation harnesses, and multi-agent QE pipelines
- 💬 **Ask me about** LLM evaluation, multi-agent testing, CI/CD quality gates, Playwright + self-healing tests, safety-critical QE
- 🎯 **Looking for** Senior / staff QE roles where AI quality is a first-class engineering concern
- 📍 **Based in** Montreal, Quebec — open to remote across Canada
- 📫 **Reach me** at [pragati-gupta.com](https://pragati-gupta.com) · [LinkedIn](https://www.linkedin.com/in/pragatig25/) · guptapragati1990@gmail.com

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🤖 [Qalibur](https://github.com/pragatig25/qalibur)

**10-agent QE pipeline** owning the full lifecycle from repo walk through PR creation. A Gatekeeper agent scores every handoff at ≥8/10 or retries upstream so non-deterministic models never gate the merge.

> Live-mode run cost ≈ **$0.04 end-to-end** including PR creation + CI dispatch.

`Claude` `TypeScript` `Node` `React` `GitHub API`

</td>
<td width="50%" valign="top">

### 👁 [DriftGate](https://github.com/pragatig25/driftgate)

**Visual regression as a sub-60s CI gate.** Playwright renders every frontend change; Claude vision scores it against a design system; deterministic pixel diffs are the hard pass/fail while the LLM critic stays advisory.

> ~**$0.01 per run** via prompt caching. [**Live demo →**](https://pragatig25.github.io/driftgate/)

`Playwright` `Claude Vision` `FastAPI` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧬 [Spectra](https://github.com/pragatig25/spectra-qe)

**AI test generation from OpenAPI 3.x specs.** A LangChain agent scores each endpoint by risk tier (Low/Med/High/Critical) and generates four test categories per endpoint with Pydantic-enforced output schemas.

> Cosine similarity dedup cut redundant tests by **40%+** before CI execution.

`LangChain` `FastAPI` `Pydantic` `Docker`

</td>
<td width="50%" valign="top">

### 🛡 [TerraGuard](https://github.com/pragatig25/terraguard)

**Terraform security regression gate.** Checkov + tfsec + Trivy scan every plan; diffs against the main-branch baseline isolate true regressions; pytest invariants gate the merge per domain.

> Claude triage emits **auto-fix HCL PRs** for remediable findings.

`Python` `Checkov` `Claude Haiku` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔧 [Self-Healing E2E](https://github.com/pragatig25/self-healing-e2e-platform)

**Broken Playwright locators repair themselves.** Detect failure → query LLM with live DOM → generate repaired selector → file auto-PR.

> Mean time to fix: **zero human intervention** per selector failure.

`Playwright` `TypeScript` `LLM` `Next.js` `CI/CD`

</td>
<td width="50%" valign="top">

### 🔐 [SecureVault](https://github.com/pragatig25/securevault-portal)

**Vulnerability portal + remediation workflow.** Live GitHub integration, dependency scanning, secret detection, prioritised remediation queue.

`JavaScript` `Node` `GitHub API`

</td>
</tr>
</table>

---

## 🛠 Skills & Stack

### 🧪 Test Automation & Quality Engineering

<p>
  <img src="https://skillicons.dev/icons?i=playwright,selenium&theme=dark" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&logo=cypress&logoColor=white" />
  <img src="https://img.shields.io/badge/JMeter-D22128?style=for-the-badge&logo=apachejmeter&logoColor=white" />
  <img src="https://img.shields.io/badge/Cucumber-23D96C?style=for-the-badge&logo=cucumber&logoColor=white" />
  <img src="https://img.shields.io/badge/TestNG-CC0000?style=for-the-badge&logo=testng&logoColor=white" />
  <img src="https://img.shields.io/badge/Self--Healing_Selectors-7E22CE?style=for-the-badge" />
</p>

### 🤖 GenAI & LLM Quality

<p>
  <img src="https://img.shields.io/badge/Claude_(Sonnet/Haiku/Opus)-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" />
  <img src="https://img.shields.io/badge/LLM--as--a--Judge-7E22CE?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Multi--Agent_Testing-1E40AF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI_Quality_Gates-15803D?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Prompt_Engineering-D97757?style=for-the-badge" />
</p>

### 💻 Languages

<p>
  <img src="https://skillicons.dev/icons?i=python,typescript,javascript,java,bash&theme=dark" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

### ☁️ Cloud · DevOps · CI/CD

<p>
  <img src="https://skillicons.dev/icons?i=aws,azure,docker,github,jenkins,fastapi&theme=dark" />
  <img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
</p>

### 📐 Quality Standards & Methodology

<p>
  <img src="https://img.shields.io/badge/ISO_9001:2015-005F87?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white" />
  <img src="https://img.shields.io/badge/Risk--Based_Testing-991B1B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Agile-0052CC?style=for-the-badge&logo=jira&logoColor=white" />
  <img src="https://img.shields.io/badge/Scrum-6DB33F?style=for-the-badge&logo=scrumalliance&logoColor=white" />
</p>

---

## 📊 GitHub Stats

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=pragatig25&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=false&hide_border=true&card_width=450" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pragatig25&layout=compact&theme=tokyonight&hide_border=true&hide=html,css&langs_count=8&card_width=350" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com?user=pragatig25&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=pragatig25&theme=tokyo-night&hide_border=true&area=true" />
</p>

---

<p align="center">
  <em>⭐️ From <a href="https://github.com/pragatig25">@pragatig25</a> · Building QE for the non-deterministic era.</em>
</p>
