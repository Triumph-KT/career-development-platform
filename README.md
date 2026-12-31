# Provenpath

A career platform for people looking for work in any field. It takes a person from choosing a career, through
preparing and proving what they can do, to applying for jobs and finding funded opportunities.

**Live:** https://outjobbed.siliktech.com · **Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

## The journey
| Stage | What a person gets |
|---|---|
| **Choose** | A short setup around up to three careers; 32 technology and 28 business careers, each with interview-ready and job-ready scores |
| **Learn** | Certificate courses in Python, Go, C++ and Rust; actuarial Exam P and Exam FM preparation with timed and untimed practice |
| **Practise** | Programming in nine languages, SQL, data science, ML, hardware and digital logic, networking, game development, quantitative finance, a real Linux system, and interview-style case problems across business and technology domains |
| **Prove** | Timed skill tests, career badges, proctored certifications with signed verifiable credentials, a public profile that marks each claim verified or stated, and a calibration test with a career roadmap and PDF report |
| **Interview** | All five hiring rounds, with spoken answers transcribed in the browser and scored against rubrics |
| **Get coached** | An AI career coach and a tutor whose models run on the person's own device |
| **Apply** | Openings from employers' own job boards in every field, match scores, skill gaps, application tracking, hiring trends and a weekly email report |
| **Go further** | Scholarships, funded masters, fellowships, grants, competitions and more, tracked like jobs |
| **Institutions** | Accounts for universities, schools, coaches and recruiters: verified work email, cohorts, vouchers and student progress |

## Status
Live. Payments are not connected and premium enforcement is off. Certification exam content is mock content, labelled
as such, pending vetted items and legal review. Some newer areas are covered by automated tests and not yet by a
signed-in walk of the live site.

## Built on open source
The in-browser engines are existing open-source projects that the platform integrates: v86 and Debian (Linux), clang,
the Go toolchain, TeaVM/javac, Roslyn and Pyodide (languages), SQLite, Icarus Verilog, NVC, ngspice, Yosys, OpenSCAD and
OpenCascade (tools), three.js (3D), WebLLM and whisper.cpp (models), with Kenney's CC0 game assets. The quantitative
finance section adapts MIT-licensed code and problems from
[zetamac](https://github.com/christopherojo/zetamac), [market-math](https://github.com/dayaveer1/market-math) and
[quant-question-bank](https://github.com/ctt062/quant-question-bank).

## The one rule
No server ever runs a person's code. Compilers, the Linux machine, simulators, speech recognition and AI models run
on their own hardware through WebAssembly and WebGPU / WebGL 2.

## Stack
Go · PostgreSQL · S3-compatible object storage · Next.js / TypeScript · WebAssembly · WebGPU / WebGL 2 · OpenID Connect

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
