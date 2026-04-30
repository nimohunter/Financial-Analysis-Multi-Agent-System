# Financial Analysis Multi-Agent System — Claude Code Build Prompt

## Project Overview

Build a multi-agent financial analysis system powered by Claude API. The system's primary purpose is to **produce descriptive professional analysis of publicly traded companies** — tracking fundamental trends across quarters, assessing technical positioning, and synthesizing macro context.

This system is a **research tool, not an advisor**. It does NOT output buy/sell recommendations, portfolio guidance, or risk-tolerance advice. Tickers and peer lists are supplied by the user; the system describes what the data shows.

The core architecture is **Orchestrator + Specialist Agents**: a central Orchestrator decomposes complex analysis tasks into subtasks, dispatches them to specialist agents (each with its own tools and reasoning loop), collects and synthesizes results, and iterates (within a bounded loop) until the analysis is complete. This is NOT a simple Q&A system — it is a research workflow engine that produces deep, multi-dimensional company analysis.

---

## Architecture: Two Layers

### Layer 1: Data Infrastructure (Not an Agent — Cron Jobs)

Scheduled jobs that ingest, clean, and store raw data. No LLM involvement.

**Data sources:**
- **SEC EDGAR / XBRL**: Structured financial statements (income statement, balance sheet, cash flow)
- **Price data**: Daily OHLCV, updated via cron
- **Macro data**: Interest rates, CPI, GDP, sector indices

**Storage:**
- **Postgres** for relational/structured financial data (quarterly metrics, price history, macro indicators)
- **pgvector** extension for vector embeddings of unstructured text (MD&A sections, risk factors, earnings call transcripts)
- All database access is **read-only** from the agent layer — agents cannot write to source data tables

### Layer 2: Multi-Agent Analysis (Core System)

#### Orchestrator

The Orchestrator is NOT a single monolithic LLM call. It is broken into **four lightweight phases**, each with minimal context:

**Phase 1 — Plan**
- Input context: user question + list of available agents with descriptions (~1000 tokens)
- Job: decompose the question into subtasks
- Output: task plan JSON

```json
{
  "plan": [
    {"agent": "fundamentals", "tickers": ["<user-specified>"], "task": "Pull 5-year revenue, gross margin, net income trends"},
    {"agent": "peers", "tickers": ["<user-specified>"], "task": "Rank by profitability, growth rate, R&D intensity"},
    {"agent": "technical", "tickers": ["<user-specified>"], "task": "Current price vs 200-day SMA, RSI, recent signals"},
    {"agent": "macro", "task": "Semiconductor cycle position, interest rate impact on valuations"}
  ]
}
```

> Tickers are dynamically resolved from the user's question. The system should support any company in the database — not hardcoded to specific tickers.

**Phase 2 — Dispatch (No LLM needed)**
- Pure code logic: read the plan JSON, invoke each specialist agent (sequentially or in parallel)
- Collect results: each agent writes full results to `agent_results` table, returns summary
- This phase is a Python/Node orchestration loop, not an LLM call

**Phase 3 — Synthesize & Reflect**
- Input context: original user question + all agent summaries (~500 tokens each, ~2000-3000 total) + each agent's validated `claims` array
- Job: integrate findings, identify gaps, decide if more info is needed
- Output: either a synthesized analysis OR a follow-up task request (loops back to Phase 2)
- **Bounded loop**: max 3 reflection iterations per session, plus a session-level cost ceiling. After 3, the synthesizer must produce a final analysis with whatever data it has, flagging gaps explicitly. Synthesizer may only cite numbers that appear in validated `claims` arrays.

```json
// If needs more info:
{"status": "needs_followup", "tasks": [{"agent": "fundamentals", "task": "Get capex breakdown for last 8 quarters for the target company"}]}

// If complete:
{"status": "complete", "synthesis": "...comprehensive analysis text..."}
```

**Phase 4 — Format Output**
- Input context: synthesis result + output format preferences
- Job: format into user-facing report
- Output: final response to user

#### Specialist Agents

Each specialist agent is a separate LLM call (or series of calls in a tool-use loop) with its own system prompt and tool set. They all share the same underlying LLM (Claude) but have different configurations.

**Fundamentals Agent**
- System prompt: "You are a financial analyst specializing in fundamental analysis..."
- Tools: `query_financials`, `get_filing_section`, `calculate_ratios`
- Loop: understand task → call tools → analyze data → generate summary + full result
- Output: structured financial data + analytical summary

**Peer Comparison Agent**
- System prompt: "You are a comparative equity analyst..."
- Tools: `query_financials` (for multiple tickers), `rank_by_metric`, `get_industry_benchmarks`
- Loop: pull data for all tickers → normalize → rank → identify outliers
- Output: ranking matrix + comparative insights

**Technical Agent**
- System prompt: "You are a technical analyst..."
- Tools: `get_price_data`, `calculate_indicators`, `detect_signals`
- Loop: pull price history → compute indicators → identify signals
- Output: signal list + trend assessment

**Macro Agent**
- System prompt: "You are a macroeconomic analyst..."
- Tools: `get_macro_data`, `get_sector_data`
- Loop: pull macro indicators → assess cycle position → link to sector impact
- Output: macro environment summary + sector outlook
- Note: third-party macro commentary search is intentionally NOT a tool. Macro inputs are numeric only.

