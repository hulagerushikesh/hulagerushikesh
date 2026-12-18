### Hi, I'm Rushikesh

Backend engineer on Telstra's customer sign-in platform (OAuth 2.0, OpenID Connect, mTLS). Outside work I build AI search, trackers and backtests that **check their own work** and publish the scores.

<a href="#proof-of-work"><img src="assets/highlights.svg" alt="Highlights: Atlas 0.99 of claims backed by a source; VisionTrack within 1.4e-3 of the official scorer; visiontrack-cpp 54 to 64 times faster with identical output; Finertia 4 of 129 strategies survived testing" width="100%"></a>

[![Website](https://img.shields.io/badge/hulage.in-08090b?style=flat-square&logo=googlechrome&logoColor=white)](https://hulage.in)
[![PyPI](https://img.shields.io/badge/PyPI-3_packages-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/user/hulagerushikesh/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/RushikeshHulage/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hulagerushikesh@gmail.com)

---

### Proof of work

<table>
<tr>
<td valign="top">

#### [Atlas](https://github.com/hulagerushikesh/atlas)

<a href="https://atlas.hulage.in"><img src="assets/atlas.jpg" alt="Atlas home page: an answer with its evidence and a five-stage survey" width="100%"></a>

Agentic RAG that cites every sentence and grades how well its own answer is backed.

**0.99** claims backed by a passage, **0.77** answer match, **₹0.20** a question<br>
<sub>16 labelled questions, 2026-11-03</sub>

[Live demo](https://atlas.hulage.in)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud_Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

</td>
</tr>
<tr>
<td valign="top">

#### [VisionTrack](https://github.com/hulagerushikesh/visiontrack)

<a href="https://visiontrack.hulage.in"><img src="assets/visiontrack.jpg" alt="VisionTrack home page" width="100%"></a>

Multi-object tracker built from scratch on NumPy (Kalman filter, Hungarian solver, ByteTrack), used to test which standard tricks actually help on MOT17 and DanceTrack.

Scores match `trackeval` to within **1.4e-3**, with honest negative results reported

[Live site](https://visiontrack.hulage.in) and [`pip install visiontrack-mot`](https://pypi.org/project/visiontrack-mot/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

</td>
</tr>
<tr>
<td valign="top">

#### [visiontrack-cpp](https://pypi.org/project/visiontrack-cpp/)

<a href="https://pypi.org/project/visiontrack-cpp/"><img src="assets/cpp-speedup.svg" alt="Chart: the C++ port runs many times faster than the NumPy reference at every object count, with identical trajectories" width="100%"></a>

C++ port of the VisionTrack tracker. The NumPy version is the reference, and every release must match it bit for bit.

**54 to 64 times** faster on real video, with **identical** trajectories and scores

[`pip install visiontrack-cpp`](https://pypi.org/project/visiontrack-cpp/)

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Eigen](https://img.shields.io/badge/Eigen-6E2C91?style=flat-square)

</td>
</tr>
<tr>
<td valign="top">

#### [Finertia](https://github.com/hulagerushikesh/Finertia)

<a href="https://finertia.hulage.in/demo"><img src="assets/finertia.jpg" alt="Finertia demo: a momentum strategy on AAPL that lost to buy-and-hold, shown with confidence ranges" width="100%"></a>

Backtester built to say when a good-looking trading result is luck: it runs six overfitting checks on every result.

Of **129** Nifty 50 strategies, **4** survived honest testing, backed by **856** backend tests

[Live demo](https://finertia.hulage.in/demo) and [Study](https://finertia.hulage.in/writeup/nifty-50)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Firebase](https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</td>
</tr>
<tr>
<td valign="top">

#### [sextant](https://github.com/hulagerushikesh/sextant)
Searches your own documents from any AI assistant through an MCP server, names the file and page behind each answer, and measures how well its search works.

Runs on your machine, with **no account and no key**

[`pip install sextant-kb`](https://pypi.org/project/sextant-kb/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=anthropic&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

</td>
</tr>
<tr>
<td valign="top">

#### [CashlessIQ](https://github.com/hulagerushikesh/cashlessiq)
Helps review cashless health-insurance pre-authorisations, with policy evidence and human approval. Money is calculated by fixed rules, never by an LLM.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</td>
</tr>
</table>

---

### Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**AI & data**
![RAG](https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=anthropic&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)

**Backend & web**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Cloud & delivery**
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

---

<sub>Numbers last checked 2026-12-18. Each one comes from the linked project's README, PyPI page, or live site. Screenshots taken from the live sites the same day.</sub>
