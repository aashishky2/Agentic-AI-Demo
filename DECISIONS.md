# Technical Decisions

Fieldnote is a deliberately small, single-workspace recruiting tool built to make the data and approval flow easy to inspect.

- **Stack and storage:** React with a Node.js/Express REST API, using SQLite through Node's built-in `node:sqlite`. This keeps setup light while providing relational constraints for candidates, jobs, and proposals. Hiring stages are defined once in `shared/stages.js` for both client and server.
- **Grounded assistant:** Groq tool calling is restricted to server-side tools that read candidate/job records and search uploaded Markdown or text policies. Policy search splits text into heading-aware passages and ranks them lexically, avoiding a separate vector database for this small dataset. The API only returns citations whose reference IDs came from tool results; without usable evidence, it says it does not know. A local search mode keeps the demo usable without Groq.
- **Safe changes:** The model can propose a candidate stage change, but cannot write records. The server requires recruiter access and a separate explicit approval, binds the proposal to its creating session, expires it after ten minutes, and checks the candidate revision inside a database transaction before applying it.
- **Messy input and verification:** CSV import normalizes common variations, validates each row, reports rejected rows, and safely skips duplicate email addresses. Node's built-in test runner exercises the HTTP API, permissions, import behavior, citations, unknown answers, approvals, and the mocked Groq tool round trip.

The tradeoff is that lexical retrieval and demo accounts are suitable for a focused assessment, not a production multi-tenant deployment. A production version would need managed identity, deployment hardening, observability, and a retrieval approach evaluated against a larger policy corpus.
