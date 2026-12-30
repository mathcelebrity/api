# MathCelebrity API

🚀 Instant math problem solving, step-by-step explanations, and quiz generation — powered by the MathCelebrity S.M.A.R.T. algorithm.

---

## 🔗 Official Documentation
👉 https://www.mathcelebrity.com/apidocs.php

---

## Release Notes
👉 https://api.mathcelebrity.com/release-notes.php

## Status
[![Better Stack Badge](https://uptime.betterstack.com/status-badges/v1/monitor/2qdhs.svg)](https://status.mathcelebrity.com)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/mathcelebrity/api)

---

## ✨ What This API Does

The MathCelebrity API allows developers, platforms, and AI agents to:

- Solve math problems instantly
- Generate step-by-step explanations
- Create randomized quizzes and worksheets
- Support topics from middle school through college

All responses are generated in **under 1 second** using a proprietary pattern-recognition engine.

---

## MCP server for AI assistants

MathCelebrity has a hosted [Model Context Protocol](https://modelcontextprotocol.io) server, so an AI assistant can solve problems, make quizzes and look up standards with fixed rules. There is nothing to install.

```
https://api.mathcelebrity.com/mcp
```

**Claude Code:** set `MATHCELEBRITY_API_KEY` in your environment and add this to `.mcp.json`:

```json
{
  "mcpServers": {
    "mathcelebrity": {
      "type": "http",
      "url": "https://api.mathcelebrity.com/mcp",
      "headers": { "Authorization": "Bearer ${MATHCELEBRITY_API_KEY}" }
    }
  }
}
```

**VS Code with GitHub Copilot:** add this to `~/.copilot/mcp-config.json`, then sign in to MathCelebrity when VS Code asks:

```json
{
  "mcpServers": {
    "mathcelebrity": {
      "type": "http",
      "url": "https://api.mathcelebrity.com/mcp",
      "oauthClientId": "mcapp_vscode",
      "tools": ["*"]
    }
  }
}
```

To use an API key instead, set `MATHCELEBRITY_API_KEY` in your environment and replace the `oauthClientId` line with:

```json
"headers": { "Authorization": "Bearer ${MATHCELEBRITY_API_KEY}" },
```

**Claude on the web and desktop:** add a custom connector with the address above, choose your own OAuth client, and use the client ID `mcapp_claude` with no secret.

| Tools | Access |
|---|---|
| `solve_math_problem`, `generate_quiz`, `get_practice_problem`, `get_anagram`, `define_math_term` | API key or sign-in |
| `find_calculator`, `list_calculators`, `list_subjects`, `list_standards`, `list_products`, `search_faqs`, and the test result tools | None |

[Setup for other assistants](https://www.mathcelebrity.com/agents/#mcp), with notes on which ones have been tested.

---

## ⚡ Key Features

- 🧠 **S.M.A.R.T. Algorithm** (Systematic Mathematical Algorithm Reducing Time)
- ⏱️ Sub-second response times
- 📚 Coverage: Algebra, Geometry, Trigonometry, Calculus, Statistics
- 🔄 Randomized quiz generation (500+ calculators)
- 📄 Worksheet + PDF generation
- 🌍 Global usage (students, teachers, edtech platforms)
- 🔐 Secure API key authentication

---

## 🚀 Quick Start

### 1. Get an API Key
Sign up here:
👉 https://www.mathcelebrity.com/apidocs.php

---

## Official SDKs

- JavaScript: https://github.com/mathcelebrity/js-sdk
- Python: https://github.com/mathcelebrity/python-sdk
- PHP: https://github.com/mathcelebrity/php-sdk

Each SDK's README says how to install it. All three work with an API key and with OAuth 2.0.

Need another language? [Open an issue](https://github.com/mathcelebrity/api/issues/new) and tell us which one. Until then, you can call the API directly or generate a client from [openapi.yaml](openapi.yaml).

## Example with an API key

```bash
curl https://api.mathcelebrity.com/solve \
  -H "Authorization: Bearer YOUR_API_KEY" \
  --data-urlencode "q=2x-9=31"
```

A shortened reply:

```json
{
  "title": "Equation and Inequalities",
  "answer": "x=20",
  "mathsteps": { "1": "Solve for x", "2": "2x - 9 = 31", "3": "..." },
  "subject": "Algebra",
  "grade_level": "High School"
}
```

## OAuth 2.0: apps that work for other people

An app or AI agent can work for a MathCelebrity member without seeing a password or an API key. The member signs in at MathCelebrity, sees what the app wants and chooses Allow or Cancel, and can disconnect it at any time.

1. [Register your app](https://www.mathcelebrity.com/developer-apps.php). It works for your own account at once, and for other people after MathCelebrity has reviewed it.
2. Send the person to `https://api.mathcelebrity.com/oauth/authorize` (authorization code, PKCE with S256, and a `state`).
3. Exchange the code at `https://api.mathcelebrity.com/oauth/token`.
4. Call the API with `Authorization: Bearer ACCESS_TOKEN`.

| Permission | What it opens |
|---|---|
| `math:solve` | `/solve`, `/random`, `POST /v1/solutions` |
| `math:read` | `/define`, `/subjects`, `/calculators`, `/problemoftheday`, `/trend` |
| `quiz:generate` | `/randomquiz`, `/quiztopics`, `POST /v1/quizzes` |
| `puzzle:generate` | `/sudoku`, `/anagram` |
| `catalog:read` | `/products`, `/version`, `/endpoints`, `/capabilities`, `/standards` |

Programs can read the settings at https://api.mathcelebrity.com/.well-known/oauth-authorization-server. The [full guide](https://www.mathcelebrity.com/apidocs.php#oauth) covers refresh tokens, errors and limits.

## Main endpoints

| Endpoint | What it does |
|---|---|
| `/solve` | Solves a math problem with steps |
| `/random` | A random practice problem. Optional: `topic`, `grade`, `difficulty`, `standard` |
| `/define` | Defines a math term |
| `/randomquiz` | A random quiz question |
| `/anagram` | A math word, its anagram and its definition. Optional: `date` (YYYY-MM-DD) |
| `/calculators` | All calculators and what they can do. Optional: `subject`, such as `Linear Algebra` |
| `/subjects` | The math subjects with the number of calculators in each. Optional: `subject` |
| `/standards` | Education standards of the Common Core and 50 states. Optional: `state`, such as `Texas`, and `details=no` for only the list of sets |
| `/sudoku` | A sudoku puzzle |
| `POST /v1/solutions` | Plain-text answer and steps |
| `POST /v1/quizzes` | 1 to 20 questions of one calculator |
| `POST /v1/worksheets` | A saved printable PDF worksheet with an answer key, and its page `view_url` (API key only) |
| `GET /v1/printables` | Finds sheets to print: worksheets, flashcards, task cards, exit tickets, bingo games, spiral reviews, manipulatives, graph paper (no key) |
| `GET /v1/printables/worksheet` | Builds a worksheet with your topics, number of questions and versions (no key) |
| `POST /v1/checkout/sessions` | Prepares a checkout of the yearly plan, the monthly plan or 1,000 API calls. The buyer pays on Shopify or Stripe (API key only) |
| `GET /v1/credits` | Calls left on your key, and a payment link for more |
| `https://api.mathcelebrity.com/mcp` | [MCP server](https://www.mathcelebrity.com/agents/#mcp) for AI assistants |

[openapi.yaml](openapi.yaml) describes all of them. The newest version is always at https://api.mathcelebrity.com/openapi.json.

## How to cite

Use the details in [CITATION.cff](CITATION.cff), or "Cite this repository" in the About box on GitHub. This repository is documentation. The API itself is a hosted service. If you name an API version, take it from the [release notes](https://api.mathcelebrity.com/release-notes.php).
