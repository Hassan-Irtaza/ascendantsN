# NovaWorks AI Project Manager CRM

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-AI-8E75B2?logo=googlegemini&logoColor=white)

An AI-assisted project management CRM. An admin pastes a meeting transcript, and the AI extracts the agreed projects, assigns a project manager, breaks the work into tasks, assigns engineers and sets deadlines. Built by team Ascendants.

## Features

- **Transcript to projects:** Gemini reads a meeting transcript and returns structured projects and tasks, using only the final agreed values.
- **Validation and correction:** invalid AI output (HTTP 422) opens a correction form before anything is saved.
- **Three roles:** Admin, Manager and Agent, each with its own routes and data scope.
- **Projects, tasks and team directory** with search, sorting and responsive layouts down to 360px.
- **Mock mode** (`VITE_USE_MOCK=true`) with demo accounts for presentations.

## Tech stack

React 18, Vite 6, Tailwind CSS, React Router 6, Supabase, Google Gemini, Python end-to-end tests, deployable to Vercel or Cloudflare.

## Run locally

```sh
cp .env.example .env   # add your Supabase and Gemini keys
npm install
npm run dev
```

## More docs

- [`README_FRONTEND.md`](README_FRONTEND.md): screens, roles and demo accounts
- [`FRONTEND_HANDOFF.md`](FRONTEND_HANDOFF.md): API contract for the backend

## Team

Forked from [Faiq-Zulfiqar/ascendants](https://github.com/Faiq-Zulfiqar/ascendants). Contributors include Syed Hassan Irtaza.
