# Emial-voice-assistant
# Voice Smart Email Assistant

A full-stack AI email assistant that combines voice interaction, smart email automation, and modern dashboard design.

## About the project

This project is designed to help professionals, entrepreneurs, and teams manage email with less typing and more intelligence. It uses voice commands, OpenAI-powered email composition, and structured inbox workflows to make email faster and more intuitive.

## Aim

- Enable faster email creation through voice and AI assistance
- Reduce repetitive email writing with draft generation, reply suggestions, and tone control
- Provide a modern, responsive UI for composing, tracking, and reviewing messages
- Offer a deploy-ready architecture for cloud and local environments

## Uses

- Compose new emails with voice prompts
- Generate replies, summaries, or follow-up drafts automatically
- Manage email-like workflows, including contacts and templates
- Integrate with backend services for authentication and secure mail delivery

## Advantages

- **Voice-first experience:** Speak email commands instead of typing every line
- **AI-driven text generation:** Use OpenAI to draft professional emails and improve copy
- **Modular architecture:** Separate frontend and backend code for easier maintenance and deployment
- **Multi-cloud deploy-ready:** Ready for Vercel, Render, or Docker Compose environments
- **Modern UI stack:** Next.js + Tailwind CSS for responsive and animated interfaces

## Key features

- Email composition via voice command
- AI-powered draft creation and editing
- Express backend with JWT auth and SMTP email delivery
- MongoDB storage for users, contacts, and message history
- Deployment templates for Vercel, Render, and Docker

## Repository structure

- `frontend/` — Next.js UI and client code
- `backend/` — Express API, auth, email workflows, OpenAI routes
- `deploy/` — deployment configuration files
- `docker-compose.yml` — local stack with MongoDB, backend, frontend

## How it works

1. The user speaks an email command or prompt into the frontend voice interface.
2. The frontend sends the text to the backend API.
3. The backend validates the request, applies auth if enabled, and forwards the prompt to OpenAI.
4. OpenAI returns an email draft, reply, or summary.
5. The backend may store the draft and send it through SMTP when requested.
6. The frontend displays the generated message and lets the user edit or send it.

## Target users

- Busy professionals who need faster email drafting
- Sales or support teams who want consistent, high-quality replies
- Entrepreneurs who want a smarter email workflow
- Remote teams that need a deployable cloud-ready solution

## Technology stack

- **Frontend:** Next.js, React, Tailwind CSS, Framer Motion, SWR, Zustand
- **Backend:** Node.js, Express, TypeScript, Mongoose, JWT auth
- **AI integration:** OpenAI API for drafting, summarization, and tone control
- **Email:** Nodemailer + SMTP for secure mail delivery
- **Database:** MongoDB for user and contact storage

## Benefits

- Saves time by reducing repetitive typing
- Improves email quality with AI-generated phrasing and tone suggestions
- Supports a clean separation between UI and backend logic
- Deploys cleanly to modern hosting platforms
- Works locally in Docker for development and testing

## Deployment overview

- **Vercel:** best for monorepo serverless deployment using `vercel.json`
- **Render:** good for separate backend/frontend services using `render.yaml`
- **Docker:** ideal for local full-stack development with `docker-compose.yml`

## Future improvements

- Add full email inbox integration with IMAP/SMTP sync
- Support multi-language voice commands and draft generation
- Add OAuth login providers like Google and Microsoft
- Implement a full analytics dashboard for email usage
- Add role-based admin controls and team collaboration features

