# CloudPilot

- **Status:** confirmed from my own description. The public README (github.com/AnuragR3k/CloudPilot) is the default Vite React template, so it adds no feature detail.
- **One-line:** A project and deployment dashboard with JWT login and per-user projects, deployed on Render.

## Stack

- Frontend: React, Vite
- Backend: Node.js, Express.js, REST API
- Database: PostgreSQL through Supabase
- Auth: JWT
- Deployment: Render (my own description)

## What it does

- Project and deployment dashboard.
- JWT login, with projects scoped per user.
- Create, read, and delete project APIs.
- System-health view.
- Deployment activity and configuration screens.

## How it fits together

The React/Vite frontend talks to a Node/Express REST API. Project data lives in PostgreSQL on Supabase. JWT identifies the signed-in user so each user sees their own projects. The app is deployed on Render.

## Interview angles

- Full-stack JavaScript: React/Vite frontend and Node/Express API.
- Auth: JWT login with per-user data scoping.
- Database: PostgreSQL through Supabase.
- Deployment: live on Render.

## Not included / unverified

- No confirmed test suite, CI setup, or metrics.
- Do not claim extra features such as payments, teams, roles, or real-time updates. None were confirmed.
