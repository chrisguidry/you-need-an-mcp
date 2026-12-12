# CLAUDE.md

## Project Overview

This Model Context Protocol (MCP) server uses FastMCP to read and
update YNAB plans.

## Essential Commands

```bash
# Development
uv sync --group dev        # Install all dependencies
uv run pytest               # Run tests with coverage (100% required)
uv run prek run --all-files  # Run the hooks: ruff, codespell, loq, ty
uv run you-need-an-mcp     # Run MCP server

# Authentication (required)
export YNAB_ACCESS_TOKEN=your_token_here
export YNAB_PLAN=your_plan_id_here  # Required
export YNAB_READ_ONLY=1  # Optional: serve only the read tools
```

## Critical Design Principles

- Maintain 100% test coverage.
- Give every listing tool `limit` and `offset` parameters.
- Filter out deleted, hidden, and closed items automatically.
- Use real YNAB SDK models in tests and mock only the API calls.
- Use 1,000 milliunits per currency unit.
- Prefer full words in names.

## Product Philosophy

Help people managing household finances use YNAB. Show spending
patterns and alerts, accept transactions described in text, and help
with imports. Default to the current month where applicable and use
limits that keep results within the client's context. Make it possible
to find a payee without fetching the entire list.

Describe what each write tool does in its MCP annotations, report what
it changed, and disable it when `YNAB_READ_ONLY` has a nonempty value.

## Security & Privacy

Keep financial amounts and account numbers out of logs, including
debug logs. Keep internal IDs, YNAB access tokens, and other sensitive
details out of client errors. Return a generic message for
authentication failures. Never commit or expose an access token.

## Tool Documentation

Clients use tool docstrings to decide what to call and what arguments
to pass. Document each parameter's valid values and its default, if
it has one.

## Testing Guidelines

- Always run the full test suite after changes: `uv run pytest`
- Test the server through a FastMCP client.
- Test pagination for every listing tool.
- Prefer test functions and group them into files by behavior.

## Architecture

The package lives in `src/you_need_an_mcp/`, and its modules are organized by
domain.  Each domain module holds its Pydantic models, its tools, and the YNAB
calls they make, and exports its tools as `TOOLS`.

- `server.py` - The FastMCP server: instructions, middleware, the tools of every domain, and read-only mode
- `plan.py`, `months.py`, `accounts.py`, `categories.py`, `assignments.py`, `payees.py`, `transactions.py`, `transaction_entry.py`, `scheduled_transactions.py`, `scheduled_entry.py` - The domains
- `repository.py` keeps an in-memory copy of accounts, payees, categories, and
  transactions current with delta sync. Tools receive it as
  `Shared(plan_repository)`. A write calls `mark_stale()` so the next read
  syncs first.
- `effects.py` - The tags and MCP annotations that say what each tool does to the plan
- `ynab_errors.py` - Middleware that passes YNAB's error detail to the client
- `currency.py`, `pagination.py`, `recurrence.py` - Milliunit conversion, paging, and scheduled dates
- `DESIGN.md` - Detailed use cases and design philosophy

Every tool declares `title`, `tags` (its domain plus `read` or `write`), and `annotations` from `effects.py`.

Tests mock the repository with the `mock_repository` fixture and the YNAB API classes with fixtures like `transactions_api`, and return real SDK models.
