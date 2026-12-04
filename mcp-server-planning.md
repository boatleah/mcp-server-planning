# MCP Server Planning: Cat Facts

## A. Underlying API Selection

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

## B. MCP Capability Mapping

**Tools (@tool)**
| Tool | Input | Returns | Calls |
|------|-------|---------|-------|
| get_cat_facts | amount: int (1-20) | Text, one line per fact | GET /api/data |
| submit_rating | fact_id: str, rating: int (1-5) | Text confirmation | POST /api/submit |
| update_rating | fact_id: str, rating: int (1-5) | Text confirmation | PUT /api/ratings/{fact_id} |
| delete_rating | fact_id: str | Text confirmation | DELETE /api/ratings/{fact_id} |

**Resources (@resource)**
| URL | Maps to |
|-----|---------|
| catfacts://facts/random/{amount} | GET /api/data?amount={amount} |
| catfacts://ratings/{fact_id} | GET /api/ratings/{fact_id} | 

**Prompts (@prompt)**
| Prompt | Argument | What it does |
|--------|----------|--------------|
| rate-cat-fact | fact_id | Tells the model to ask the user for a rating from 1 to 5 before calling submit_rating or update_rating |
| cat-fact-checkin | amount | Tells the model to fetch a few facts, summarize them, and ask which ones the user wants to rate |

**MCP Protocol Principles** 
- **JSON-RPC 2.0:** All messages between the client and my server use JSON-RPC. The client finds things with tools/list, resources/list, and prompts/list, then uses them with tools/call, resources/read, and prompts/get. 
- **Transport:** I'll use streamable-http, like the sticky notes example. The server runs locally and the client connects to it by URL (http://localhost:8000/mcp), passing JSON-RPC over HTTP. This keeps the server running on its own so I can test it with the MCP Inspector. 
- **Resource URIs:** They follow catfacts://<collection>/<id or parameter>, so the model can see what exists and request just the piece it needs.

## C. Interaction Data Flow
The user asks the model (the MCP Host) for cat facts. The host decides to use a tool, and the MCP Client sends a JSON-RPC tools/call request to my MCP Server over streamable-http. The server validates the arguments, calls my Flask API, and Flask calls Cat Facts. The JSON comes back through Flask, the server turns it into readable text, and the client hands the result to the model, which answers the user.

- **HTTP calls:** Each tool uses the requests library (requests.get, requests.post, and so on) inside the function to call my Flask API, the same way the sticky notes tools do. The tool waits for Flask's response, then returns it as text.
- **Statelessness:** Each tool call only uses the parameters it was given. Nothing is remembered between calls, and each call makes its own request. 
- **Validation flow:** (1) the model sends tools/call; (2) the SDK checks the arguments against the schema built from the type hints; (3) my code checks the rules the types can't (amount 1-20, rating 1-5, fact_id not empty); (4) only then does the REST call happen.

**Decorator Implementation Details (Python snippets)**
```
@mcp.tool()
def get_cat_facts(amount: int = 5) -> str:
    """Get random cat facts. amount is how many facts to return (1-20)."""
    if not 1 <= amount <= 20:
        return "Error: amount must be a whole number from 1 to 20."
    try:
        response = requests.get(f"{BASE_URL}/data", params={"amount": amount})
        response.raise_for_status()
        return "\n".join(f"{f['_id']} | {f['text']}" for f in response.json())
    except requests.exceptions.RequestException as e:
        return f"Error getting cat facts: {e}"

@mcp.tool()
def submit_rating(fact_id: str, rating: int) -> str:
    """Save a 1-5 rating for a cat fact. fact_id comes from get_cat_facts."""
    if not 1 <= rating <= 5:
        return "Error: rating must be a whole number from 1 to 5."
    try:
        response = requests.post(f"{BASE_URL}/submit", json={"fact_id": fact_id, "rating": rating})
        response.raise_for_status()
        return f"Saved rating {rating} for fact {fact_id}."
    except requests.exceptions.RequestException as e:
        return f"Error saving rating: {e}"

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```
The tool's description is the docstring, and the parameter schema comes from the type hints. The function body makes the HTTP call to Flask with requests and returns a string. update_rating (PUT) and delete_rating (DELETE) follow the same pattern.
<br>
<br>
**Dynamic Context & Error Handling** <br>
The Flask JSON list is looped over and turned into one text line per fact, which the model reads as the MCP text response. Each tool catches requests errors (raise_for_status turns a 4xx or 5xx into an exception), so the model gets a short readable string instead of a crash:

| Problem | What model gets |
|---------|-----------------|
| REST API returns 500 | Error getting cat facts: 500 Server Error... |
| 404 | Error deleting rating: 404 Client Error... |
| 400 | Error saving rating: 400 Client Error... |
| Network failure | Error getting cat facts: Connection refused... |

## D. Prompt Context & Parameter Extraction

| Parameter | Prompt equivalent |
|-----------|-------------------|
| amount (number 1-20) | cat-fact-checkin asks the user how many facts they want and states the 1-20 limit |
| fact_id (hidden, required) | rate-cat-fact takes it as an argument, so the model already has it from the facts it fetched |
| rating (radio 1-5, required) | rate-cat-fact tells the model to ask the user for one whole number 1-5 and not to guess |


**Validation in the tools** <br>
If the model sends bad data, the tool doesn't make the request. It returns a friendly message explaining the problem so the model can fix it and retry:
- rating=7: "Error: rating must be a whole number from 1 to 5. Please ask the user for a valid rating and try again."
- amount=0: "Error: amount must be a whole number from 1 to 20. Please try again."
- Empty fact_id: "Error: fact_id is required. Use an ID from get_cat_facts."

**Resource Safety** <br>
The @prompt definitions only ask for information. They're text templates with no HTTP calls, so they can't change anything. The @tool definitions do the work: get_cat_facts only reads (GET), and submit_rating (POST), update_rating (PUT), and delete_rating (DELETE) are the only places data can change. So the model can't change data just by reading a prompt. A change only happens when it deliberately calls a tool, and the prompt tells it to confirm the rating with the user first.

## E. Technology Stack ##
- Python in a virtual environment (venv), with uv to install packages
- MCP Python SDK (mcp[cli] and fastmcp) using FastMCP, running over the streamable-http transport
- Flask for the REST API
- requests in the MCP server to call Flask, and in Flask to call Cat Facts
- Testing: the MCP Inspector as the MCP test client, and curl for the Flask endpoints
- GitHub for the code and this plan

## F. Implementation Steps ##
1. Set up the project. Create the folder and venv, install fastmcp, mcp[cli], flask, and requests, and make sure app.py and main.py run.
2. Extend the REST API. Add the ratings GET, PUT, and DELETE endpoints to Flask and test them with curl.
3. Build the tools. Start with get_cat_facts, then submit_rating, update_rating, and delete_rating, each with a docstring, type hints, validation, and error handling.
4. Define the resources. Add the two catfacts:// resources, each mapped to a GET.
5. Create the prompts. Write rate-cat-fact and cat-fact-checkin.
6. Integration test with an MCP test client. Start the server, connect the MCP Inspector, check the Tools, Resources, and Prompts tabs, then call each tool with good and bad input (rating 7, amount 0, empty fact_id).
7. Review and document.













