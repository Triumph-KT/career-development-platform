# Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[Next.js static app]
    VM[v86: Debian with systemd]
    TC[Compiler workers: C, C++, C#, Go, Java, JS, TS, Python, SilikLang]
    SIM[Simulators: SQL, HDL, SPICE, network, ML systems]
    AI[Tutor model and trainer: WebGPU / WebGL 2]
  end
  UI --> VM & TC & SIM & AI
  UI -->|content, progress, check reports| GW[CDN, cache, identity gateway]
  GW --> API[Go API]
  API --> DB[(PostgreSQL)]
  API --> OBJ[(Object storage: exam recordings)]
  FEED[Job feed crawler] -->|service token, private network| API
  BOARDS[Employer job boards] --> FEED
```

| Part | Design |
|---|---|
| Linux | 32-bit Debian booted once at build time, state snapshotted, restored in the browser; files fetched on first open over 9p; machine directory content-addressed and cached for a year |
| Code execution | One adapter per language, each a real toolchain compiled to WebAssembly, pinned by hash, kept warm in a Web Worker, 10 s run limit |
| Grading | The browser sends `CHECK name: pass/fail` lines; mastery, assisted and review policy live on the server |
| Saved sessions | Machine state gzipped into IndexedDB in 2 MiB parts, two alternating slots, record written last |
| Job feed | Public ATS APIs and feeds, per-source adaptive schedule, conditional requests and content hashes, one request per host at a time, stream decoding with size caps |
| Jobs and opportunities | One crawler and one card format for openings and for scholarships, grants and fellowships |
| Courses and exam prep | Content as data (YAML), one enrolment and progress model; code courses check in the browser, exam courses are multiple choice |
| Tests, badges and certifications | Server-held rules and timers; certifications add proctor review and recorded sittings |
| Interview practice | Speech to text in the browser; the server stores transcripts and scores only |
| Profile | Assembled live from tests, certifications and practice; off until published |
| Institutions and plans | Organisations, cohorts, codes, single sign-on and billing periods as data |
| Search | PostgreSQL full text; facet counts cached with stale-while-revalidate and request coalescing |
| Credentials | W3C Verifiable Credential (Open Badges 3.0 shape) as an Ed25519 JWT, public verification, key rotation via JWKS |
| Delivery | gzip for text and WebAssembly, immutable content-named assets, lazy runtime downloads |
| Release | Push to main builds an image, the node pulls it, health check, automatic rollback |

## Trust model
Code runs on the learner's machine, so expected answers reach the browser and unproctored results are the learner's
own record. Certifications add proctoring and human review for that reason.