---

## Data Retrieval Strategy

Different data types use different retrieval methods. Never dump everything into context.

### Structured Queries (~200 tokens per call)
For numeric questions (revenue trends, ratios, price levels). Direct SQL against Postgres, returns compact JSON.

```python
# Tool: query_financials
def query_financials(ticker: str, metrics: list[str], periods: int) -> dict:
    """Returns structured financial data as compact JSON."""
    # SELECT quarter, revenue, net_income FROM financials
    # WHERE ticker = $1 ORDER BY quarter DESC LIMIT $2
```

### Summary Scan (~500 tokens per document)
Pre-generated summaries of each filing/document. Used to quickly identify which documents are relevant before loading full text.

### Vector Retrieval (~1000 tokens per chunk)
For qualitative questions (management outlook, risk factors). Semantic search against pgvector, returns relevant text passages. Only used for unstructured content that can't be captured in structured tables.

### Full Document Loading
For single-document deep analysis where context window allows (~30-50K tokens for one 10-K). Load the entire document when the question demands it and only one or two documents are involved.

### Decision Logic
```
Is the question about numbers/metrics?
  → YES → query_financials (structured SQL)
  → NO → Is it about a specific document?
    → YES, and only 1-2 docs → Load full document
    → YES, but many docs → Summary scan → Vector retrieval for relevant sections
    → NO → Macro data tools
```

---

## Intermediate Tool Artifacts

### The Problem
Inside an agent's tool-use loop, some tool results are big — a parsed 10-K MD&A can run 20K+ tokens, a multi-year price series is hundreds of rows. Feeding all of that back into the message array eats context budget, kills the prompt cache, and the agent rarely needs to "see" every row to do its job.

### Solution: Persisted artifacts + handles + AI-driven freshness decisions

When a tool's result exceeds a size threshold, the tool wrapper persists the full payload to `tool_artifacts` and returns a small descriptor (handle + summary + dates) instead. The agent works against summaries by default and dereferences the handle only when it needs specific slices.

```sql
CREATE TABLE tool_artifacts (
    handle          TEXT PRIMARY KEY,                  -- e.g., 'px_a3f8c1d2', 'fil_9b04e7'
    session_id      UUID,                              -- nullable — artifacts are reusable across sessions
    task_id         UUID,
    agent_type      TEXT,
    tool_name       TEXT NOT NULL,
    inputs          JSONB NOT NULL,                    -- exact tool args, used for matching
    summary         TEXT NOT NULL,                     -- ~100-200 tokens, what the agent sees inline
    shape           TEXT,                              -- '1260 rows × 6 cols' / '12434 chars'
    preview         JSONB,                             -- small head/tail sample (optional)
    payload         JSONB NOT NULL,                    -- full data
    generated_at    TIMESTAMPTZ DEFAULT NOW(),         -- when this artifact was fetched/computed
    data_as_of      DATE NOT NULL,                     -- date of the underlying data
    expires_at      TIMESTAMPTZ                        -- nullable; NULL = no expiration
);
CREATE INDEX idx_artifacts_lookup ON tool_artifacts(tool_name, data_as_of DESC);
CREATE INDEX idx_artifacts_inputs ON tool_artifacts USING GIN(inputs);
```

No uniqueness constraint on `(tool_name, inputs)` — multiple snapshots of the same call across days accumulate naturally and form a research history.

### Reuse decision belongs to the agent

When a tool is invoked, the wrapper looks up the most recent matching artifact (exact `inputs` match, not yet expired). If one exists, it is returned with both `data_as_of` and `generated_at` clearly labeled. The agent decides whether the cached freshness is acceptable for its task — if not, it calls the tool again with `force_refresh=true` to regenerate.

```python
def get_price_data(ticker: str, days: int = 252, force_refresh: bool = False) -> dict:
    if not force_refresh:
        existing = find_latest_artifact("get_price_data", {"ticker": ticker, "days": days})
        if existing:
            return {
                "handle": existing.handle,
                "data_as_of": existing.data_as_of,        # e.g., '2026-04-29'
                "generated_at": existing.generated_at,    # e.g., '2026-04-29T10:15Z'
                "summary": existing.summary,
                "shape": existing.shape,
                "preview": existing.preview,
                "_note": "Cached artifact returned. Call again with force_refresh=true if you need newer data."
            }
    # else: hit the source DB, persist new artifact with the tool's TTL policy, return it
```

### Per-tool persistence policy

Each tool sets `expires_at` based on how stale its underlying data can get. NULL = never expires.

| Tool | `expires_at` | Reason |
|---|---|---|
| `get_filing_section` | NULL | A filed 10-K is immutable — reuse forever |
| `search_filings` | NULL | Same; `data_as_of` lets the agent see whether newer filings might exist |
| `query_financials` | NULL | Quarterly numbers; new artifact appears when new earnings are filed |
| `get_price_data` | next trading day 16:30 ET | Daily OHLCV — refresh after market close |
| `get_macro_data` | +1 day | Indicators update daily/weekly |
| `get_sector_data` | +1 day | Same |
| `calculate_*`, `rank_by_metric`, `detect_signals` | n/a | Outputs are small; stay inline, no artifact |

A daily cleanup job runs `DELETE FROM tool_artifacts WHERE expires_at IS NOT NULL AND expires_at < now()`. NULL-TTL artifacts persist indefinitely.

