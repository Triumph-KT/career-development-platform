# Key decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Run all learner code in the browser | No per-learner server cost, no escape path from a shell into the platform, runs on a small self-hosted cluster | Large first downloads; answers visible to the client |
| Boot Linux at build time and ship a snapshot | A cold boot is far slower than a restore | Each release versions the machine; old saved states load only on their version |
| One machine per page, rewound per drill | Two emulators double memory and load time | Needed a reliable rewind (see Challenges) |
| Real compilers in WebAssembly, no subsets or interpreters for Go and Java | Learners get the real compiler's errors | Heavy toolchain builds; some Java library gaps patched by hand |
| Language-neutral problem spec | One test set grades nine languages | A harness and type mapping per language |
| Own network simulator in TypeScript | Existing tools required server containers or carried AGPL code | Wrote routing, switching and VLAN behaviour myself |
| Keep only two submitted codes per problem, under an advisory lock | Minimise stored learner data; concurrent submits cannot keep three | No long code history |
| Record program names in the terminal, never arguments | Arguments can carry passwords and paths | Coarser analytics |
| Saved states stay on the device | A machine state holds everything typed | No cross-device resume; added home directory export and import |
| Client-side search for drills, no search service | 188 commands fit in the page; one less service | No typo tolerance |
| Calibrated challenge difficulty | Authored difficulty was relative within each command file | Extra per-command factor to maintain |
| Use an untuned small model with a guided first hint | Fine-tunes still misled learners in tests; deterministic line finding measured better | First hint covers only certain Python mistake kinds |
| Skill tests unproctored, certifications proctored | Cost matches the value of the claim | Two assessment paths |
