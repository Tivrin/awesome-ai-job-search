<div align="center">

<a href="https://tivrin.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tivrin/.github/main/profile/assets/tivrin-logo-white-2400.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tivrin/.github/main/profile/assets/tivrin-logo-2400.png" />
    <img alt="Awesome AI Job Search by Tivrin" src="https://raw.githubusercontent.com/tivrin/.github/main/profile/assets/tivrin-logo-on-ink-2400.png" width="220" />
  </picture>
</a>

# Awesome AI Job Search [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Apply to any job in 1 click. Never fill out a career portal again.**

A curated, practical handbook of **ATS resume standards, 1-click portal autofill tools, compensation calculators, interview prep frameworks, job verification tools, MCP career agents, and direct company career portals** — maintained by [**Tivrin**](https://tivrin.com) (**500,000+ verified direct-employer roles across 34,000+ employers in 28 global markets**).

<p>
  <a href="https://tivrin.com"><img src="https://img.shields.io/badge/Platform-tivrin.com-111111?style=for-the-badge&logo=safari&logoColor=FACC15" alt="Tivrin" /></a>
  <a href="https://chromewebstore.google.com/detail/ai-job-copilot-by-tivrin/lgbahmiopiikenffpkiddgokmfojeljo"><img src="https://img.shields.io/badge/Chrome_Extension-1--Click_Apply-111111?style=for-the-badge&logo=googlechrome&logoColor=FACC15" alt="Chrome Extension" /></a>
  <a href="https://github.com/Tivrin/tivrin-mcp-server"><img src="https://img.shields.io/badge/MCP_Server-Claude_%26_ChatGPT-111111?style=for-the-badge&logo=anthropic&logoColor=FACC15" alt="Tivrin MCP Server" /></a>
  <a href="https://t.me/tivrinjobs"><img src="https://img.shields.io/badge/Telegram-@tivrinjobs-111111?style=for-the-badge&logo=telegram&logoColor=38BDF8" alt="Telegram Alerts" /></a>
</p>

</div>

---

## Contents

- [1-Click Autofill & Career Portal Guides](#1-click-autofill--career-portal-guides)
- [ATS Resume Standards, Scoring & Open-Source Builders](#ats-resume-standards-scoring--open-source-builders)
- [MCP Servers & AI Agents for Job Search](#mcp-servers--ai-agents-for-job-search)
- [Compensation, CTC & Salary Data](#compensation-ctc--salary-data)
- [Job Authenticity & Offer Verification](#job-authenticity--offer-verification)
- [Skill Proofs, Simulations & Roadmaps](#skill-proofs-simulations--roadmaps)
- [Interview Prep Frameworks](#interview-prep-frameworks)
- [Live Open-Source Job Boards](#live-open-source-job-boards)
- [Top Direct Company Career Portals](#top-direct-company-career-portals)
- [High-Leverage AI Prompts](#high-leverage-ai-prompts)
- [Contributing](#contributing)

---

## 1-Click Autofill & Career Portal Guides

### Tools

- [**AI Job Copilot by Tivrin (Chrome Extension)**](https://chromewebstore.google.com/detail/ai-job-copilot-by-tivrin/lgbahmiopiikenffpkiddgokmfojeljo) — Autofill job applications in **1 click** across Workday, Greenhouse, Lever, Ashby, Google Forms, and employer career portals from one structured profile. ([Overview](https://tivrin.com/extension))
- [**Tivrin Web, iOS & Android**](https://tivrin.com) — Search **500,000+ verified direct-employer roles across 34,000+ employers in 28 global markets**, score resume fit, tailor CVs, and track every application across [Web](https://tivrin.com), [Download Hub](https://tivrin.com/download), [iOS](https://apps.apple.com/in/app/id6831881624), and [Android](https://play.google.com/store/apps/details?id=com.highlisted.app).

### How Major ATS Portals Parse Applications (Quick Reference)

| ATS Platform | URL Pattern | What Actually Matters for Faster Autofill & Parsing |
| :--- | :--- | :--- |
| **Workday** | `*.myworkdayjobs.com` | Multi-step forms with strict date formats (`MM/YYYY`) and repeated experience/education blocks. Keep a single clean PDF with standard section headers (`Experience`, `Education`, `Skills`) so Workday's parser maps fields cleanly. |
| **Greenhouse** | `boards.greenhouse.io/*` / `job-boards.greenhouse.io/*` | Clean single-page forms with custom role-specific questions at the bottom. Strong keyword alignment with the job's must-have requirements drives recruiter review speed. |
| **Lever** | `jobs.lever.co/*` | Fast single-page forms that extract links (`GitHub`, `LinkedIn`, `Portfolio`) prominently — always include clean `https://` URLs in your resume header. |
| **Ashby** | `jobs.ashbyhq.com/*` | Popular among AI-native startups and high-growth tech teams; uses structured screening questions and direct hiring-manager review queues. |
| **SmartRecruiters / iCIMS / SuccessFactors** | `jobs.smartrecruiters.com`, `*.icims.com`, `*.successfactors.com` | Enterprise portals common across Fortune 500, consulting, and banking; standard job titles and clear dates (`Jan 2024 – Present`) prevent parsing gaps. |

---

## ATS Resume Standards, Scoring & Open-Source Builders

### Scoring, Tailoring & Formatting

- [**Tivrin AI Resume Score & Tailor**](https://tivrin.com/tools/resume-score) — Instant ATS resume audit, missing-keyword gap check, and role-specific resume tailoring grounded in your real experience.
- [**Jake's Resume (LaTeX)**](https://github.com/jakegut/resume) — The de facto clean single-column software engineering LaTeX resume template loved by recruiters and ATS parsers alike.
- [**RenderCV**](https://github.com/rendercv/rendercv) — Typst-powered resume generator from a single YAML file, producing crisp, ATS-clean PDFs with version-controlled content.
- [**Reactive Resume**](https://github.com/AmruthPillai/Reactive-Resume) — Open-source, privacy-focused visual resume builder with clean exports and multi-version tracking.
- [**JSON Resume**](https://jsonresume.org/) — Open-source JSON schema standard for portable, machine-readable resumes and developer themes.
- [**sb2nov/resume**](https://github.com/sb2nov/resume) — Minimal, battle-tested single-page software engineer LaTeX template.

### ATS Engineering Checklist

1. **Single-column layout, selectable text PDF** — Avoid text inside images, multi-column sidebars that scramble reading order, and decorative icons replacing section titles.
2. **Impact-first bullets (`Action + Scope + Measurable Result`)** — Lead every bullet with what you built or shipped and quantify latency, revenue, throughput, accuracy, or scale.
3. **Standard section names** — `Experience`, `Projects`, `Education`, `Skills`, `Certifications`.
4. **Canonical file naming** — `Firstname_Lastname_Role_Resume.pdf` (no spaces or special characters).

---

## MCP Servers & AI Agents for Job Search

Connect your AI assistant directly to live job indices, stated-pay benchmarks, and career workflows using the [Model Context Protocol (MCP)](https://modelcontextprotocol.io):

- [**Tivrin MCP Server**](https://github.com/Tivrin/tivrin-mcp-server) — Official remote Streamable HTTP MCP server for Claude, ChatGPT, Cursor, Windsurf, VS Code Copilot, and Gemini CLI ([Connector Setup](https://tivrin.com/connector)):
  - **Instant no-auth endpoint**: `https://tivrin.com/mcp/public` (`9` zero-auth tools in `tivrin-mcp-server 1.3.1` via `npx -y github:Tivrin/tivrin-mcp-server`: `search_jobs`, `get_job`, `list_fields`, `salary_for_role`, `get_market_salary_guide`, `preview_candidate_demand`, `draft_job_post_link`, `sample_vetted_candidates`, `generate_blind_shortlist_link`)
  - **Full OAuth 2.1 endpoint**: `https://tivrin.com/mcp` (personalized matches, resume gap mapping, grounded cover letters, outreach notes, Chrome Copilot queue, tracker, and recruiter hiring tools)
- [**Model Context Protocol (Official Spec & SDKs)**](https://github.com/modelcontextprotocol) — Protocol specification, TypeScript/Python SDKs, and reference servers.
- [**Open Job Context Protocol (OJCP) Manifest**](https://tivrin.com/.well-known/ojcp.json) — Machine-readable manifest for autonomous job discovery agents.
- [**Tivrin AI Assistant Handbook (`llms.txt`)**](https://tivrin.com/llms.txt) — Structured live hiring overview and endpoint directory for LLMs.

---

## Compensation, CTC & Salary Data

- [**Tivrin CTC to In-Hand Salary Calculator**](https://tivrin.com/tools/salary-calculator) — Computes monthly take-home pay for FY 2026–27 across New and Old tax regimes, PF, gratuity, and professional tax, plus side-by-side offer comparison.
- [**Tivrin Live Market Salaries**](https://tivrin.com/salaries) — Stated full-time median and 25th–75th percentile pay computed directly from live open job postings by role, city, and experience band.
- [**Tivrin Hiring Pulse 2026 & India Hiring Index**](https://tivrin.com/reports/hiring-pulse-2026) — Open hiring benchmarks, remote/GCC market shifts, and downloadable snapshots ([All Reports](https://tivrin.com/reports)).
- [**Levels.fyi**](https://www.levels.fyi/) — Verified total compensation leveling and offer benchmarks across global technology and finance employers.
- [**Holloway Guide to Equity Compensation**](https://www.holloway.com/g/equity-compensation) — Comprehensive reference on stock options, RSUs, vesting schedules, 409A valuations, and tax implications.
- [**Blind**](https://www.teamblind.com/) — Peer-verified offer comparisons, leveling discussions, and interview timelines across global employers.

---

## Job Authenticity & Offer Verification

- [**Tivrin Job Authenticity Checker**](https://tivrin.com/check) — Paste any job URL, offer letter, or recruiter message to cross-check it against official employer career portals and flag scam signals.
- [**WHOIS / DNS Domain Verification**](https://lookup.icann.org/) — Verify that recruiter email domains match the company's official corporate domain (watch for lookalike hyphens, `.careers` spoofs, or free webmail accounts).
- **Quick Red-Flag Check**: Legitimate employers process applications through official company domains or verified ATS hosts (`myworkdayjobs.com`, `greenhouse.io`, `lever.co`, `ashbyhq.com`, `tivrin.com`) and do not ask candidates for registration fees, security deposits, or paid equipment checks.

---

## Skill Proofs, Simulations & Roadmaps

- [**Tivrin Graded Job Simulations**](https://tivrin.com/simulations) — Multi-task real-world work simulations graded task by task, issuing a verifiable skill certificate on completion.
- [**Tivrin Domain Certifications & Courses**](https://tivrin.com/courses) — Structured domain programmes, verified quizzes, and employer-readable skill credentials.
- [**Tivrin Career Pathfinder**](https://tivrin.com/pathfinder) — Visual progression map from entry-level to senior roles with live stated pay and skills requested at each step.
- [**roadmap.sh**](https://roadmap.sh/) — Community-curated developer, AI, DevOps, data, and product learning roadmaps.
- [**Exercism**](https://exercism.org/) — Deep hands-on programming exercises with human mentoring across 70+ languages.
- [**Kaggle**](https://www.kaggle.com/) — Applied machine learning datasets, competitions, and public portfolio notebooks.

---

## Interview Prep Frameworks

### Software Engineering, DSA & System Design

- [**Tech Interview Handbook**](https://github.com/yangshun/tech-interview-handbook) — Curated technical interview playbook covering resumes, algorithms, behavioral rubrics, and negotiation.
- [**System Design Primer**](https://github.com/donnemartin/system-design-primer) — Open-source guide to designing scalable distributed systems with architecture diagrams and trade-off analyses.
- [**Coding Interview University**](https://github.com/jwasham/coding-interview-university) — Complete computer science study plan covering data structures, algorithms, concurrency, and OS fundamentals.
- [**NeetCode 150 / Blind 75**](https://neetcode.io/practice) — Structured pattern-based algorithm practice grouped by core problem families.
- [**Frontend Interview Handbook**](https://github.com/yangshun/front-end-interview-handbook) — JavaScript, DOM, CSS, web performance, and UI system design interview preparation.

### Role-Specific, Behavioral & Case Interviews

- [**Tivrin Interview Guides**](https://tivrin.com/interview-guides) — Role-specific technical, analytical, and behavioral question banks with structured answer frameworks.
- [**STAR / CARL Story Bank Method**](https://tivrin.com/blog) — Maintain 6–8 quantified project stories covering ownership, ambiguity, failure recovery, cross-functional conflict, and measurable impact.
- [**Hacking the Case Interview / Management Consulting Prep**](https://www.caseinterview.com/) — Frameworks for profitability, market sizing, pricing, and M&A consulting cases.

---

## Live Open-Source Job Boards

- [**`tivrin/india-fresher-off-campus-jobs-2026`**](https://github.com/Tivrin/india-fresher-off-campus-jobs-2026) — Daily auto-updated board of 250+ verified India fresher, off-campus & internship openings (Software, AI, Data, Finance/CA, Core Engineering).
- [**`tivrin/global-remote-jobs-2026`**](https://github.com/Tivrin/global-remote-jobs-2026) — Daily auto-updated board of verified Remote Worldwide, UAE/GCC, and international visa-sponsored openings.
- [**`poteto/hiring-without-whiteboards`**](https://github.com/poteto/hiring-without-whiteboards) — Companies that interview engineers with practical, non-whiteboard technical assessments.
- [**`remoteintech/remote-jobs`**](https://github.com/remoteintech/remote-jobs) — Semi-curated directory of remote-friendly technology companies and their stacks.
- [**`SimplifyJobs/Summer2026-Internships`**](https://github.com/SimplifyJobs/Summer2026-Internships) — Community-maintained North America summer software internship tracker.

---

## Top Direct Company Career Portals

Bookmark official career portals directly (and autofill them in 1 click with the [Tivrin Chrome Extension](https://chromewebstore.google.com/detail/ai-job-copilot-by-tivrin/lgbahmiopiikenffpkiddgokmfojeljo)):

| Category | Direct Career Portals |
| :--- | :--- |
| **Frontier AI & Developer Tools** | [Anthropic](https://www.anthropic.com/careers) · [OpenAI](https://openai.com/careers) · [Google DeepMind](https://deepmind.google/about/careers/) · [Supabase](https://supabase.com/careers) · [Vercel](https://vercel.com/careers) · [Cloudflare](https://www.cloudflare.com/careers/) · [Databricks](https://www.databricks.com/company/careers) · [Linear](https://linear.app/careers) |
| **Global Tech & Cloud** | [Google](https://www.google.com/about/careers/applications/) · [Microsoft](https://careers.microsoft.com/) · [Amazon](https://www.amazon.jobs/) · [Meta](https://www.metacareers.com/) · [Apple](https://jobs.apple.com/) · [NVIDIA](https://www.nvidia.com/en-us/about-nvidia/careers/) · [Stripe](https://stripe.com/jobs) · [Atlassian](https://www.atlassian.com/company/careers) · [PayPal](https://careers.pypl.com/) · [Qualcomm](https://careers.qualcomm.com/) |
| **India High-Growth & Fintech** | [Sarvam](https://www.sarvam.ai/careers) · [Razorpay](https://razorpay.com/jobs/) · [Zerodha](https://zerodha.com/careers/) · [Swiggy](https://careers.swiggy.com/) · [Zomato / Eternal](https://www.zomato.com/careers) · [PhonePe](https://www.phonepe.com/careers/) · [CRED](https://careers.cred.club/) · [Flipkart](https://www.flipkartcareers.com/) · [Zoho](https://www.zoho.com/careers/) |
| **UAE & GCC Leaders** | [Careem](https://www.careem.com/en-AE/careers/) · [Noon](https://www.noon.com/uae-en/careers/) · [Talabat](https://careers.deliveryhero.com/) · [Emirates Group](https://www.emiratesgroupcareers.com/) · [G42](https://www.g42.ai/careers) · [Tabby](https://tabby.ai/en-AE/careers) |
| **All 34,000+ Employers in One Search** | [**Tivrin Companies Directory**](https://tivrin.com/companies) · [**Browse All 500,000+ Verified Roles**](https://tivrin.com/jobs) |

---

## High-Leverage AI Prompts

Pair these prompts with the [**Tivrin MCP Server**](https://github.com/Tivrin/tivrin-mcp-server) in Claude, ChatGPT, or Cursor for live grounded job data:

1. **Precision Role Discovery**:
   > *"Use Tivrin to find remote backend or AI engineering roles posted in the last 14 days that match Python, TypeScript, and distributed systems. Rank the top 10 by requirement overlap with my resume."*
2. **Honest Gap Audit Before Applying**:
   > *"Fetch the full details for my top 3 matched Tivrin roles. For each role, list every must-have requirement I clearly meet with proof from my experience, and every gap I should address before interviewing."*
3. **Market-Anchored Offer Negotiation**:
   > *"Query Tivrin's live stated-pay benchmarks for Senior Data Engineer in Bengaluru, Dubai, and Remote Worldwide. Compare my offer against the 25th, 50th, and 75th percentiles and draft a concise, data-backed counter-offer email."*
4. **Role-Specific Interview Drill**:
   > *"Using the exact responsibilities and must-have stack from this Tivrin job posting, run a 5-question technical and behavioral mock interview one question at a time, scoring each answer on clarity, depth, and measurable impact."*

---


## Tivrin Live Tools & Feeds (`500,000+` Verified Roles · `28` Markets)

- **100%-Remote Global Jobs XML Feed (`10,700+` roles):** [`https://tivrin.com/feeds/generic-remote.xml`](https://tivrin.com/feeds/generic-remote.xml)
- **Global Visa Sponsor & Eligibility Checker:** [tivrin.com/tools/visa-checker](https://tivrin.com/tools/visa-checker)
- **ATS Resume vs JD Match:** [tivrin.com/tools/jd-match](https://tivrin.com/tools/jd-match)
- **Global Offer Compare:** [tivrin.com/tools/offer-compare](https://tivrin.com/tools/offer-compare)

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. We accept genuinely useful open-source tools, verified career portals, engineering prep guides, and high-signal AI workflows.

<div align="center">

Curated by [**Tivrin**](https://tivrin.com) · [Chrome Extension](https://chromewebstore.google.com/detail/ai-job-copilot-by-tivrin/lgbahmiopiikenffpkiddgokmfojeljo) · [iOS](https://apps.apple.com/in/app/id6831881624) · [Android](https://play.google.com/store/apps/details?id=com.highlisted.app) · [Telegram](https://t.me/tivrinjobs) · [LinkedIn](https://www.linkedin.com/company/tivrin) · [YouTube](https://www.youtube.com/@tivrin) · [Wellfound](https://wellfound.com/company/tivrin) · [Product Hunt](https://www.producthunt.com/products/tivrin)

</div>
