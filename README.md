# Exercise Tracker — Backend

A REST API backend for an exercise tracking application used by athletes, coaches, and admins — managing exercises, exercise plans, goals, and workout results. Built with Node.js, Express, and Sequelize, connected to a MySQL/MariaDB database (deployed on Amazon RDS).

> **Note:** This is the backend half of a two-repo project. The companion frontend repo (Vue) lives here: **[exercise-tracker-frontend](https://github.com/chloewalkerrr/exercise-tracker-frontend.git)** — the two work together as a single application.

This was a **group project** built by a team of four as part of CMSC 4123 (Software Engineering IV), following Agile/Scrum methodology across three two-week sprints. We worked in feature branches off a shared `dev` branch, used pull requests to review each other's work, and set up GitHub Actions to auto-deploy to AWS on merge. The backend also includes automated tests (Jest) run via GitHub Actions.

## Tech stack

- Node.js / Express
- Sequelize ORM
- MySQL / MariaDB (Amazon RDS)
- JWT-based authentication and role-based authorization (admin / coach / athlete)
- Jest (automated testing)
- Git & GitHub (feature branches, pull requests, code review)
- GitHub Actions (CI/CD deploy pipeline to AWS)

## What it does

Provides the API for the Exercise Tracker system — authentication, user management, exercises, exercise plans, goals, and recorded workout results — with role-based access for admins, coaches, and athletes.

## My role

I was one of four contributors on this team. I built the **results tracking feature end-to-end** on the backend — the result model, controller, and routes used to record and retrieve athlete exercise results, including enhanced queries that join result data with exercise details. Full commit history is preserved in this repo.

---

**Note:** This repository was copied from the [original team project](https://github.com/Heibetz/project3-backend) to showcase in my personal portfolio. The code is our team's original work from the course.

**AI disclosure:** This README's wording was drafted with AI assistance and reviewed by me.
