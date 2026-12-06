# AI SQL Query Explainer — Frontend

[![CI](https://github.com/Ru-Rus/sql-query-explainer-frontend/actions/workflows/ci.yml/badge.svg)](https://github.com/Ru-Rus/sql-query-explainer-frontend/actions/workflows/ci.yml)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](./LICENSE)
[![Case Study](https://img.shields.io/badge/Portfolio-Case%20Study-4F46E5?style=flat-square&logo=googlechrome&logoColor=white)](https://portfolio-2026-pi-green.vercel.app/projects/sql-query-explainer)

A React + TypeScript single-page app powered by Google Gemini for structured 4-part SQL analysis, performance diagnostics, ERD descriptions, and optimization suggestions.

> **Companion Repository:** Pairs with [`sql-query-explainer-backend`](https://github.com/Ru-Rus/sql-query-explainer-backend) (FastAPI + SQL validation guards + Gemini).

## Request Flow

```mermaid
flowchart LR
  Editor["CodeMirror SQL Editor\n(QueryInput.tsx)"] -->|POST /api/explain| API["FastAPI Backend\n(sql-query-explainer-backend)"]
  API -->|SQL Validation + Rate Limit| Gemini["Google Gemini API"]
  Gemini -->|4-Part Structured JSON| View["Explanation View\n(Copy, Markdown Export, ?q= Share URL)"]
  View <--> Cache["localStorage\n(History Cache & Daily Counter)"]
```

## Tech Stack

- **React 19** with TypeScript
- **Vite 8** — build tool and dev server
- **Tailwind CSS v4** — styling with dark/light mode support
- **CodeMirror** — SQL syntax highlighting editor
- **lz-string** — query compression for shareable URLs

## Features

- SQL syntax highlighting via CodeMirror
- Plain-English explanation, performance issues, ERD description, optimizations
- Copy to clipboard on each result section
- Export results as a markdown file
- Share a query via a compressed URL (`?q=...`)
- Dark/light mode toggle
- Query history (last 10, localStorage)
- History cache — same query loads instantly without an API call
- Daily usage counter (10 queries/day, localStorage)
- Loading skeleton while waiting for Gemini

## Project Structure

```text
src/
├── api.ts                 # Backend API client for POST /api/explain
├── App.tsx                # Main state, history cache, and URL sharing (?q=)
├── constants.ts           # Sample queries and daily quota limits
├── components/
│   ├── QueryInput.tsx     # CodeMirror SQL editor and submit controls
│   ├── Explanation.tsx    # 4-part analysis cards, copy, and Markdown export
│   ├── Skeleton.tsx       # Loading skeleton state
│   └── ThemeToggle.tsx    # Dark/light mode switch
└── tests/                 # Vitest + Testing Library unit tests
```

## Setup

```bash
npm install
cp .env.example .env
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `VITE_API_URL` | No | Backend URL. Defaults to `http://localhost:8000` |

## Running

```bash
npm run dev
```

Requires the backend running at `VITE_API_URL`. See backend README.

## Running Tests

```bash
npm run test