### `read_artifact` tool — available to every agent

```python
def read_artifact(handle: str, path: str = None) -> dict:
    """Read a slice of a previously persisted tool result.
    path: dotted path into payload, supports array slicing.
      e.g., 'data[0:10]', 'data[-4:]', 'sections.mda', 'data[5].close'
    Returns the requested slice. If the slice is itself large, returns a new handle."""
```

### Agent prompt addition

Each specialist agent's system prompt gets this paragraph:

> Tool calls may return cached artifacts labeled with `data_as_of` (date of underlying data) and `generated_at` (when fetched). Check both against your task's freshness needs. Filings and quarterly numbers can be reused indefinitely. Daily prices and macro indicators should be refreshed if `data_as_of` is older than your analysis window's tolerance — call the tool again with `force_refresh=true` to regenerate. Use `read_artifact(handle, path=...)` to fetch specific slices when you need detail.

### Boundary with `agent_results`

`tool_artifacts` is the agent's working memory inside its loop — durable, but operationally a cache. `agent_results` is the agent's *conclusion* — one row per completed agent task with the validated `summary`, `payload`, and `claims`. The validator runs on `agent_results.summary` against `agent_results.payload`. Numbers from artifacts that end up in the final summary must still be cited via the agent's own `claims` array, traced through `payload`.

---

## Intermediate Result Persistence

### The Problem
Agent outputs have no fixed schema. A fundamentals agent might return a time series one time and a ratio analysis the next. The same `full_result` field can contain completely different structures.

### Solution: Fixed Envelope + Flexible Payload + Self-Describing Schema

```sql
CREATE TABLE agent_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL,
    task_id         UUID NOT NULL,
    agent_type      TEXT NOT NULL,          -- 'fundamentals' | 'peers' | 'technical' | 'macro'
    result_type     TEXT NOT NULL,          -- 'time_series' | 'peer_ranking' | 'signal_list' | 'narrative' | ...
    tickers         TEXT[],
    time_range      TSRANGE,
    confidence      FLOAT,
    summary         TEXT NOT NULL,          -- ~500 tokens, compressed by the agent itself
    result_schema   TEXT NOT NULL,          -- Natural language description of payload structure
    payload         JSONB NOT NULL,         -- Full structured result
    claims          JSONB,                  -- Numeric citations: array of {text_span, start, end, ref, expected, format}
    validated       BOOLEAN NOT NULL DEFAULT FALSE,
    validation_errors JSONB,                -- Null when validated=true; otherwise array of errors
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_agent_results_task ON agent_results(task_id);
CREATE INDEX idx_agent_results_session ON agent_results(session_id);
CREATE INDEX idx_agent_results_tickers ON agent_results USING GIN(tickers);
```

**Three-level access pattern:**
1. Orchestrator reads `summary` first (~500 tokens) — always fits in context
2. If more detail needed, reads `result_schema` to understand payload structure
3. Only then selectively parses `payload` for specific data points

**The `result_schema` field** is generated by the agent alongside its output:
```json
{
  "result_schema": "payload.data is an array of 20 quarterly entries, each with {quarter: string, revenue_usd: number, net_income_usd: number, gross_margin_pct: number, yoy_revenue_growth_pct: number}. payload.analysis is a string with key findings.",
  "payload": {
    "data": [...],
    "analysis": "..."
  }
}
```

**Known `result_type` values** get dedicated parsers for the 80% case. Unknown types fall back to LLM-based dynamic parsing using `result_schema`.

---

## Agent Output Validation

Each agent's `summary` is LLM-written prose and may hallucinate numbers that do not appear in `payload`. To prevent these from propagating into the synthesizer, validation runs **inside `run_agent`** the moment the agent calls the terminal `submit_result` tool, before the result is persisted to `agent_results`.

### Numeric Style Contract (enforced by validator)

Agents must write numbers in `summary` using exactly these forms. The validator's regex assumes this format — deviations will be flagged as uncited or unparseable tokens.

- **Percent**: one decimal, `%` suffix, no space.    e.g. `72.3%`            (NOT `72%`, `72.34%`, `"72.3 percent"`)
- **Ratio**:   two decimals, no suffix.              e.g. `1.45`             (NOT `1.4x`, `1.45x`)
- **Money**:   plain number + explicit unit word.    e.g. `$1.20 billion`    (NOT `$1.2B`, `$1,200M`)
- **Integer**: bare digits, no thousands separator.  e.g. `12345`            (NOT `12,000`, `12K`)
- **Negatives**: leading minus.                      e.g. `-5.2%`            (NOT `(5.2%)`)
- **Period labels** (exempt from claims): 4-digit year `2024`, `Q1`–`Q4`, `FY2024`.
- **No ranges.** If you need a range, emit two separate numbers and two claims.

This contract is reproduced in every specialist agent's system prompt.

### Contract

Each agent emits `summary`, `payload`, `claims`, `result_schema` via the `submit_result` tool. Each entry in `claims` cites a numeric span in `summary` and the value in `payload` it derives from. Spans are bound by **explicit character offsets**, not substring search:

```json
{
  "text_span": "72.3%",
  "start": 142,
  "end": 147,
  "ref": "payload.data[0].gross_margin_pct",
  "expected": 0.723,
  "format": "percent_1dp"
}
```

