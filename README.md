<p align="center">
  <img src="./banner.svg" alt="Mikaeil Dehghani — Backend Developer (.NET 8), Infrastructure & Applied AI" width="100%" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/mikaeil-dehghani-b76600395"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mikaeildehghanibox@gmail.com"><img src="https://img.shields.io/badge/Email-mikaeildehghanibox%40gmail.com-1e293b?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://hb13.ir"><img src="https://img.shields.io/badge/Production_Portal-hb13.ir-0f766e?style=flat-square" alt="hb13.ir" /></a>
  <a href="https://ariyanmahd.ir"><img src="https://img.shields.io/badge/Multi--Branch_Portal-ariyanmahd.ir-334155?style=flat-square" alt="ariyanmahd.ir" /></a>
</p>

---

### About Me

Backend Developer focused on **`.NET 8` / ASP.NET Core**, **Clean Architecture**, **CQRS/MediatR**, and **microservices**, backed by hands-on network and infrastructure operations experience at Iran's **National Organization for Educational Testing (NOET)**. Currently deepening applied **AI Engineering** — specifically secure enterprise **RAG**, **LLM guardrails**, and **reproducible evaluation**.

- **Architecture-first:** JWT with SHA-256 refresh token rotation, API gateways (`YARP`), pre-filtered RBAC, and immutable audit trails.
- **Infra-aware backend:** Comfortable troubleshooting real Linux servers, Windows Server (AD/DNS/DHCP/GPO), MikroTik, Wireshark, and PRTG during high-traffic exam windows.
- **English:** Professional working proficiency (technical docs & papers; preparing for TOEFL).

---

### Featured Project

#### 🛡️ [MizanGuard — Zero-Leak Enterprise Persian AI & Document Governance Platform](https://github.com/schafiled2006/MizanGuard)
[![MizanGuard CI](https://github.com/schafiled2006/MizanGuard/actions/workflows/ci.yml/badge.svg)](https://github.com/schafiled2006/MizanGuard/actions/workflows/ci.yml)

A 5-service **`.NET 8` + `Python FastAPI`** platform solving real enterprise LLM blockers: RBAC leakage, Persian retrieval errors, superseded circular drift, indirect PDF prompt injection, and Iranian PII exposure — runnable at **`$0` cost** with zero paid API keys.

| Metric (Measured & Reproducible) | Result |
| :--- | :--- |
| **Persian Hybrid RAG (`eval/run_rag_eval.py`)** | `MRR 1.000` • `100%` top-1 page citation • **`0.0%`** superseded leak *(vs `66.7%` without version filter)* |
| **Iranian Checksum PII (`Mod-11` / `Mod-97` / `Luhn`)** | `100%` precision & recall • **`0` false positives** *(vs `53.8%` naive regex)* |
| **Prompt-Injection Guardrail** | `83.3%` attack block recall • `0.0%` benign FPR • **`0.49 ms` p95** |
| **Live Load Optimization (`YARP`, 20×200 req)** | `2.4 → 59.4 req/s` RAG • `3.2 → 125.1 req/s` edge block • **`0` errors** |

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Backend & Architecture** | ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-0f172a?style=flat-square) ![YARP](https://img.shields.io/badge/YARP_Gateway-1e293b?style=flat-square) ![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-1e293b?style=flat-square) ![CQRS](https://img.shields.io/badge/CQRS_/_MediatR-1e293b?style=flat-square) ![EF Core](https://img.shields.io/badge/EF_Core-1e293b?style=flat-square) |
| **Data & Web** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-1e293b?style=flat-square&logo=html5&logoColor=E34F26) ![JavaScript](https://img.shields.io/badge/JavaScript-1e293b?style=flat-square&logo=javascript&logoColor=F7DF1E) |
| **Infrastructure & Network** | ![Linux](https://img.shields.io/badge/Linux-1e293b?style=flat-square&logo=linux&logoColor=white) ![Windows Server](https://img.shields.io/badge/Windows_Server_(AD/DNS/DHCP/GPO)-1e293b?style=flat-square) ![VMware](https://img.shields.io/badge/VMware_ESXi-1e293b?style=flat-square&logo=vmware&logoColor=white) ![MikroTik](https://img.shields.io/badge/MikroTik-1e293b?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **AI & Evaluation** | ![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![RAG](https://img.shields.io/badge/Hybrid_RAG-0f766e?style=flat-square) ![LLM Security](https://img.shields.io/badge/LLM_Guardrails-1e293b?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

### Experience & Credentials

- **Network & Infrastructure Support Intern (Help Desk)** — *NOET (سازمان سنجش آموزش کشور)* • Resolved 15+ weekly client-server issues (Network+ L1/L2) during peak national exam traffic; cut ticket response time by ~20%.
- **Production Web Portals** — Built and deployed [hb13.ir](https://hb13.ir) (200+ active students/users) and [ariyanmahd.ir](https://ariyanmahd.ir) (multi-branch portal, 4 Tehran branches).
- **Certificate:** *Fundamentals of AI/ML in Precision Medicine* — **Stanford Medicine** (40 hrs, Sep 2026) • [Verify `0a3ed6a673634d7d87689b0f49de29cd`](https://dataocean.stanford.edu/verify-certificate)
- **Education:** A.S. in Computer Engineering (Software) — *Shahid Shamsipour Technical College, Tehran*

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=schafiled2006&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b1120&title_color=38bdf8&icon_color=10b981&text_color=cbd5e1" height="150" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=schafiled2006&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b1120&title_color=38bdf8&text_color=cbd5e1" height="150" alt="Top Languages" />
</p>
