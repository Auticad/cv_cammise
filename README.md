# CV Online — Cammise Pietro
 
<p align="center">
  <strong>Curriculum vitae online, pubblicato su GitHub Pages</strong><br/>
  Data &amp; BI Analyst · Java &amp; AI Developer<br/><br/>
  <a href="https://auticad.github.io/cv_cammise">CV su GitHub Pages</a> · <a href="https://auticad.github.io/CV-Portfolio-Web/">Portfolio</a>
</p>
---
 
## Panoramica
 
> **English summary.** Online CV of Pietro Cammise (Data & BI Analyst · Java & AI Developer): a static HTML/CSS page on GitHub Pages that shows the CV as a PDF and lets visitors download it. No framework, deployed with GitHub Actions.
 
CV personale di Pietro Cammise, pubblicato come sito statico su GitHub Pages: una pagina HTML e CSS, senza framework né dipendenze, che mostra il CV in PDF e ne permette il download.
 
---
 
## Stack tecnico
 
<p align="center">
  <img src="https://img.shields.io/badge/HTML5-struttura-f7c948?style=for-the-badge&logo=html5&logoColor=1a1a1a" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-stile-4a6cf7?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/GitHub_Pages-deploy-f7c948?style=for-the-badge&logo=github&logoColor=1a1a1a" alt="GitHub Pages"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Deploy-automatico_via_Actions-f7c948?style=flat-square&logo=githubactions&logoColor=1a1a1a" alt="GitHub Actions"/>
</p>
---
 
## Struttura del repository
 
```
cv_cammise/
├── docs/                   # Sorgente del sito pubblicato su GitHub Pages
│   ├── index.html          # pagina con il visualizzatore del CV
│   └── CV_Pietro_Cammise.pdf  # CV aggiornato
├── .github/
│   └── workflows/          # Pipeline di deploy automatico
├── .nojekyll               # Disabilita Jekyll — serve file statici puri
└── README.md
```
 
---
 
## Profilo
 
| Area | Dettaglio |
|---|---|
| Data & BI | Power BI · DAX · SQL (MySQL, PostgreSQL, SQL Server) · Python · Microsoft Fabric |
| Sviluppo Java | Java 21 · Spring Boot · Spring Security · JUnit · Testcontainers · React |
| AI applicata | Spring AI · tool calling · RAG con pgvector e Qdrant · OpenAI e Claude |
| Automazione e deploy | Docker Compose · GitHub Actions · n8n · VPS Linux con Caddy |
| Formazione recente | Sviluppatore Java e Agentic AI (240 ore, dicembre 2026) |
| Progettazione 2D/3D | AutoCAD · Revit Architettura · Fusion 360 · Inventor |
| Certificazioni | Autodesk Certified User — AutoCAD (Certiport, 2023) · Coursera Power BI |
 
---
 
## Come visualizzare in locale
 
```bash
git clone https://github.com/Auticad/cv_cammise.git
cd cv_cammise
# Apri docs/index.html nel browser — oppure usa un server locale:
python -m http.server 8080 --directory docs
# Vai su http://localhost:8080
```
 
---
 
## Deploy
 
Il sito è pubblicato con **GitHub Pages** tramite il workflow `.github/workflows/deploy.yml`: a ogni push su `main` controlla che `docs/index.html` e il PDF esistano, poi pubblica il contenuto di `docs/`.
 
---
 
## Progetti correlati
 
| Progetto | Descrizione | Link |
|---|---|---|
| `CV-Portfolio-Web` | Portfolio con 10 progetti selezionati | [auticad.github.io/CV-Portfolio-Web](https://auticad.github.io/CV-Portfolio-Web/) |
| `retail-analytics-omnichannel` | Spring Boot, MySQL, React, Power BI, Spring AI | [github.com/Auticad/retail-analytics-omnichannel](https://github.com/Auticad/retail-analytics-omnichannel) |
| `JobFinder` | Portale di ricerca lavoro con punteggio spiegato | [github.com/Auticad/JobFinder](https://github.com/Auticad/JobFinder) |
 
---
 
## Contatti
 
<p align="center">
  <a href="mailto:pietro_cam@hotmail.com">pietro_cam@hotmail.com</a>
  &nbsp;·&nbsp;
  <a href="https://auticad.github.io/CV-Portfolio-Web/">Portfolio</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/pietrocammise">LinkedIn</a>
</p>
 
---
 
## Diritti
 
Il contenuto del CV è © 2026 Pietro Cammise, tutti i diritti riservati. Il repository è pubblico per essere consultato; non è concessa licenza di riuso del testo e del PDF.
