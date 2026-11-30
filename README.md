# Sanji — Voice-First Post-Prescription Care Companion

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-blue?style=for-the-badge&logo=github)](https://7860786.github.io/sanji-voice-care/)

**Live Application:** [https://7860786.github.io/sanji-voice-care/](https://7860786.github.io/sanji-voice-care/)

Sanji is a closed-loop voice care system connecting clinics (Clinic ID), patients (Patient ID), and family caregivers (Caregiver ID) for two-way meal-anchored medication adherence, caregiver relay, refill tracking, and red-flag escalation.

Built with pure client-side web technologies (HTML5, TailwindCSS, Web Speech API) and designed to run self-contained with **zero secret keys or API credentials**.

---

## Quick Start: One-Command Docker Run

You can build and run the entire application with a single command:

```bash
docker build -t sanji-voice-care . && docker run -p 8080:80 sanji-voice-care
```

Once running, access the application in your browser:
**[http://localhost:8080](http://localhost:8080)**

---

## Docker Details

- **Base Image:** `nginx:alpine` (ultra-lightweight footprint)
- **Container Port:** `80`
- **Host Port Mapping:** `8080:80`
- **Configuration:** Static HTML served via Nginx with zero environment variables or secrets required.

---

## Features

- **Voice-First Interaction:** Web Speech API integration for natural language conversations and care check-ins.
- **Closed-Loop Adherence:** Meal-anchored medication reminders and confirmation tracking.
- **Multi-Role Coordination:** Seamless coordination across Clinic, Patient, and Caregiver views.
- **Zero Configuration:** 100% self-contained client-side app requiring no external backend or secrets.
