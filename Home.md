# URL Shortener Wiki

Welcome to the documentation for the URL Shortener project. This wiki tracks the design, architectural decisions, and implementation phases of a production-ready URL shortening service.

## 🚀 Project Overview
The goal of this project is to build a scalable, maintainable URL shortener while adhering to the principle of **incremental complexity**. Instead of over-engineering from day one, the system is built in deliberate phases, adding features only when justified by requirements or performance data.

## 🛠️ Tech Stack
- **Language/Framework:** Java 21, Spring Boot 4.1.1
- **Database:** PostgreSQL (Neon)
- **Cache:** Redis (Upstash)
- **Infrastructure:** Render (Docker Containers)
- **DNS/Proxy:** Cloudflare (Optional)

## 📖 Wiki Navigation
- **[Architecture](./Architechture.md)**: A high-level overview of the system design, including Mermaid diagrams of the request flow, deployment architecture, and the data model.
- **[Architecture Decisions](./architecture-decisions.md.md)**: A comprehensive log of Architecture Decision Records (ADRs) explaining the *why* behind every major technical choice.

## 📅 Build Roadmap
The project follows a phased implementation strategy:
1. **Phase 0: MVP** — Core shortening and redirection (Postgres only).
2. **Phase 1: Validation & Expiry** — Input sanitization and link TTLs.
3. **Phase 2: Redis Cache-Aside** — Performance optimization for redirects.
4. **Phase 3: Rate Limiting** — Abuse protection using Redis.
5. **Phase 4: SSRF Protection** — Security hardening against internal redirects.
6. **Phase 5: Click Analytics** — Privacy-preserving traffic tracking.
7. **Phase 6: Testing** — Load and chaos testing to verify stability.

---
*This wiki serves as a living document of the project's evolution.*
