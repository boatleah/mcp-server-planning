## MCP Server Planning: Cat Facts

**A. Underlying API Selection**

**API:** Cat Facts (https://alexwohlbruck.github.io/cat-facts/)

**Purpose:** It is a free public API that returns short cat facts as JSON, with no API key.

**Why it's suitable for an AI model:** The data is small, simple, and harmless. Each fact has an id, text, source, and updated date, and the amount parameter gives the model an easy input. It's public and read-only, so there is no risk to private data.

**Resource identification:** Every fact is its own resource (/facts/{factID}), and every rating in my Flask API is too (/api/ratings/{fact_id}). URLs name things, not actions.

**Statelessness:** Each request carries everything the server needs (query, path, or JSON body). No sessions are stored and no request depends on an earlier one.

**Extended REST API**

| CRUD | Verb       | Endpoint     | Accepts | Returns |
|------|----------------|-------------|----------|------|
| Read | GET  | /api/data |	Query: amount (1-20)	| JSON list of facts, or error |
| Create  | POST| /api/submit	| JSON: fact_id, rating | 201 {status, received}, or 400 |
| Read  | GET | /api/ratings/{fact_id} | Fact ID in path | One rating, or 404 |
| Update  | PUT | /api/ratings/{fact_id}	| Fact ID in path, JSON: rating	| 200 {status, received}, 400, or 404 |
| Delete  | DELETE |  /api/ratings/{fact_id} | Fact ID in path | 200 {status: "deleted", fact_id}, or 404 |

---

**B. MCP Capability Mapping**

**Tools (@tools)**

| Tool | Input | Returns | Calls |
|------|-------|---------|-------|
| get_cat_facts | amount: int (1-20) | Text, one line per fact | GET /api/data |
| submit_rating | fact_id: str, rating: int (1-5) | Text confirmation | POST /api/submit |
| update_rating | fact_id: str, rating: int (1-5) | Text confirmation | PUT /api/ratings/{fact_id} |
| delete_rating | fact_id: str | Text confirmation | DELETE /api/ratings/{fact_id} |

**Resources (@resources)**

| URL | Maps to |
|-----|---------|
| catfacts://facts/random/{amount} | GET /api/data?amount={amount} |
| catfacts://ratings/{fact_id} | GET /api/ratings/{fact_id} | 

**Prompts (@prompts)**

| Prompt | Argument | What it does |
|--------|----------|--------------|
| rate-cat-fact | fact_id | Tells the model to ask the user for a rating from 1 to 5 before calling submit_rating or update_rating |
| cat-fact-checkin | amount | Tells the model to fetch a few facts, summarize them, and ask which ones the user wants to rate |

**MCP Protocol Principles** </br>
**JSON-RPC 2.0:** All messages between the client and my server use JSON-RPC. The client finds things with tools/list, resources/list, and prompts/list, then uses them with tools/call, resources/read, and prompts/get. </br>
**Transport:** I'll use streamable-http, like the sticky notes example. The server runs locally and the client connects to it by URL (http://localhost:8000/mcp), passing JSON-RPC over HTTP. This keeps the server running on its own so I can test it with the MCP Inspector. </br>
**Resource URIs:** They follow catfacts://<collection>/<id or parameter>, so the model can see what exists and request just the piece it needs.
















