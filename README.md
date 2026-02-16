# 🌍 Next.js Multi-Language Documentation Portal

A high-performance, containerized documentation platform built with **Next.js (App Router)**.
Designed for scalability and global audiences with ISR, internationalization, and full-text search support.

---

## 🚀 Overview

This project is a modern documentation system that delivers:

* Static performance with dynamic flexibility (ISR)
* Multi-language support
* Searchable documentation
* API reference integration
* Interactive developer-friendly UI

Optimized for production environments using Docker.

---

## ✨ Key Features

### ⚡ Incremental Static Regeneration (ISR)

* Pre-rendered documentation pages
* Automatic revalidation every **60 seconds**
* Combines static performance with fresh content

### 🌎 Internationalization (i18n)

Supports multiple languages:

* English (en)
* Spanish (es)
* French (fr)
* German (de)

Sub-path routing example:

```
/en/docs/...
/es/docs/...
```

Includes built-in language switcher.

### 🔎 Full-Text Search

* Client-side search functionality
* Fast indexing using `flexsearch` (or simple client filtering)
* Search input accessible via:

```
data-testid="search-input"
```

### 📘 API Reference

* Integrated Swagger UI
* Accessible via:

```
/api-reference
```

### 🎨 Theming

* Dark / Light mode toggle
* Persistent user preference

### 🧩 Interactive UI Components

* Dynamic Table of Contents (TOC)
* Code block copy button
* Feedback widget
* Version selector

---

## 🐳 Setup & Running

### ✅ Prerequisites

* Docker & Docker Compose (recommended)
* Node.js (for local development)

---

## 🐳 Run with Docker (Recommended)

### 1️⃣ Create Environment File

```bash
cp .env.example .env
```

### 2️⃣ Build & Start Containers

```bash
docker-compose up --build
```

Access the application at:

👉 [http://localhost:3000](http://localhost:3000)

---

## 💻 Run Locally

### 1️⃣ Install Dependencies

```bash
npm install
```

### 2️⃣ Start Development Server

```bash
npm run dev
```

Application will run at:

👉 [http://localhost:3000](http://localhost:3000)

---

## 🏗 Architecture

### 🧠 Framework

* Next.js 15 (App Router)

### 🎨 Styling

* Tailwind CSS

### 📝 Content System

* Markdown files stored in:

  ```
  _docs/{version}/{lang}/
  ```

### 📚 Markdown Processing

* `remark-html`
* `react-markdown`

### 🔍 Search Engine

* `flexsearch`
  or
* Custom client filtering via `/api/search`

### 🌐 Internationalization

* Locale routing handled in:

  ```
  middleware.ts
  ```
* Translation dictionaries located in:

  ```
  public/locales/
  ```

---

## 📁 Project Structure

```
src/
 ├── app/            # App Router pages & layouts
 ├── components/     # UI components (Header, Sidebar, Search, etc.)
 ├── lib/            # Utilities (Docs parsing, helpers)

_docs/               # Markdown documentation content
public/locales/      # I18n dictionaries
middleware.ts        # Locale routing logic
Dockerfile
docker-compose.yml
```

---

## 🔎 Requirement Verification

This project satisfies all core functional requirements:

| Requirement     | Status                                                 |
| --------------- | ------------------------------------------------------ |
| Docker Support  | ✅ Dockerfile & docker-compose.yml included             |
| ISR             | ✅ Pages use `revalidate = 60`                          |
| i18n            | ✅ Sub-path routing & language switcher                 |
| Search          | ✅ Functional search input & results                    |
| API Reference   | ✅ Swagger UI at `/api-reference`                       |
| UI Enhancements | ✅ Theme toggle, TOC, version selector, feedback widget |

---

## 📈 Performance Strategy

* Static pre-rendering for optimal load times
* Incremental regeneration for updated content
* Client-side search for fast UX
* Containerized deployment for consistent environments

---

## 🔮 Future Enhancements

* Server-side search indexing
* Analytics dashboard
* CMS integration
* Multi-version documentation comparison
* Authentication for private docs

---

## 📜 License

All rights reserved.
Copyright © Partnr 2025–26
