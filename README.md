# Brad López

Full-stack developer in Madrid: Node.js and TypeScript on the server, React (and Angular
when the project calls for it) on the client. EU citizen.

At work I maintain production codebases: refactoring legacy code and setting up CI/CD
and automated quality checks. That code is private, so the projects below are where
you can see how I work.

## Projects

**[reservas](https://github.com/BradLopez13/reservas)** · [live demo](https://reservas-web-two.vercel.app)
What happens when 50 people book the last free court at the same moment? Three strategies
(`SELECT … FOR UPDATE`, optimistic versioning and a PostgreSQL `EXCLUDE` constraint), each
tested against real PostgreSQL with Testcontainers: exactly one booking wins. Also opaque
cookie sessions with Argon2id, idempotency keys and login rate limiting, plus a React
frontend in English and Spanish with an end-to-end Playwright test.
Fastify · PostgreSQL · Drizzle · Zod · React · Playwright · GitHub Actions

**[casino_online](https://github.com/BradLopez13/casino_online)** · [live demo](https://casino-online-nu.vercel.app)
Final project of my Higher Technician diploma in web development (2025). A play-money casino in Angular 19 and
Firebase, with the Firestore security rules covered by 21 emulator tests and lazy-loaded
routes that keep the initial bundle under 500 kB.

The `java-*`, `csharp-*` and `python-*` repositories are 2023 coursework, kept as they were.

## How I work

- **Decisions before code.** Projects start with short architecture decision records:
  the problem, the options, why this one. In reservas, for example, why a PostgreSQL
  `EXCLUDE` constraint guards production and why sessions are opaque cookies instead
  of JWTs. [Read the ADRs](https://github.com/BradLopez13/reservas/tree/main/docs/adr).
- **Structure only where there is something to protect.** The API is hexagonal: use cases
  see only ports, and a single composition root decides which implementation each one gets,
  because the booking rules (no double booking, slots in Madrid time, cancellation window)
  must not depend on Fastify or Drizzle. The web has no domain, so it gets no such layer:
  screen → hook as view model → dumb view, over a cached query layer.
- **One contract, both ends.** Zod schemas in a shared package validate every HTTP request
  on the server and every response on the client.
- **Invariants tested against the real thing.** Concurrency runs against PostgreSQL in
  Testcontainers, not mocks, and CI runs the same suite plus an end-to-end test.
- **AI-assisted, human-owned.** I design the architecture and make the decisions; AI helps
  me implement them. Nothing merges without review and green tests.

## Contact

[LinkedIn](https://www.linkedin.com/in/bradlopezbasantes) · bradlopezbasantes@gmail.com
