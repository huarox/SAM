# SAM — Specific Access Memory

A memory-first platform for storing, organizing, and selectively sharing personal media.

SAM is designed as a **private, structured alternative** to chat-based and social media platforms. It treats memories as first-class objects—persistent, contextual, and owned by the user.

---

## Core Idea

> Capture once. Organize automatically. Share intentionally.

SAM is not:

* A social network
* A messaging app
* An engagement-driven platform

SAM is:

* A **personal memory system**
* A **context-aware archive**
* A **selective sharing tool**

---

## Key Features (MVP)

### Memory Objects

Each memory includes:

* Media (photo/video)
* Timestamp (auto + editable)
* Location (GPS or manual)
* Tags (people, custom labels)
* Optional description
* Clear ownership model

---

### Smart Clustering

Memories are automatically grouped into:

* Trips
* Events
* Days

Based on:

* Time proximity
* Location data
* (Optional) AI-assisted grouping

---

### Shared Memory Streams

* Share individual memories or full clusters
* Collaborative timelines without duplication
* Permission-based access (view/edit)

---

### Personal Archive

Multiple views:

* Timeline
* Map
* Event/Trip view

---

## Design Principles

Inspired by:

* Dieter Rams — *“Less, but better”*
* Teenage Engineering — functional minimalism
* Apple Human Interface Guidelines

Design goals:

* Clarity over decoration
* Strong grid and spacing system
* Minimal color usage
* No addictive UX patterns

---

## Tech Stack (Planned)

### Frontend

* Next.js (App Router)
* TypeScript
* Tailwind CSS

### Backend

* Node.js / Next.js API routes
* PostgreSQL (metadata)
* S3-compatible storage (media)

### Auth

* OAuth (Google, Apple)
* Email/password fallback

---

## Architecture Overview

* Media stored in object storage
* Metadata stored in relational DB
* API-first design for future mobile apps
* Stateless frontend

---

## Project Structure (Planned)

```
/sam
  /apps
    /web        # Next.js frontend
  /packages
    /ui         # Shared UI components
    /config     # Shared configs (ts, eslint)
  /backend
    /api        # API routes / services
    /db         # Database schema & migrations
```

---

## Roadmap

### Phase 1 — MVP

* Memory upload
* Timeline view
* Basic clustering
* Simple sharing

### Phase 2

* Advanced clustering
* Map view
* Permissions system

### Phase 3

* AI-assisted grouping
* Search & filtering
* iOS app adaptation

---

## Future Direction

SAM is designed to evolve into:

* A native iOS application
* A long-term personal memory infrastructure
* A privacy-first alternative to mainstream platforms

---

## Status

Early-stage — architecture & MVP development

---

## License

TBD

---

## Author

Felix Huber
