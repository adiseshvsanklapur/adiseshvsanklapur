<a href="https://adivsanklapur.netlify.app/"><img src="./assets/banner.svg" width="100%" alt="Adisesh Sanklapur, punched into a green piano roll that turns above a keyboard. Software engineering intern at Shopify. Computer science at UC Davis." /></a>

I'm a software engineering intern at Shopify, working on index serving for search, and I study computer science at UC Davis. The roll above is the opening of Chopin's Nocturne in E-flat, Op. 9 No. 2.

[Portfolio](https://adivsanklapur.netlify.app/) &nbsp; [LinkedIn](https://www.linkedin.com/in/adivsanklapur/) &nbsp; [Email](mailto:adivenkatesh@ucdavis.edu)

### Cache-aware inference router

A C++20 proxy for vLLM that sends each prompt to the replica that has already read it. p99 latency fell 43%, 79% of requests hit the cache, and routing takes under 0.9 ms. Output matched the engine token for token over 50,000 generations. The repository is private.

<img src="./assets/router.svg" width="100%" alt="The same 32 simulated requests on four GPUs. Taking turns, 15 prompts are read in full. Cache-aware, only 4 are, and the work finishes sooner." />

<sub>Simulated. A long hole is a prompt read in full, a short one is a prompt found in memory.</sub>

### [Limit order book and matching engine](https://github.com/adiseshvsanklapur/High-Performance-LOB)

Price-time priority in C++20, built to make cancels cheap. 23 million messages a second on a realistic mix, and 30 million fuzzed messages checked against an independent engine with no disagreement.

<img src="./assets/order-book.svg" width="100%" alt="Nanoseconds to cancel an order, this engine against std::map. 1,000 orders: 20 and 69. 100,000 orders: 30 and 141. 1,000,000 orders: 53 and 329." />

<sub>Measured on an Apple M2 Max.</sub>

### [On the Transfer of Output Diversity via Synthetic Data in Language Models](https://genaicreativity.org/icml2026/files/67/67_paper.pdf)

Sole author, ICML 2026 Workshop on Human-AI Co-Creativity. A model trained only on number sequences written by a more varied teacher picks up some of that variety. Light training passes on about a third of it. Heavier training pulls the model back toward where it started.

<img src="./assets/paper.svg" width="100%" alt="Different nouns per 100 answers, and the share taken by the top five. Base model: 31.8 and 46.8%. Teacher: 55.8 and 36.8%. Student with light training: 39.6 and 40.1%. Student with heavier training: 36.8 and 46.1%." />

<sub>Each column is one noun and each hole is one time it came up in 100 tries. Totals are the paper's averages; the slope between them is filled in.</sub>

### More

- [AccessMap AI](https://github.com/adiseshvsanklapur/AccessMapAI) plans walking routes around slopes, missing curb ramps and reported hazards. Built with a team, top 3 of more than 100 at HackDavis 2026.
- [Rimwake](https://github.com/adiseshvsanklapur/after-timeout) is a five-on-five basketball game for the browser. [Play it](https://rimwake.adivsanklapur.workers.dev/play).
- [Hypothesis-driven equities](https://github.com/adiseshvsanklapur/Hypothesis-Driven-Equities) grew out of a top 5 finish at Cornell's 2023 quant competition. Three ideas tested, two rejected, one held.
- [LLM Inspector](https://github.com/adiseshvsanklapur/LLM-Inspector) scores model answers in bulk, entirely on your own machine.

### Experience

- **Shopify**, software engineering intern, search index serving
- **ARMS Laboratory, UC Davis**, AI systems researcher
- **Pinpoint, Codelab Davis**, software developer
- **Arcadia**, software engineering intern, robotics

Mostly C++, Python, SQL and TypeScript, with vLLM, PyTorch, MLX, FastAPI, PostgreSQL, Docker and Kubernetes.

<sub>Notes in the banner come from the <a href="https://www.mutopiaproject.org/cgibin/piece-info.cgi?id=1590">Mutopia Project</a> edition by Renato Biolcati Rinaldi, CC BY-SA 3.0.</sub>
