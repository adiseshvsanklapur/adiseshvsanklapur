Search index serving at Shopify. Computer science at UC Davis.

[Portfolio](https://adivsanklapur.netlify.app/) &nbsp;&nbsp;&nbsp; [LinkedIn](https://www.linkedin.com/in/adivsanklapur/) &nbsp;&nbsp;&nbsp; [Email](mailto:adivenkatesh@ucdavis.edu)

<br/>

**Inference router.** Sends each prompt to the GPU that has already read it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/router-dark.svg" />
  <img src="./assets/router-light.svg" width="100%" alt="Simulated prompts being routed to four GPUs. Orange is a prompt being read, grey is the answer being written. Most prompts are already in memory." />
</picture>

**−43%** p99 latency &nbsp;&nbsp;&nbsp; **79%** cache hits &nbsp;&nbsp;&nbsp; **<0.9 ms** to route &nbsp;&nbsp;&nbsp; C++20, vLLM<br/><sub>Orange is reading, grey is writing. Simulated.</sub>

<br/>

**[Order book](https://github.com/adiseshvsanklapur/High-Performance-LOB).** A C++20 matching engine where cancels stay fast.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/order-book-dark.svg" />
  <img src="./assets/order-book-light.svg" width="100%" alt="Simulated order book over time. Sell orders in orange above, buy orders in blue below, trades as dots between them." />
</picture>

**23M** messages a second &nbsp;&nbsp;&nbsp; **6.1×** faster cancels than `std::map` &nbsp;&nbsp;&nbsp; **0** mismatches in 30M fuzzed messages<br/><sub>Orange sells, blue buys, dots are trades. Simulated.</sub>

<br/>

**[Output diversity](https://genaicreativity.org/icml2026/files/67/67_paper.pdf).** Can a model learn variety from numbers?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/paper-dark.svg" />
  <img src="./assets/paper-light.svg" width="100%" alt="100 answers from each model, grouped by noun. Base model: 31.8 different nouns, top five 46.8%. Teacher: 55.8 and 36.8%. Student with light training: 39.6 and 40.1%. Student with heavy training: 36.8 and 46.1%." />
</picture>

Sole author, ICML 2026 workshop<br/><sub>One dot is one answer, one column is one noun. Paper averages, slope filled in.</sub>

<br/>

**[AccessMap](https://github.com/adiseshvsanklapur/AccessMapAI).** Routes around what a wheelchair can’t cross.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/map-dark.svg" />
  <img src="./assets/map-light.svg" width="100%" alt="Walking paths in Davis, California. A search spreads from A to B, a route is drawn, two spots are blocked and the route moves." />
</picture>

**Top 3** of 100+ teams, HackDavis 2026 &nbsp;&nbsp;&nbsp; **<300 ms** a route<br/><sub>Map data © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors.</sub>

<br/>

Also [Rimwake](https://github.com/adiseshvsanklapur/after-timeout), [equities research](https://github.com/adiseshvsanklapur/Hypothesis-Driven-Equities), [LLM Inspector](https://github.com/adiseshvsanklapur/LLM-Inspector).

Experience at Shopify, ARMS Lab at UC Davis, Pinpoint and Arcadia.

C++, Python, SQL, TypeScript, PyTorch, vLLM, PostgreSQL, Docker, Kubernetes, AWS.
