<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=252&color=0:071A32,48:4630A4,100:007E91&text=Ritik%20Kumar&fontSize=74&fontColor=FFFFFF&fontAlignY=30&desc=Building%20intelligent%20systems.%20Engineering%20meaningful%20experiences.&descSize=20&descAlignY=52&animation=fadeIn" alt="Ritik Kumar — Building intelligent systems. Engineering meaningful experiences.">

<div align="center">

**Full-Stack Web Developer &nbsp; · &nbsp; Data Analytics &nbsp; · &nbsp; Applied AI/ML Engineer**

<a href="https://new-portfolio-2026-sigma-puce.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-67E8F9?style=for-the-badge&logo=safari&logoColor=101827" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/ritikkumar-21dec/"><img src="https://img.shields.io/badge/LINKEDIN-A5B4FC?style=for-the-badge&logoColor=101827" alt="LinkedIn"></a>
<a href="mailto:kritik2131@gmail.com"><img src="https://img.shields.io/badge/EMAIL-C4B5FD?style=for-the-badge&logo=gmail&logoColor=101827" alt="Email"></a>

<img src="https://komarev.com/ghpvc/?username=codeCraft-Ritik&style=flat-square&color=0E7490&label=PROFILE+VIEWS" alt="Profile views">
<img src="https://img.shields.io/github/followers/codeCraft-Ritik?style=flat-square&label=FOLLOWERS&color=4F46E5" alt="Followers">
<img src="https://img.shields.io/github/stars/codeCraft-Ritik?style=flat-square&label=STARS&color=7C3AED" alt="Stars">

<img width="100%" src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=21&duration=3000&pause=1200&color=38BDF8&center=true&vCenter=true&width=720&height=58&lines=React+interfaces.+Python+APIs.+ML+models.;InsightAI+%2F+Ask+a+spreadsheet+a+question.;ResQnet+AI+%2F+Route+around+a+flooded+road.;Open+source+%2F+Reproduce.+Fix.+Test." alt="Full-stack development, applied ML and open source">

