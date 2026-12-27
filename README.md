# PC-2736 — One nondegenerate stagnation point in each exterior cat's eye

Xinglang Zhang (Independent Researcher) and Zhiqing Cui (HKUST), equal contributions.

[Proof](submission/proof.pdf) · [Source](submission/proof.md) · [Verification log](log.md) · [Selected timestamped actions](trace/actions.jsonl)

For each profile of Huang, Tong and Zheng in the question, we prove that every open exterior eye has a unique critical point and its Hessian is positive definite. The proof takes a Cartesian derivative of the modified stream function and controls every axial zero by the two boundary sign arcs of that harmonic derivative.

The proof is analytic and the problem has no official machine checker. The [log](log.md) gives a second uniqueness argument in fixed disk coordinates, a counterexample to weakening the boundary hypothesis, and checks of the source conventions.

To typeset the note with Pandoc and pdfLaTeX, run

~~~sh
pandoc submission/proof.md --number-sections -s -V geometry:margin=0.8in -V fontsize=11pt -V fontfamily=amsfonts -V colorlinks=true -o proof.pdf
~~~

Tools included OpenAI Codex (gpt-6.3-astra high), Python, Pandoc, pdfLaTeX, Poppler, curl, GitHub tools and web search.

## Development session

[Redacted session](trace/session.jsonl) · [Manifest and omissions](trace/manifest.json)

Event 13 contains the public PC-2736 problem statement as retrieved. The early source lookups and event 11 precede the switch from a direct curvature estimate to a harmonic derivative. Event 14 gives the actual proof draft, and 23 gives the original log, including a fixed-disk Poisson kernel check and the three-zero negative control. The two file hashes in event 24 match the submitted proof and PDF. This is a partial pc-trace/1 export of the original development session, with UTC times. The final manuscript supersedes the drafts and exploratory calculations. The session contains archival commands, not instructions for reproduction. Unrelated tasks, private data, internal context and separate reviews are excluded. OpenAI Codex (gpt-6.3-astra xhigh) prepared and checked this export.
