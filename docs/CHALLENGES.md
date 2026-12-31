# Problems faced and how they were solved

### 1. Timers died after resetting the emulated machine
About half of all rewinds left guest timers stopped, so `sleep` never returned. Restoring over a running machine broke
`exec`. Fix: stop, restore twice, run. Stalls went from about 50% to 0 in 40 rewinds; a test keeps it that way.

### 2. A 256 MB machine state took minutes to compress
The fallback compressor's worker codec streamed thousands of small messages. Tracing Worker and IndexedDB calls found
it; switching to the synchronous codec packs the state in seconds.

### 3. One large browser storage write destroyed the page
A 32 MB IndexedDB value crashed the page context. Split into 2 MiB parts with the index record written last, then two
alternating slots so no deletes are needed (deleting parts took 49 to 125 s).

### 4. All-jobs search timed out with 500 errors
At about 565,000 tracked openings the unfiltered search hit the 10 s limit. Causes: facet counts recomputed per request,
counts and page run serially, a 4-connection pool starved. Fix: coalesced stale-while-revalidate count cache, parallel
queries, page-first then counts, cache warming, 503 with Retry-After in place of a false storage error.

### 5. A release filled a VM disk and took the database down
Unrotated runtime logs filled the root disk. Added a rotation timer on every VM; one pass freed 6.4 GiB.

### 6. A mechanical rename broke the live site
Renaming a three-letter word also rewrote it inside other words, desynchronising an API route, struct keys and an
IndexedDB store. Fixed each, and the end-to-end walk now seeds an old storage layout so the same class of error fails
before release.

### 7. The AI tutor was confidently wrong
Fine-tuned small models still misled. Replaced the first hint with proof by testing: run one-edit variants of the
learner's code against the tests; an edit that passes everything proves the line. On 100 wrong programs, correct line
named rose from 14 to 57 and solution leakage fell from 81 to 0.

### 8. Reference solutions in six more languages
Translators covered only part of the Python references. The rest were written by hand and every one checked against the
served toolchain; hundreds of failures were traced to harness gaps, Java class library faults and SilikLang value
semantics. Toolchain faults in code I own were fixed at the source.
