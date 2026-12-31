# outjobbed

Career preparation that runs in the learner's browser: find real openings, measure readiness, practise the missing
skills in real tools, and track how you solve problems.

**Live:** https://outjobbed.siliktech.com · **Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

## What it does
- Jobs: openings read from employers' own job boards, ranked by match score (470,830 open cards on 2026-12-27).
- Practice: programming in nine languages, SQL, data science, ML, digital logic, CAD, game development, networking,
  28 business domains, and a real Linux system, all executed client side.
- Skill tests, proctored certifications with signed verifiable credentials, public verified profile.
- An in-browser AI tutor (WebGPU or WebGL 2) and a browser model trainer.

## The one rule
No server ever runs a learner's code. Compilers, the Linux machine, simulators and models run as WebAssembly and
GPU shaders on the learner's own hardware. The server serves content, keeps accounts and grades reports.

## Stack
Go · PostgreSQL · Next.js / TypeScript · WebAssembly · WebGPU / WebGL 2 · v86 · Pyodide · clang, Go, Java, C# compilers
in the browser · OpenID Connect

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