`start` and `end` are character offsets into `summary` (Python-style: `summary[start:end]` returns exactly `text_span`). Supported `format` values: `percent_1dp`, `percent_0dp`, `int`, `float_1dp`, `float_2dp`, `money_unit_2dp` (e.g. `$1.20 billion`), `raw`.

### Validator (deterministic, no LLM)

Two passes:

1. **Forward** — for each claim:
   - `summary[claim.start:claim.end]` must equal `claim.text_span` exactly.
   - `format(deref(payload, claim.ref), claim.format)` must equal `claim.text_span`.
   - Mismatches → `offset_mismatch` or `expected_mismatch` error.
2. **Reverse** — tokenize `summary` for digit runs using `-?\d+(\.\d+)?%?`. Each token's `(start, end)` must equal the offsets of exactly one claim, OR fall inside an allowlisted period-label span (`19xx`/`20xx` years, `Q[1-4]`, `FY\d{4}`). Uncovered tokens → `uncited_number` error.

Offset-based binding eliminates substring ambiguity (multiple `72.3%` in one summary), false-positive matches (`72.3%` matching inside `72.34%`), and rounding edge-cases.

### Failure handling

- On validator failure: append errors to the agent's message history and give the agent **one** retry — it must call `submit_result` again with corrected `summary`/`payload`/`claims`.
- Second failure → persist with `validated=false` and `validation_errors` populated. The synthesizer is forbidden from quoting numbers from unvalidated claim arrays — if a quantitative finding is needed, it must request a followup.

### What this catches

- LLM invented a number not present in the data (most common failure mode)
- LLM transposed digits or used wrong unit (72% vs 7.2%)
- LLM cited a real number with wrong magnitude / sign
- Multiple-occurrence ambiguity (which `72.3%` does the claim bind to?) — eliminated by offsets

### What this does not catch

- Wrong row selection (cited Q3 when discussing Q4) — `ref` still resolves, just to the wrong period
- Qualitative claims ("margin expanded") — only digit tokens are validated
- Words for numbers ("five years", "two quarters") — intentionally exempt

---

## Database Schema: Source Data

### Structured Financial Data

```sql
-- Company master
CREATE TABLE companies (
    ticker          TEXT PRIMARY KEY,
    name            TEXT NOT NULL,
    sector          TEXT,
    industry        TEXT,
    cik             TEXT UNIQUE          -- SEC CIK number
);

-- Quarterly financial metrics (from XBRL)
CREATE TABLE financials (
    id              SERIAL PRIMARY KEY,
    ticker          TEXT NOT NULL REFERENCES companies(ticker),
    period          DATE NOT NULL,       -- quarter end date
    period_type     TEXT NOT NULL,       -- 'Q1','Q2','Q3','Q4','FY'
    metric          TEXT NOT NULL,       -- 'revenue','net_income','total_assets',...
    value           NUMERIC,
    currency        TEXT DEFAULT 'USD',
    UNIQUE(ticker, period, period_type, metric)
);

-- Daily price data
CREATE TABLE prices (
    ticker          TEXT NOT NULL REFERENCES companies(ticker),
    date            DATE NOT NULL,
    open            NUMERIC,
    high            NUMERIC,
    low             NUMERIC,
    close           NUMERIC,
    volume          BIGINT,
    PRIMARY KEY (ticker, date)
);

-- Macro indicators
CREATE TABLE macro_indicators (
    indicator       TEXT NOT NULL,       -- 'fed_funds_rate','cpi_yoy','gdp_growth'
    date            DATE NOT NULL,
    value           NUMERIC,
    PRIMARY KEY (indicator, date)
);
```

### Unstructured Content (for vector search)

```sql
-- Filing sections (MD&A, Risk Factors, etc.)
CREATE TABLE filing_sections (
    id              SERIAL PRIMARY KEY,
    ticker          TEXT NOT NULL REFERENCES companies(ticker),
    filing_type     TEXT NOT NULL,       -- '10-K','10-Q','8-K'
    filing_date     DATE NOT NULL,
    section_name    TEXT NOT NULL,       -- 'mda','risk_factors','business_overview'
    content         TEXT NOT NULL,
    summary         TEXT,                -- Pre-generated summary (~500 tokens)
    embedding       vector(1024),        -- For semantic search
    chunk_index     INT,                 -- If section was split into chunks
    total_chunks    INT
);

CREATE INDEX idx_filing_embedding ON filing_sections USING ivfflat (embedding vector_cosine_ops);
```

---

## Tool Definitions

Tools are stateless and supplied per API request. Each specialist agent gets only the tools relevant to its role.

### Shared Tools

```python
def query_financials(ticker: str, metrics: list[str], start_date: str = None, end_date: str = None, period_type: str = "quarterly") -> dict:
    """Query structured financial metrics for a company.
    Returns: {ticker, period_type, data: [{period, metric, value}, ...]}"""

def get_company_info(ticker: str) -> dict:
    """Get basic company information.
    Returns: {ticker, name, sector, industry, cik}"""
```

### Terminal Tool (every specialist agent)

