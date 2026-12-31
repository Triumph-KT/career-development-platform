# Metrics

## Size (counted 2026-12-31)
| Measure | Value |
|---|---|
| Commits | 765 (2026-12-07 to 2026-12-29) |
| Application code | about 60,000 lines Go, 97,000 lines TypeScript/TSX |
| Go test code | about 20,000 lines |
| Test functions | about 550 Go, 440 web |
| API routes | about 250 |
| Database migrations | 36 |
| Linux drills | 1,880 across 188 commands |
| Problem files | about 17,900 (partly generator-written) |
| Reference solutions | 3,659 per language in SilikLang, C, C++, C#, Go and Java, beside Python |
| Business domains | 28, about 6,700 problems |
| Case problem files | about 11,000 |
| Certificate courses | 4 (Python, Go, C++, Rust), 12 sections each |
| Exam courses | 2 (actuarial P and FM), 26 modules |
| Job feed sources | 11,879 company boards and feeds across a dozen applicant-tracking systems |
| Careers covered with readiness scores | 32 technology, 28 business |

## Job search (live, 470,830 open cards of about 565,000 tracked openings, 2026-12-27)
| Search | Before | After, cold | After, cached |
|---|---|---|---|
| All jobs, best match | error at 10.1 s | 9.1 s | 2.8 s |
| One role | 3.1 s | 3.0 s | 0.14 s |
| Page 2 | 3.6 s | 3.3 s | 0.40 s |
| Text search | 1.3 s | 0.9 s | 0.5 s |
| Filtered | 0.9 s | 0.75 s | 0.19 s |

Ingest: 48 openings/s on 2 vCPUs. Fact extraction: 7.3 ms to 1.0 ms per description after literal pre-gating.

## Delivery (2026-12-16)
Problem catalog 280 KB to 40 KB gzipped; TypeScript compiler 9.1 MB to 1.7 MB. Home page first byte 0.22 s
(one request from a single client, 2026-12-31).

## In-browser AI
| Measure | Value |
|---|---|
| Browser model trainer, GPU vs CPU (Apple M1 Pro, 2026-12-16) | up to 9.8x (GAN), 8.4x (diffusion), 6.2x (transformer); small models faster on CPU |
| Tutor on WebGL 2 (M1, Firefox, 2026-12-21) | 3.4 s load, 12 to 14 tokens/s, 480 MB GPU memory (1.31 GB with the earlier model) |
| First hint names the right line (100 faulty programs) | 14 to 57; solution leaks 81 to 0 |

## Reliability checks
- 1,880-drill audit: 1,879 passed first time, 1 passed on retry (2026-12-09).
- Rewind timer stalls: about 50% to 0 in 40 rewinds.

## Test run (2026-12-31)
All Go test packages passed. Statement coverage of selected packages, without a database
(database-backed tests were likely skipped, so these are lower bounds):

| Package | Coverage |
|---|---|
| Presence | 98% |
| Grading | 93% |
| Billing | 93% |
| Career domains | 92% |
| Job feed | 87% |
| Single sign-on | 87% |
| Drill bank, problem bank | 80% |
