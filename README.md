# Roy Melamed

I build backend systems and experiment with how AI agents can deliver software together. **When five agents share a codebase, how do you know which change was actually tested?**

## Two ways to explore the work

### [01 · AI Squad](https://github.com/roy-melamed/ai-squad)

A local coordination toolkit for teams of coding agents. Every handoff has a job ID, an assigned role and a record of the evidence returned. Review and verification refer to the same Git revision.

**Python · SQLite · JSON adapters** &nbsp; [Run the demo](https://github.com/roy-melamed/ai-squad#run-the-demo) · [Connect your own agents](https://github.com/roy-melamed/ai-squad/blob/main/docs/adapters.md)

### [02 · URL Shortener API](https://github.com/roy-melamed/url-shortener-api)

Built end to end by AI Squad. A verified owner creates a short link, PostgreSQL stores it, and a request to the short URL returns a redirect. The private demo was tested on an Oracle VM, including restart and backup recovery.

**TypeScript · Fastify · PostgreSQL** &nbsp; [Read the case study](https://github.com/roy-melamed/ai-squad/blob/main/projects/url-shortener.md) · [Inspect the creation transaction](https://github.com/roy-melamed/url-shortener-api/pull/30) · [See the HTTP tests](https://github.com/roy-melamed/url-shortener-api/blob/main/tests/integration/link-creation-http.test.ts)

## Where I stayed in the loop

I set the scope, chose what to cut from the MVP, reviewed evidence and authorized the private deployment. The squad handled planning, design, implementation, technical review and verification. Production release remains a separate human decision.

One example worth reading is the gap between [implementing link creation](https://github.com/roy-melamed/url-shortener-api/pull/30) and [connecting it to the HTTP runtime](https://github.com/roy-melamed/url-shortener-api/pull/31). That distinction shaped how I designed the handoff from a developer to an independent verifier.