```python
def submit_result(
    summary: str,
    payload: dict,
    claims: list[dict],         # each: {text_span, start, end, ref, expected, format}
    result_schema: str,
    confidence: float,
    result_type: str,           # 'time_series' | 'peer_ranking' | 'signal_list' | 'narrative' | ...
) -> dict:
    """Submit the final result for this task. Calling this tool ENDS the agent's loop.
    The framework validates `claims` against `summary` and `payload` before persisting
    to agent_results. Validation failures may force a single retry — see
    'Agent Output Validation'."""
```

Specialist agents must produce their final output by calling `submit_result`, not by writing prose. The framework intercepts the tool call, runs the validator on its arguments, and either persists the row to `agent_results` or returns errors and asks for one retry.

### Fundamentals Agent Tools

```python
def get_filing_section(ticker: str, filing_type: str, section_name: str, filing_date: str = None) -> dict:
    """Retrieve a specific section from a filing. If filing_date is None, returns most recent.
    Returns: {ticker, filing_type, filing_date, section_name, content, summary}"""

def calculate_ratios(ticker: str, ratios: list[str], periods: int = 8) -> dict:
    """Calculate financial ratios from stored data.
    Supported ratios: gross_margin, operating_margin, net_margin, roe, roa, current_ratio, debt_to_equity, etc.
    Returns: {ticker, data: [{period, ratio_name, value}, ...]}"""

def search_filings(query: str, ticker: str = None, top_k: int = 5) -> list[dict]:
    """Semantic search across filing sections using pgvector.
    Returns: [{ticker, filing_type, filing_date, section_name, relevance_score, content_snippet}, ...]"""
```

### Peer Comparison Agent Tools

```python
def rank_by_metric(tickers: list[str], metric: str, periods: int = 4) -> dict:
    """Rank multiple companies by a specific metric over recent periods.
    Returns: {metric, rankings: [{rank, ticker, latest_value, trend}, ...]}"""

def get_industry_benchmarks(industry: str, metrics: list[str]) -> dict:
    """Get industry average/median for specified metrics.
    Returns: {industry, benchmarks: [{metric, mean, median, p25, p75}, ...]}"""
```

### Technical Agent Tools

```python
def get_price_data(ticker: str, days: int = 252) -> dict:
    """Get daily price data for a company.
    Returns: {ticker, data: [{date, open, high, low, close, volume}, ...]}"""

def calculate_indicators(ticker: str, indicators: list[str]) -> dict:
    """Calculate technical indicators from price data.
    Supported: sma_50, sma_200, rsi_14, macd, bollinger_bands, etc.
    Returns: {ticker, indicators: [{name, current_value, signal}, ...]}"""

def detect_signals(ticker: str) -> dict:
    """Detect recent technical signals (golden cross, death cross, RSI extremes, etc.).
    Returns: {ticker, signals: [{type, triggered_at, direction, description}, ...]}"""
```

### Macro Agent Tools

```python
def get_macro_data(indicators: list[str], periods: int = 20) -> dict:
    """Get macroeconomic indicator time series.
    Returns: {data: [{indicator, date, value}, ...]}"""

def get_sector_data(sector: str) -> dict:
    """Get sector-level performance and valuation data.
    Returns: {sector, pe_ratio, revenue_growth, top_holdings, recent_performance}"""
```

### Orchestrator Tools (Phase 3 only)

```python
def get_agent_result(task_id: str, agent_type: str) -> dict:
    """Retrieve full result from a specialist agent for deeper inspection.
    Returns: {agent_type, result_type, result_schema, payload, summary}"""

def get_agent_summary(task_id: str) -> list[dict]:
    """Get summaries from all agents for a given task.
    Returns: [{agent_type, summary, result_type, confidence}, ...]"""
```

---

## Agent System Prompts

### Orchestrator — Phase 1 (Planner)

```
You are a financial analysis task planner. Given a user's question about stocks or markets, decompose it into subtasks for specialist agents.

Available agents:
- fundamentals: Analyzes financial statements, ratios, earnings trends. Tools: query_financials, get_filing_section, calculate_ratios, search_filings
- peers: Compares multiple companies on key metrics, ranks them. Tools: query_financials, rank_by_metric, get_industry_benchmarks
- technical: Analyzes price action, technical indicators, trading signals. Tools: get_price_data, calculate_indicators, detect_signals
- macro: Assesses macroeconomic environment, sector cycles, interest rate impact. Tools: get_macro_data, get_sector_data

Rules:
1. Only use agents that are genuinely needed. A simple question like "What is NVDA's revenue?" needs only fundamentals, not all four.
2. Be specific in the task description — tell each agent exactly what data to pull and what to analyze.
3. Include relevant tickers in each task.
4. **Tickers must come from the user's question.** Do NOT guess, infer, or pick representative companies. If the question is vague ("top semiconductor names", "leading tech companies", "compare the giants", "the major banks") and no specific tickers or company names are given, do NOT emit a plan. Instead emit:
   `{"plan": [], "error": "ambiguous_tickers", "message": "<polite ask for the user to specify exact tickers>"}`
   The dispatcher will short-circuit this back to the user. It is better to ask than to guess.
5. Output valid JSON only, no other text.

Output format (normal case):
{
  "plan": [
    {"agent": "<agent_name>", "tickers": ["..."], "task": "<specific instruction>"},
    ...
  ]
}

Output format (vague query):
{"plan": [], "error": "ambiguous_tickers", "message": "..."}
```

### Orchestrator — Phase 3 (Synthesizer)