[**Projects**](#selected-engineering-projects) &nbsp; / &nbsp; [**Experience**](#professional-experience) &nbsp; / &nbsp; [**Stack**](#technology-landscape) &nbsp; / &nbsp; [**Open source**](#open-source--community) &nbsp; / &nbsp; [**Analytics**](#github-analytics)

</div>

## About Me

I'm **Ritik Kumar**, a BCA student specialising in **Data Analytics** at Amity University Online. I build responsive web applications, backend APIs and machine learning pipelines.

**What can someone do with a prediction?** That question connects my projects. In my logistics work, it means identifying a delivery that might arrive late. In ResQnet AI, it means showing how a flooded road changes the route to a shelter.

| Education | Industry project | Open source |
|:---:|:---:|:---:|
| **8.57 / 10** CGPA | **135 hours** at TCS iON | **1,100+** contributions across **37** repositories |

## Engineering Focus

<table>
<tr>
<td width="50%" valign="top">
  <h3>01 &nbsp; Full-stack engineering</h3>
  <p>Responsive interfaces with React, Next.js and TypeScript. REST APIs and microservices with Node.js, Express and FastAPI.</p>
  <sub>MVC · JWT · OAuth 2.0 · MongoDB · SQL</sub>
</td>
<td width="50%" valign="top">
  <h3>02 &nbsp; AI &amp; machine learning</h3>
  <p>Predictive models, multilingual NLP, local LLM applications and retrieval-augmented generation. I use TreeSHAP to explain predictions.</p>
  <sub>scikit-learn · PyTorch · CNN and RNN fundamentals</sub>
</td>
</tr>
<tr>
<td valign="top">
  <h3>03 &nbsp; Data analytics</h3>
  <p>Web scraping, data cleaning, exploratory analysis and statistical analysis. I turn the results into KPI dashboards and automated reports.</p>
  <sub>pandas · NumPy · Plotly · Jupyter</sub>
</td>
<td valign="top">
  <h3>04 &nbsp; Infrastructure</h3>
  <p>Containerised deployments, API testing and Git workflows. I integrate authentication, payments, email and media storage.</p>
  <sub>Docker · Postman · GitHub · Vercel · Render</sub>
</td>
</tr>
</table>

## Professional Experience

### [TCS iON · Applied Industry Project Internship](https://github.com/codeCraft-Ritik/TCS-Logistics-BigData-Project)

**Industry Project Intern** &nbsp; · &nbsp; Remote &nbsp; · &nbsp; April–May 2026 &nbsp; · &nbsp; 135 hours

![TCS iON](https://img.shields.io/badge/TCS_iON-Industry_Project-155E75?style=flat-square) ![Completed](https://img.shields.io/badge/135_hours-Completed-4F46E5?style=flat-square) ![Certificate](https://img.shields.io/badge/Certificate-Digital_Credential-6D28D9?style=flat-square)

*End-to-End Cloud Big Data Solution for Real-Time Logistics Intelligence*

I combined **14 datasets** covering **85,410 trips**, 124 drivers, 92 trucks and 58 routes. My Python pipeline generates CSV reports and dashboards for driver performance, fleet utilisation and route profitability.

| Question | Model | Project result |
|---|---|---:|
| How much fuel will the trip need? | Gradient Boosting Regressor | **0.9669 R²** |
| Will the delivery arrive late? | Random Forest Classifier | **81.58% accuracy** |

<details>
<summary><strong>Explore the fleet dashboard and reports</strong></summary>

![Fleet utilisation, fuel efficiency and trip metrics](https://raw.githubusercontent.com/codeCraft-Ritik/TCS-Logistics-BigData-Project/main/Docs/Fleet_Dashboard.png)

[Driver performance](https://github.com/codeCraft-Ritik/TCS-Logistics-BigData-Project/blob/main/Docs/Driver_Dashboard.png) · [Route profitability](https://github.com/codeCraft-Ritik/TCS-Logistics-BigData-Project/blob/main/Docs/Route_Dashboard.png) · [KPI summary](https://github.com/codeCraft-Ritik/TCS-Logistics-BigData-Project/blob/main/Docs/KPI_Summary_Table.png)

</details>

<sub>Python · pandas · scikit-learn · Matplotlib · Jupyter Notebook</sub>

## Currently in the Lab

### [InsightAI](https://github.com/codeCraft-Ritik/InsightAI) &nbsp; / &nbsp; From spreadsheet to prediction

I'm building a workflow that lets someone upload a CSV or Excel file, inspect its quality, train a model, ask questions through a local LLM and export a PDF report.

<details>
<summary><strong>Inside the code · How does InsightAI choose an ML task?</strong></summary>

When the user leaves the task unspecified, the API inspects the target column. Here are three cases from the same kind of logistics dataset.

| Selected target | What the API sees | Task |
|---|---|---|
| No target | Rows to group | Clustering |
| Delivery late | Two possible labels | Classification |
| Fuel used | Numeric values with more than 15 distinct entries | Regression |

The threshold is a heuristic. A numeric customer ID can also have hundreds of unique values, so the API lets the user specify a task directly.

[Read the task selection code →](https://github.com/codeCraft-Ritik/InsightAI/blob/main/backend/routes/ml.py)

</details>

**Exploring next** &nbsp; Embedding retrieval, RAG evaluation, explainable AI, deep learning architectures and reliable APIs for serving ML models.

## Technology Landscape

<table>
<tr>
<td width="50%" valign="top">
  <strong>Languages &amp; web standards</strong><br><br>
  <img src="https://skillicons.dev/icons?i=py,js,ts,cpp,java,c,html,css&theme=dark&perline=4" alt="Python, JavaScript, TypeScript, C++, Java, C, HTML and CSS">
</td>
<td width="50%" valign="top">
  <strong>Frontend engineering</strong><br><br>
  <img src="https://skillicons.dev/icons?i=react,nextjs,redux,vite,tailwind&theme=dark&perline=4" alt="React, Next.js, Redux, Vite and Tailwind CSS">
</td>
</tr>
<tr>
<td valign="top">
  <strong>Backend &amp; data storage</strong><br><br>
  <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,mongodb,mysql,sqlite&theme=dark&perline=4" alt="Node.js, Express, FastAPI, MongoDB, MySQL and SQLite">
</td>
<td valign="top">
  <strong>ML, deployment &amp; tools</strong><br><br>
  <img src="https://skillicons.dev/icons?i=sklearn,pytorch,docker,git,github,postman,vscode,vercel&theme=dark&perline=4" alt="scikit-learn, PyTorch, Docker, Git, GitHub, Postman, VS Code and Vercel">
</td>
</tr>
</table>

**Data & visualisation** &nbsp; `pandas` `NumPy` `Matplotlib` `Seaborn` `Plotly` `Jupyter`

**Machine learning** &nbsp; `Random Forest` `Gradient Boosting` `SVM` `K-Means` `TreeSHAP`

**Language models** &nbsp; `NLP` `RAG` `Ollama` `LangChain` `Gemini` `OpenRouter`

**Integrations** &nbsp; `Cloudinary` `Razorpay` `Nodemailer` `Render` `WebSockets`

## Selected Engineering Projects

<table>
<tr>
<td width="50%" valign="top">
  <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Water%20wave/3D/water_wave_3d.png" width="56" alt="">
  <h3><a href="https://github.com/codeCraft-Ritik/ResQnet-AI">ResQnet AI ↗</a></h3>
  <strong>Coastal disaster intelligence</strong>
  <p>My independent prototype based on SIH problem statement SIH25039 combines coastal observations and citizen reports to simulate emergency response.</p>
  <ul>
    <li>Seven sources, including INCOIS, IMD and ISRO, feeding an eight-stage pipeline</li>
    <li>Bayesian evidence fusion and TreeSHAP risk explanations</li>
    <li>Distress parsing in English, Hindi and Hinglish</li>
    <li>A* routing, four JWT roles and 20 documented tests</li>
  </ul>
  <sub>React · TypeScript · FastAPI · Python · WebSockets · Docker</sub>
  <p><a href="https://github.com/codeCraft-Ritik/ResQnet-AI/blob/main/tests/test_routing.py"><strong>Inspect the flooded-road test →</strong></a></p>
</td>
<td width="50%" valign="top">
  <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Crystal%20ball/3D/crystal_ball_3d.png" width="56" alt="">
  <h3><a href="https://github.com/codeCraft-Ritik/InsightAI">InsightAI ↗</a></h3>
  <strong>Data intelligence &amp; AutoML</strong>
  <p>A workspace for exploring spreadsheets, comparing predictive models and asking questions about the results.</p>
  <ul>
    <li>Schema detection, missing values and outlier handling</li>
    <li>Exploratory charts and model export</li>
    <li>Local LLM chat with Ollama and RAG</li>
    <li>PDF reports, SMTP notifications and multi-stage Docker builds</li>
  </ul>
  <sub>React · TypeScript · FastAPI · MongoDB · pandas · scikit-learn</sub>
  <p><a href="https://github.com/codeCraft-Ritik/InsightAI/blob/main/backend/routes/chat.py"><strong>Explore the chat API →</strong></a></p>
</td>
</tr>
<tr>
<td valign="top">
  <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Rocket/3D/rocket_3d.png" width="56" alt="">
  <h3><a href="https://github.com/codeCraft-Ritik/Elevate-AI">Elevate AI ↗</a></h3>
  <strong>Placement preparation</strong>
  <p>Students upload a résumé, get feedback and track their practice before interviews.</p>
  <ul>
    <li>PDF parsing and résumé analysis with Gemini and OpenRouter</li>
    <li>Aptitude quizzes, coding practice and performance analytics</li>
    <li>JWT sessions, email OTPs and Helmet middleware</li>
  </ul>
  <sub>React · Vite · Tailwind · Node.js · Express · MongoDB · Nodemailer</sub>
  <p><a href="https://github.com/codeCraft-Ritik/Elevate-AI/blob/main/backend/routes/resume.js"><strong>Follow a résumé upload →</strong></a></p>
</td>
<td valign="top">
  <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Open%20book/3D/open_book_3d.png" width="56" alt="">
  <h3><a href="https://github.com/codeCraft-Ritik/Study-Notion">StudyNotion ↗</a></h3>
  <strong>Full-stack learning platform</strong>
  <p>Instructors publish courses and students enrol, track progress and review lessons.</p>
  <ul>
    <li>MVC backend for instructors and students, with an admin role in the design</li>
    <li>Cloudinary media storage and 1–5 star reviews</li>
    <li>Payment verification and enrolment tested with 500+ Razorpay test transactions</li>
  </ul>
  <sub>React · Node.js · Express · MongoDB · JWT · Razorpay · Cloudinary</sub>
  <p><a href="https://github.com/codeCraft-Ritik/Study-Notion/blob/main/server/controllers/Payments.js"><strong>Trace checkout to enrolment →</strong></a></p>
</td>
</tr>
</table>

<p align="center"><a href="https://github.com/codeCraft-Ritik?tab=repositories"><strong>Explore all repositories ↗</strong></a></p>

## Open Source & Community

I reproduce bugs, trace them through the code and test the fix before asking maintainers for review. Here are four changes maintainers merged.

| Pull request | What changed |
|---|---|
| [ArchiveBox #2018](https://github.com/ArchiveBox/ArchiveBox/pull/2018) | Reusing a tag like `R&D` no longer triggers a duplicate entry error. |
| [Nhost #5271](https://github.com/nhost/nhost/pull/5271) | File replacements keep the uploaded filename when metadata omits it. |
| [DevTrack #4275](https://github.com/Priyanshu-byte-coder/devtrack/pull/4275) | Dashboard metrics respect the selected GitHub organisation. |
| [LibrariesHacked #72](https://github.com/LibrariesHacked/catalogues-library/pull/72) | Catalogue searches run up to five requests at once and return partial results when one service fails. |

<details>
<summary><strong>Debugging notes · Why did the same tag work only once?</strong></summary>

ArchiveBox looked up the original input but saved a normalised version. On the second attempt, the lookup missed the existing row. Saving the same normalised value then broke the database uniqueness rule.

I made lookup and storage share a normalisation function and added tests for special characters, HTML and whitespace.

[Read the patch and tests →](https://github.com/ArchiveBox/ArchiveBox/pull/2018/files)

</details>

## GitHub Analytics

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=codeCraft-Ritik&theme=tokyonight" alt="GitHub statistics">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=codeCraft-Ritik&theme=tokyonight" alt="Most committed languages">
</p>
<p align="center">
  <img width="72%" src="https://streak-stats.demolab.com/?user=codeCraft-Ritik&theme=tokyonight&hide_border=true&ring=67E8F9&fire=A78BFA&currStreakLabel=67E8F9" alt="GitHub contribution streak">
</p>

## Contribution Activity

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=codeCraft-Ritik&theme=tokyonight" alt="Contribution overview">
  <img width="100%" src="https://ghchart.rshah.org/38BDF8/codeCraft-Ritik" alt="Contribution calendar">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=codeCraft-Ritik&theme=tokyonight" alt="Repositories by language">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=codeCraft-Ritik&theme=tokyonight&timeZone=Asia%2FKolkata" alt="Commits by time of day in India">
</p>

<p align="center"><a href="https://github.com/codeCraft-Ritik?tab=overview">GitHub activity ↗</a> &nbsp; · &nbsp; <a href="https://github.com/pulls?q=is%3Apr+author%3AcodeCraft-Ritik+is%3Amerged">Merged pull requests ↗</a></p>

## Problem Solving

I practise data structures and algorithms in **C++**, work through problems in **Python and Java**, and use **SQL** for relational queries. I compare time and space complexity and test edge cases before settling on a solution.

<a href="https://leetcode.com/u/0rP4PsqTIN/"><img src="https://img.shields.io/badge/LeetCode-View%20profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=FFA116&labelColor=101827" alt="My LeetCode profile"></a>

## Beyond the Code

The part of a project I remember most is often a small detail. A filename disappears after an upload. A tag works once. A road is flooded, but a map still suggests it. Those are the cases I want my tests to catch.

<p align="center"><strong>Think deeply. Build thoughtfully. Improve continuously.</strong></p>

## Let's Build Something Meaningful

I'm open to internships and open-source collaborations across full-stack engineering, data analytics and applied AI. If you're working on a developer tool or a data product, I'd love to hear what you're building.

<p align="center">
  <a href="https://new-portfolio-2026-sigma-puce.vercel.app/"><strong>Explore my portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/ritikkumar-21dec/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:kritik2131@gmail.com"><strong>kritik2131@gmail.com</strong></a>
</p>

<p align="center"><sub>© Ritik Kumar &nbsp; · &nbsp; Designed with curiosity. Built with code.</sub></p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=95&color=0:071A32,48:4630A4,100:007E91" alt="">

<!-- 3D icons © Microsoft Corporation · https://github.com/microsoft/fluentui-emoji/blob/main/LICENSE -->
