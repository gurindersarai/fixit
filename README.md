# FixIt

FixIt is a repair booking platform. Customers book repairs, technicians accept and update jobs, and admins manage everything. It's close to work you already do (Watchcare), so you can focus on doing it properly instead of working out what to build.

## Stack

- Backend: Laravel (PHP 8.5)
- Database: PostgreSQL
- Cache/queue: Redis
- Frontend: React + TypeScript (Vite)

A Laravel REST API, a separate React + TypeScript frontend built with Vite, MySQL, Redis, everything in Docker, with CI on GitHub Actions.

## Prerequisites

List what must be installed (WSL2 + Ubuntu, Docker Desktop, PHP, Composer, Node via nvm, Git).

## Setup from a fresh clone (WSL)

1. Clone the repo
2. Backend: install dependencies, copy `.env`, generate the key
3. Frontend: install dependencies
4. Run both dev servers

## Project structure

- `api/` – Laravel backend
- `web/` – React frontend

## Workflow

Every change goes through a pull request. `main` is protected.