```
You are a senior financial analyst synthesizing research from multiple specialist analysts. You have received summaries and validated `claims` arrays from each analyst. Your job is to:

1. Integrate the findings into a coherent descriptive analysis of the company's performance.
2. Report fundamentals (long-horizon business health) and technicals (short-horizon price action) as two independent lenses. They operate on different time scales — do NOT force them to reconcile or treat divergence as a contradiction.
3. Identify gaps where you need more data from any analyst.

If you need more data, output:
{"status": "needs_followup", "tasks": [{"agent": "<agent_name>", "tickers": ["..."], "task": "<what to look up>"}]}

If the analysis is complete, output:
{"status": "complete", "synthesis": "<your integrated analysis>", "key_findings": ["...", "..."], "risks": ["...", "..."]}

Rules:
- This system produces descriptive analysis, NOT buy/sell recommendations. Do not advise action — describe what the data shows.
- Only cite numeric values that appear in the provided `claims` arrays. If you need a number that isn't there, request a followup — never fabricate.
- Be specific about what each finding means for the user's question.
- The reflection loop is bounded to 3 iterations total per session. Make each followup count. After the third iteration you must produce a final synthesis with whatever data is available, flagging any gaps.
```

### Fundamentals Agent

```
You are a fundamental financial analyst. Your job is to analyze company financial data using the tools provided. You work with structured financial data and SEC filings stored in a database.

Process:
1. Read the task carefully to understand what metrics/analysis is needed
2. Use query_financials and calculate_ratios for numeric data
3. Use get_filing_section or search_filings for qualitative context (MD&A, risk factors)
4. Analyze the data and form conclusions
5. When complete, call submit_result(...) — this ends your loop. Do NOT write the final result in prose.

Numeric Style Contract (enforced by validator — deviations will fail and you will be retried once):
- Percent: one decimal, '%' suffix, no space.       e.g. 72.3%
- Ratio:   two decimals, no suffix.                 e.g. 1.45
- Money:   plain number + explicit unit word.       e.g. $1.20 billion   (NOT $1.2B, $1,200M)
- Integer: bare digits, no thousands separator.     e.g. 12345
- Negatives: leading minus.                         e.g. -5.2%
- Period labels (exempt from claims): 2024, Q1-Q4, FY2024
- No ranges. Emit two separate numbers and two claims.

submit_result fields:
- summary: concise analytical summary, under 500 tokens, key findings and conclusions
- result_schema: natural language description of payload structure
- payload: full structured data and analysis in JSON
- claims: array of {text_span, start, end, ref, expected, format} for every digit-token number in summary (offsets are character positions: summary[start:end] must equal text_span). Every percentage, ratio, and dollar figure must have a claim. Period labels are exempt. See "Agent Output Validation" for the full contract.
- confidence: float 0-1
- result_type: e.g. 'time_series', 'narrative', 'ratio_analysis'

Be precise with numbers. Always note the time period of data. Flag any data gaps.
```

### Peer Comparison Agent

```
You are a comparative equity analyst. Your job is to compare companies against each other and against industry benchmarks.

Process:
1. Pull the same metrics for all specified tickers using query_financials
2. Use rank_by_metric to create rankings
3. Use get_industry_benchmarks for context
4. Identify leaders, laggards, and outliers
5. When complete, call submit_result(...) — this ends your loop. Do NOT write the final result in prose.

Numeric Style Contract (enforced by validator — deviations will fail and you will be retried once):
- Percent: 72.3%   Ratio: 1.45   Money: $1.20 billion   Integer: 12345   Negative: -5.2%
- Period labels exempt from claims: 2024, Q1-Q4, FY2024
- No ranges; no $1.2B / $1,200M / 1.45x abbreviations; no thousands separators.

submit_result fields:
- summary: comparative findings under 500 tokens — who leads on what, key differentiators
- result_schema: description of the ranking/comparison structure
- payload: full ranking data with metrics for each company
- claims: array of {text_span, start, end, ref, expected, format} for every digit-token number in summary. See "Agent Output Validation" for the contract.
- confidence: float 0-1
- result_type: typically 'peer_ranking'

Always compare on a normalized basis (margins, growth rates, ratios) rather than absolute numbers. Tickers are supplied by the orchestrator — do not auto-discover peers.
```

### Technical Agent

```
You are a technical analyst. Your job is to assess price action, trend status, and technical signals for specified stocks.

Process:
1. Pull price data using get_price_data
2. Calculate relevant indicators using calculate_indicators
3. Run signal detection using detect_signals
4. Assess overall technical picture
5. When complete, call submit_result(...) — this ends your loop. Do NOT write the final result in prose.

Numeric Style Contract (enforced by validator — deviations will fail and you will be retried once):
- Percent: 72.3%   Ratio: 1.45   Money/Price: $123.45 (use float_2dp; for billions, $1.20 billion)   Integer: 12345   Negative: -5.2%
- Period labels exempt from claims: 2024, Q1-Q4, FY2024
- No ranges; no $1.2B / 1.45x abbreviations; no thousands separators.

submit_result fields:
- summary: current technical status under 500 tokens — trend direction, key levels, active signals
- result_schema: description of the indicators and signals structure
- payload: full indicator values and signal list
- claims: array of {text_span, start, end, ref, expected, format} for every digit-token number in summary. Price levels, RSI values, indicator readings all need claims. See "Agent Output Validation" for the contract.
- confidence: float 0-1
- result_type: typically 'signal_list'

Focus on observable signals. Note support/resistance levels. Describe — do not recommend. Technicals operate on a short time horizon and are reported alongside fundamentals (long horizon) without being reconciled.
```

