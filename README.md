# Roy Melamed

I build backend systems and developer tools in Python and TypeScript. My focus is making AI-assisted software development easier to verify.

## [AI Squad V2](https://github.com/roy-melamed/ai-squad-v2)

I built V2 to coordinate coding agents across projects, from the first product question to a tested change. Here’s an example from the local demo.

**Two people try to book the last seat.** “Never double-book” sounds like a good test until you realize that rejecting everyone would pass it.

[![Booking example. Two people request the last seat at once. Zero bookings and two bookings both fail. Exactly one confirmed booking passes.](last-seat.svg)](https://github.com/roy-melamed/ai-squad-v2/blob/main/docs/workflow.md)

- **Specification-driven development.** The squad turns “exactly one person gets the seat” into a test before coding. If the current build fails, a fix goes through independent code review and a retest of the integrated build.
- **Human in the loop.** I answer product questions and review the combined result once on the Jira epic. The squad verifies each task and collects API responses and browser screenshots. Deployment is a separate decision.

The scheduler records assignments in SQLite. After an interruption, it checks what already happened before sending work again. I can switch models and coding tools without rewriting the workflow.

[See the workflow diagram](https://github.com/roy-melamed/ai-squad-v2/blob/main/docs/workflow.svg) · [Run locally without API keys](https://github.com/roy-melamed/ai-squad-v2#try-the-isolated-pilot) · [Explore the code](https://github.com/roy-melamed/ai-squad-v2/tree/main/ai_squad/v2)

## Selected projects

### [Backstage](https://github.com/roy-melamed/backstage-festival-assistant/tree/stage#readme) · Festival assistant

**Can I stay for the encore and still get into the next show?** The next act changed venues. With a 12-minute walk and a 20:45 entry cutoff, you need to leave by **20:33**. Ask “What about my backpack?” and Backstage checks the new venue’s bag policy.

The retrieval pipeline combines keyword and vector search. Backstage cites the current rules and calculates arrival times in Python. The Docker demo runs without API keys. An [optional LangChain adapter](https://github.com/roy-melamed/backstage-festival-assistant/blob/stage/backstage/providers.py) connects a live model.

**FastAPI · PostgreSQL · pgvector · LangGraph**

[Run the local demo](https://github.com/roy-melamed/backstage-festival-assistant/tree/stage#run-the-local-demo) · [Inspect retrieval](https://github.com/roy-melamed/backstage-festival-assistant/blob/stage/backstage/storage.py) · [Follow a chat turn](https://github.com/roy-melamed/backstage-festival-assistant/blob/stage/backstage/api.py)

### [URL Shortener](https://github.com/roy-melamed/url-shortener-api/tree/stage#readme) · Backend API

**A passing test suite hid a missing endpoint.** The original squad’s tests created short links successfully. An independent check found that the shipped server never registered `POST /v1/links`.

That failure is why V2 ties verification to the exact build under test. The Shortener’s HTTP tests now cover authenticated requests, concurrent retries and duplicate submissions.

**TypeScript · Fastify · PostgreSQL**

[Read the fix](https://github.com/roy-melamed/url-shortener-api/pull/31) · [Inspect the HTTP tests](https://github.com/roy-melamed/url-shortener-api/blob/stage/tests/integration/link-creation-http.test.ts) · [See the browser demo code](https://github.com/roy-melamed/url-shortener-api/pull/62)
