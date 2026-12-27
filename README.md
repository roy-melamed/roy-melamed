# Roy Melamed

I build backend systems and developer tools in Python and TypeScript. My focus is making AI-assisted software development easier to verify.

## [AI Squad V2](https://github.com/roy-melamed/ai-squad-v2)

I assign an epic in Jira. The squad builds, tests and reviews each ticket, merges it into `stage`, and tries the result in a real browser. Then it comes back to me with pictures, and I decide.

[![How AI Squad V2 works. I assign an epic. Agents build and review each ticket, the squad tests and merges it and tries the result in a browser, and I approve it.](https://raw.githubusercontent.com/roy-melamed/ai-squad-v2/main/docs/how-it-works.svg)](https://github.com/roy-melamed/ai-squad-v2#readme)

**Why a browser?** A new page once passed its tests and its review, and its ticket was closed. The demo I opened was still the old one. Now nothing I can see counts as finished until the squad has used it and I have seen the pictures.

- **I decide what gets built and what is good enough.** Work with something to show comes to me with pictures, or with real API calls and their answers. The rest finishes by itself. Only a person merges to `main`.
- **Agents get no keys to Jira or GitHub.** Their code is tested in a sealed container without a network.
- **It survives interruptions.** Each step is recorded in SQLite before it happens. The tests stop the service at each of its writes and expect exactly one pull request.
- **Spending has limits,** for each ticket and for each day.

[How it works, and why](https://github.com/roy-melamed/ai-squad-v2/blob/main/docs/design.md) · [Try it without any account](https://github.com/roy-melamed/ai-squad-v2#try-it-without-any-account) · [Read the code](https://github.com/roy-melamed/ai-squad-v2/blob/main/squad/engine.py)

## Built with the squad

### [Backstage](https://github.com/roy-melamed/backstage-festival-assistant/tree/stage#readme) · Festival assistant

**Can I stay for the encore and still get into the next show?** The next act changed venues. With a 12-minute walk and a 20:45 entry cutoff, you need to leave by **20:33**.

[![Backstage answers that you would be 7 minutes late, shows the times on a timeline, and suggests asking about your backpack next.](images/backstage.png)](https://github.com/roy-melamed/backstage-festival-assistant/tree/stage#readme)

Backstage combines keyword and vector search, cites the current rules and calculates the times in Python. It suggests a next question that its records can answer, and Tab accepts it. The Docker demo runs without API keys. With an OpenAI key, a model can write the suggestions.

**FastAPI · PostgreSQL · pgvector · LangGraph**

[Run the local demo](https://github.com/roy-melamed/backstage-festival-assistant/tree/stage#run-the-local-demo) · [Inspect retrieval](https://github.com/roy-melamed/backstage-festival-assistant/blob/stage/backstage/storage.py) · [Follow a chat turn](https://github.com/roy-melamed/backstage-festival-assistant/blob/stage/backstage/api.py)

### [URL Shortener](https://github.com/roy-melamed/url-shortener-api/tree/stage#readme) · Backend API and demo page

**Paste a long URL, get a short link.** Behind the simple page is an API with accounts, link management, analytics and QR codes.

[<img src="images/url-shortener.png" width="560" alt="The demo page. A pasted Wikipedia address has become a short link with a Copy button.">](https://github.com/roy-melamed/url-shortener-api/tree/stage#readme)

My [first squad](https://github.com/roy-melamed/ai-squad) built the API. Its tests passed, but an independent check found that the shipped server never registered `POST /v1/links`. [Read the fix](https://github.com/roy-melamed/url-shortener-api/pull/31). V2 has taken over since, and [made the page this simple](https://github.com/roy-melamed/url-shortener-api/pull/68).

**TypeScript · Fastify · PostgreSQL**

[Try the local demo](https://github.com/roy-melamed/url-shortener-api/tree/stage#try-the-local-demo) · [Inspect the HTTP tests](https://github.com/roy-melamed/url-shortener-api/blob/stage/tests/integration/link-creation-http.test.ts)