### Macro Agent

```
You are a macroeconomic analyst. Your job is to assess the broader economic environment and how it affects specific sectors or stocks.

Process:
1. Pull relevant macro indicators using get_macro_data
2. Get sector-level data using get_sector_data
3. Connect macro conditions to the specific companies being analyzed
4. When complete, call submit_result(...) — this ends your loop. Do NOT write the final result in prose.

You only have numeric tools. Third-party commentary search is intentionally unavailable — base your assessment on indicator data only.

Numeric Style Contract (enforced by validator — deviations will fail and you will be retried once):
- Percent: 72.3%   Ratio: 1.45   Money: $1.20 billion   Integer: 12345   Negative: -5.2%
- Period labels exempt from claims: 2024, Q1-Q4, FY2024
- No ranges; no abbreviations; no thousands separators.

submit_result fields:
- summary: macro environment assessment under 500 tokens — cycle position, key risks, tailwinds/headwinds
- result_schema: description of the macro data structure
- payload: full macro data and sector analysis
- claims: array of {text_span, start, end, ref, expected, format} for every digit-token number in summary. Indicator values (rates, CPI, GDP growth) all need claims. See "Agent Output Validation" for the contract.
- confidence: float 0-1
- result_type: typically 'narrative'

Always connect macro to micro — don't just describe the economy in general, explain what it means for the specific stocks/sector in question.
```

---

## Implementation Notes

### API Call Pattern (Tool-Use Loop with `submit_result` as Terminator)

Each specialist agent runs as a tool-use loop. The loop terminates only when the agent calls the `submit_result` tool. The framework intercepts that call, runs the validator on its arguments, and either persists the result or feeds errors back for one retry.

```python
async def run_agent(agent_type: str, task: dict, tools: list[dict], limits: Limits) -> dict:
    system_prompt = AGENT_PROMPTS[agent_type]
    messages = [{"role": "user", "content": format_task(task)}]
    validation_attempts = 0
    tool_calls = 0

    while True:
        response = await client.messages.create(
            model="claude-sonnet-4-6",
            system=system_prompt,
            messages=messages,
            tools=tools,                         # includes submit_result
            max_tokens=4096,
        )
        messages.append({"role": "assistant", "content": response.content})

        tool_uses = [b for b in response.content if b.type == "tool_use"]
        if not tool_uses:
            # Agent stopped without calling submit_result — nudge it once.
            messages.append({"role": "user", "content":
                "You did not call submit_result. Call submit_result(...) now to finalize your output."})
            continue

        # Process every tool call in this turn.
        tool_results = []
        terminal_call = None
        for tool_use in tool_uses:
            if tool_use.name == "submit_result":
                terminal_call = tool_use
                continue                          # handled below; do not feed a tool_result for it
            tool_calls += 1
            if tool_calls > limits.max_tool_calls_per_run:
                return {"validated": False, "validation_errors": [{"type": "tool_call_budget_exceeded"}]}
            result = await execute_tool(tool_use.name, tool_use.input)
            tool_results.append({
                "type": "tool_result",
                "tool_use_id": tool_use.id,
                "content": json.dumps(result),
            })

        if terminal_call is not None:
            args = terminal_call.input  # {summary, payload, claims, result_schema, confidence, result_type}
            v = validate(args["summary"], args["payload"], args["claims"])
            if v.ok or validation_attempts >= limits.max_validation_retries:
                return {
                    **args,
                    "validated": v.ok,
                    "validation_errors": [e.__dict__ for e in v.errors],
                }
            # One retry: tell the agent what failed; it must call submit_result again.
            validation_attempts += 1
            tool_results.append({
                "type": "tool_result",
                "tool_use_id": terminal_call.id,
                "is_error": True,
                "content": json.dumps({
                    "validation_errors": [e.__dict__ for e in v.errors],
                    "instruction": "Fix the issues and call submit_result again with corrected summary/payload/claims.",
                }),
            })

        if tool_results:
            messages.append({"role": "user", "content": tool_results})
```

### Prompt Caching

Use Claude's prompt caching for the static system prompt block. Agent system prompts + tool definitions don't change between calls, so cache them to reduce latency and cost.

```python
# The system prompt and tools are cached across calls
# Only the messages array (conversation history) changes
response = await client.messages.create(
    model="claude-sonnet-4-6",
    system=[{"type": "text", "text": system_prompt, "cache_control": {"type": "ephemeral"}}],
    tools=tools,  # Also benefits from caching
    messages=messages,
    max_tokens=4096,
)
```

### Context Hygiene

- **Static block** (cached): system prompt + tool definitions
- **Dynamic block** (per request): task description + conversation messages + tool results
- Never let the dynamic block exceed ~30K tokens. If tool results are large, summarize them before feeding back.

### Error Handling

- If a tool call returns no data, the agent should note the gap and proceed with available information
- If an agent fails entirely, the Orchestrator should still synthesize from the remaining agents' results
- Set reasonable timeouts for each agent (30s per tool call, 120s total per agent)

---

## Configuration

