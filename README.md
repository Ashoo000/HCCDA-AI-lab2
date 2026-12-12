# Campus Mart Customer Assistant (HCCDA-AI Lab 2)

| | |
|---|---|
| **Name** | YOUR NAME |
| **Roll number** | YOUR ROLL NUMBER |
| **Class** | YOUR CLASS |

## What it does
A customer assistant for the Campus Mart supermarket, built with LangChain.

- **`search_policy`** (RAG tool): splits `data/store_policy.txt` into chunks, embeds them in an in-memory vector store, and returns the 3 most similar chunks.
- **`check_stock`** (MCP tool): served by `stock_server.py` (FastMCP). Returns a product's stock status, quantity and price in Rs.
- **Agent** (`agent.py`): picks `search_policy`, `check_stock`, both, or no tool. If the tools have no answer it says it does not know and asks the customer to contact the counter.

## Files
```
data/store_policy.txt   RAG source
stock_server.py         MCP server with check_stock
agent.py                RAG tool + agent + 5 test questions
screenshots/            output of the 5 test questions
```

## How to run
```powershell
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-google-genai python-dotenv numpy
# Put GOOGLE_API_KEY=your-key in a .env file (ignored by git), or set it in the terminal:
$env:GOOGLE_API_KEY = "your-key-here"
python agent.py
```

## Expected behaviour
| # | Case | Tools used |
|---|---|---|
| 1 | Policy question | `search_policy` |
| 2 | Stock / price question | `check_stock` |
| 3 | Policy question | `search_policy` |
| 4 | Stock + policy question | `check_stock` + `search_policy` |
| 5 | Unrelated question | none: "I don't know" |