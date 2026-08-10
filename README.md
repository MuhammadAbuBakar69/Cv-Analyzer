<h1 align="center">📄 CV Analyzer</h1>
<p align="center"><b>AI-powered CV/resume analysis tool for students — ATS scoring, instant feedback, and improvement suggestions.</b></p>

<p align="center">
  <a href="https://cv-analyzer-rosy.vercel.app"><img src="https://img.shields.io/badge/Live%20Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/status-active-success?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/PDF.js-FF3D00?style=for-the-badge" />
</p>

## ✨ Features

- **Resume upload** — drag & drop PDF parsing via `pdfjs-dist`
- **ATS scoring** — instant compatibility check against applicant tracking systems
- **Score breakdown** — visual gauge, circle, and badge components for section-level scores
- **Summary & details** — AI-generated feedback on strengths and weak spots
- **File uploader** — secure client-side file handling via `react-dropzone`

## 🧱 Tech Stack

| Layer | Tech |
|---|---|
| Framework | React Router v7 |
| PDF | pdfjs-dist |
| Styling | Tailwind CSS |
| State | Zustand |
| Deploy | Docker + Vercel |

## 📁 Structure

```
app/
├── components/       # ATS, ScoreGauge, ScoreCircle, FileUploader, ResumeCard, Navbar
├── lib/               # pdf2img, puter (storage), utils
├── routes/            # home, auth, resume analysis pages
└── root.tsx
```

## 🚀 Getting Started

```bash
npm install
npm run dev
```

Or via Docker:
```bash
docker build -t cv-analyzer .
docker run -p 3000:3000 cv-analyzer
```

---

<p align="center"><i>Helping students land their first job with AI-powered resume analysis.</i></p>
