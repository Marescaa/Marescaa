<h1 align="center">Francisco Maresca</h1>
<h3 align="center">Data Analyst · Python Developer · Physics & Data Science Student @ UBA</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/marescafrancisco/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:marescafran0@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Buenos%20Aires,%20Argentina-555555?style=flat-square&logo=googlemaps&logoColor=white" alt="Location"/>
  <img src="https://img.shields.io/badge/Open%20to%20work-2EA44F?style=flat-square" alt="Open to work"/>
</p>

<p align="center">
  <img src="cat/cat.gif" width="480" alt="Pixel-art cat that sleeps with no commits and grows as I commit more"/>
</p>

---

## 🚀 Latest launch — WaveMascot

<p align="center">
  <a href="https://github.com/Marescaa/wavemascot"><img src="assets/wavemascot-island.gif" width="720" alt="The Dynamic Island for Claude Code: three sessions, a permission request answered with Allow, and a task-done notice"/></a>
</p>

**[WaveMascot](https://github.com/Marescaa/wavemascot)** is **the Dynamic Island for Claude Code** — for **Windows and macOS**. All your sessions live in a glass pill at the top of your screen: how much time is left, **Allow or Deny** when Claude asks for permission, and a heads-up when it's done. Plus **Wave**, a pixel-art mascot that goes looking for you, and **Telegram** alerts for when you're away.

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/wm-isla-abierta.png" alt="The island open with three sessions, progress bars and usage"/><br/><sub><b>Every session</b> · progress, tokens, time left</sub></td>
    <td align="center" width="33%"><img src="assets/wm-isla-permiso.png" alt="The island asking for permission with Deny and Allow buttons"/><br/><sub><b>Allow or Deny</b> from the island</sub></td>
    <td align="center" width="33%"><img src="assets/wm-isla-aviso.png" alt="The island saying a chat is done, with its duration and project"/><br/><sub><b>Done alerts</b> with chat and project</sub></td>
  </tr>
</table>

- Hooks into Claude Code's event system; never blocks or slows down the CLI
- **Dynamic Island** with live time-left estimates, token usage, sub-agents and one-click jump to each session's terminal; drag it to any edge of any monitor
- Approve permissions from the island, the mascot's card or your phone via **Telegram** — whichever you answer first wins
- Five visual styles, outfits, custom sprites and sounds · companion mode · English, Spanish & Portuguese
- Installers for Windows and macOS (Apple Silicon & Intel), automatic updates on Windows

<p align="center">
  <a href="https://github.com/Marescaa/wavemascot/releases/latest/download/WaveMascot-Setup.exe"><img src="https://img.shields.io/badge/Download-Windows-0A66C2?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"/></a>
  <a href="https://github.com/Marescaa/wavemascot/releases/latest"><img src="https://img.shields.io/badge/Download-macOS-1F1F1F?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS"/></a>
  <a href="https://github.com/Marescaa/wavemascot/releases/latest"><img src="https://img.shields.io/github/v/release/Marescaa/wavemascot?style=for-the-badge&label=release&color=d97757" alt="Latest release"/></a>
  <img src="https://img.shields.io/badge/Python-PyQt6-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python · PyQt6"/>
</p>

## 🔬 Research engineering — μMachining

<p align="center">
  <a href="https://github.com/meilantiago/uMachining"><img src="assets/umachining-interface.png" width="720" alt="μMachining control interface with live position, following-error and loop-output telemetry"/></a>
</p>

**[μMachining](https://github.com/meilantiago/uMachining)** is the closed-loop motion-control firmware for a linear axis of a laser-micromachining setup, built with **Tiago Meilán**. A stepper motor is driven with **field-oriented control (FOC)** instead of steps, and a 21-bit magnetic encoder closes the loop, holding micrometre-level following error over the full travel.

- Cascaded position → velocity → field loops at **~20 kHz** on a dedicated RP2040 core
- Automatic encoder and commutation calibration, learned anti-cogging, homing and following-error safety cut-off
- 1 kHz binary telemetry plus Python tooling: live control GUI, gain sweeps and error decomposition

| Following error (moving) | Error at rest | Encoder resolution | Travel |
|:---:|:---:|:---:|:---:|
| **1.2–1.9 µm RMS** | **0.002 µm** | **0.08 nm / count** | 255 mm |

<p align="center">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/RP2040-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="RP2040"/>
  <img src="https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white" alt="PlatformIO"/>
  <img src="https://img.shields.io/badge/Python-PyQt-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
</p>

## About me

I'm an advanced **Physics** and **Data Science** student at the **University of Buenos Aires (UBA)** with hands-on experience in data analysis, process automation and machine learning with Python.

- 🔬 **2+ years as a Data Analyst** in a UBA physics lab — building data-cleaning pipelines, automated statistical reporting and model validation for research teams.
- 📊 Comfortable across the analytics stack: **Python, SQL, BigQuery, Power BI** and ETL workflows.
- 🛠️ Recently shipped **[WaveMascot](https://github.com/Marescaa/wavemascot)**, the Dynamic Island for Claude Code (Python + PyQt6) — a glass pill with live sessions, Allow/Deny and Telegram alerts — from code to Windows/macOS installers and versioned releases.
- 🤖 Exploring **LLM tooling** (RAG, MCP, Claude API, agent hooks) and workflow automation with **n8n**.
- 🎯 Looking for **Data Analyst, Business Intelligence or Junior Data Scientist** roles.

## Other projects

| Project | Description | Stack |
|---|---|---|
| [**UFCfop**](https://github.com/Marescaa/UFCfop) | Supervised binary classifier that predicts UFC fight outcomes using only pre-fight historical statistics. End-to-end pipeline: data collection, feature engineering, training and evaluation (precision, recall, AUC-ROC). | Python · scikit-learn · Pandas · Jupyter |

## Tech stack

**Languages & data**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logoColor=white"/>
<img src="https://img.shields.io/badge/PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white"/>

**Cloud, BI & tooling**
<br/>
<img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white"/>
<img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/Claude%20API-D97757?style=for-the-badge&logo=anthropic&logoColor=white"/>

## Certifications

| Certification | Issuer | Date |
|---|---|---|
| Building with the Claude API | Anthropic | Mar 2026 |
| Claude Code in Action | Anthropic | Mar 2026 |
| Cloud Computing Fundamentals | Educative | Mar 2026 |
| Perform Predictive Data Analysis in BigQuery — Skill Badge | Google Cloud | Feb 2026 |
| Analyze BigQuery Data in Connected Sheets — Skill Badge | Google Cloud | Feb 2026 |
| Introduction to Power BI | YPF Foundation | Apr 2026 |

## Experience

- **Data Analyst — Physics Laboratory**, University of Buenos Aires · *Jul 2023 – Dec 2025*
- **Private Tutor — Mathematics & Physics**, Freelance · *Mar 2024 – Dec 2025*
- **Administrative Assistant — Healthcare**, Private Medical Practice · *2020 – 2025*

## Education

- **B.Sc. in Physical Sciences** — University of Buenos Aires (UBA) · *2023 – Present*
- **B.Sc. in Data Science** — University of Buenos Aires (UBA) · *In progress*

## Languages

Spanish (native) · English (B2, fluent technical reading)
