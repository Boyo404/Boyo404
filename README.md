# Enrico Casas

I'm a business engineer (Universidad Iberoamericana Puebla) based in Mexico City. I implement software with AI coding agents, mostly Claude Code: I write the code with them and design the checks it has to pass before I call it done. I also use them for web development and deployment, and I verify production deployments on the server.

I designed the setup I work with: 38 specialized agents, five of them coordinators that chain the specialists together, with quality checks between steps. A 33-case evaluation suite, which I designed and built with Claude Code, checks whether each task reaches the right agent. In its full run on 26 October 2026, when the setup had 32 agents, 31 of 33 cases passed (93 of 99 attempts). I also use event hooks, and a nightly research job runs unattended in Windows Task Scheduler and writes sourced reports to a knowledge base.

Since 2023 I've managed digital asset portfolios for private clients. That means rebalancing and managing risk. I also report to the clients and run on-chain operations across nine networks.

## Projects

I chose the problems and wrote the code for all three with Claude Code, which also helped me run the tests and measurements. My review agents check each change first, then I review it myself before it ships. Each README says how it was built and what was and wasn't verified.

- [evidence-gate](https://github.com/Boyo404/evidence-gate) is a Claude Code hook that sends an agent back when it claims "tests pass" or "fixed" without having run anything that shows it.
- [agent-routing-evals](https://github.com/Boyo404/agent-routing-evals) measures which subagent or skill Claude Code picks for a request, with real runs and no LLM judge. It's a public version of the runner behind my private suite.
- [job-radar](https://github.com/Boyo404/job-radar) is a Python command-line tool that pulls postings from several recruiting platforms' public feeds into one data model and scores them. It was checked against real job boards.

## Open source

- [python-satcfdi](https://github.com/SAT-CFDI/python-satcfdi) is a Python library for Mexico's CFDI electronic invoices and the SAT tax authority's web services. My [pull request #104](https://github.com/SAT-CFDI/python-satcfdi/pull/104) moved weasyprint, which only the PDF code uses, into an optional `[pdf]` extra, with a test that the SAT client, CFDI, render, command-line and accounting modules import without it. I opened [issue #103](https://github.com/SAT-CFDI/python-satcfdi/issues/103) first and asked before sending the change. The maintainer merged it on 2 December 2026. Both say they were written with Claude Code.

## Stack

Python, SQL, REST APIs and API integrations, Git, Claude Code and evals.

## Languages

Spanish (native) and English (full professional proficiency).

## Outside work

I'm into good olive oil and fermented foods. I also love hiking and riding my bike.

## Contact

enricocwork@gmail.com

Website: https://boyo404.github.io