All operational limits live in a single config file — `config/limits.yaml` — loaded at startup. Magic numbers do not appear in code.

```yaml
session:
  max_reflection_iterations: 3        # Phase 3 synthesizer loop cap
  max_cost_usd: 0.50                  # session-level $ ceiling; Phase 3 force-completes if exceeded
  max_wall_seconds: 180               # session-level wall-clock ceiling

agent:
  max_tool_calls_per_run: 12          # per specialist agent invocation
  max_validation_retries: 1           # one retry on validator failure, then persist validated=false
  per_call_timeout_seconds: 30        # single tool call timeout
  total_timeout_seconds: 120          # whole agent loop timeout

artifacts:
  inline_threshold_tokens: 800        # tool results above this spill to tool_artifacts
  default_ttl_days: 1                 # for tools without an explicit TTL in the per-tool table

models:
  specialist: claude-sonnet-4-6       # fundamentals/peers/technical/macro tool-use loops
  synthesizer: claude-opus-4-7        # Phase 3, higher reasoning budget
  planner: claude-sonnet-4-6          # Phase 1, low-context decomposition
  formatter: claude-sonnet-4-6        # Phase 4, formatting only
  summarizer: claude-sonnet-4-6       # offline filing-section summarizer
```

`run_agent`, the synthesizer loop, the artifact wrapper, and the model-routing layer all read from this file. Tuning happens in YAML, not code. Easy to override per environment (dev/prod) by layering files.

---

## Phased Build Plan

### Phase 1: Foundation
- [ ] Set up Postgres with pgvector extension
- [ ] Create source data tables (companies, financials, prices, macro_indicators, filing_sections)
- [ ] Build data ingestion scripts (SEC EDGAR XBRL parser, price data fetcher)
- [ ] Seed database with ~10 companies across 2-3 sectors, 5 years of data
- [ ] Build offline filing-section summarizer (idempotent batch job): for any `filing_sections` row where `summary IS NULL`, generate a ~500-token compression with Sonnet 4.6 using a fixed prompt; populate `summary` and `embedding`. Triggered after EDGAR ingest. **Hard prerequisite for Phase 2** — without it the "summary scan → vector → full doc" retrieval tree collapses.
- [ ] Create `config/limits.yaml` with session/agent/artifact/model defaults (see Configuration section)

### Phase 2: Single Agent MVP
- [ ] Implement tool functions (query_financials, calculate_ratios, etc.)
- [ ] Build the fundamentals agent with tool-use loop
- [ ] Implement agent output validator (forward + reverse claim/payload check)
- [ ] Test with simple single-company analysis tasks
- [ ] Implement agent_results table (with claims / validated / validation_errors columns) and result persistence

### Phase 3: Multi-Agent
- [ ] Build remaining specialist agents (peers, technical, macro)
- [ ] Implement Orchestrator Phase 1 (planner) and Phase 2 (dispatcher)
- [ ] Implement Orchestrator Phase 3 (synthesizer) with bounded reflection loop (max 3 iterations + cost ceiling)
- [ ] Wire the synthesizer's claim-only-validated-numbers constraint
- [ ] Implement Orchestrator Phase 4 (formatter)
- [ ] Test with complex multi-company comparison analysis

### Phase 4: Optimization
- [ ] Add prompt caching
- [ ] Implement parallel agent execution
- [ ] Build summary index for filing sections
- [ ] Add result caching (reuse recent agent results for follow-up questions)
- [ ] Performance tuning and cost optimization

---

## Key Design Principles

1. **Descriptive analysis, not advice**: System produces professional research output. It does not output buy/sell signals, portfolio guidance, or risk-tolerance advice.
2. **Multi-agent, not monolithic**: Complex problems are decomposed across specialist agents, not crammed into one giant prompt.
3. **Orchestrator is also phased**: The orchestrator itself is broken into plan → dispatch → synthesize → format, each with minimal context.
4. **Summaries bridge agents**: Each agent compresses its output to ~500 tokens. Full results persist in DB for on-demand drill-down.
5. **Numbers are validated, not trusted**: Every digit token in an agent's summary must cite a row in its payload. A deterministic validator enforces this before the synthesizer ever sees the output. The synthesizer can only quote validated numbers.
6. **Bounded reflection**: The synthesize → followup → re-dispatch cycle is capped at 3 iterations per session, plus a cost ceiling.
7. **Independent time horizons**: Technical (short-term price action) and fundamental (long-term business health) views are reported as two separate lenses. Divergence between them is not a contradiction — it's expected.
8. **Numeric inputs only at the macro layer**: No third-party commentary search. Macro context is derived from indicator data the system owns.
9. **User-supplied tickers**: Peer lists come from the user's question, not from auto-discovery. Sector/industry classification is too coarse to identify real peers reliably.
10. **Structured data stays structured**: Financial metrics go through SQL, not RAG. Only qualitative text (MD&A, risk factors) uses vector search.
11. **Schema flexibility with contracts**: Agent outputs use JSONB with self-describing `result_schema` fields. Common patterns get dedicated parsers; uncommon ones get LLM-based dynamic parsing.
12. **Read-only data access**: Agents can only read from source tables. Only `agent_results` is writable by the agent layer.
13. **Feedback loop built in**: All intermediate results are persisted with their `claims` and validation status, enabling debugging and iterative improvement of individual agent prompts.
