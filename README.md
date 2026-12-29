# TrustLens

TrustLens is an AI-powered company due-diligence web app. Enter a company name or website, and it collects public evidence from four sources, then uses an LLM to rate how strong and consistent that evidence is.

Missing information is never treated as proof of fraud. A low score requires concrete evidence of a problem.

## Features

- Search by company name (`Stripe`) or domain (`stripe.com`)
- Evidence from WHOIS records, the company website, GitHub and web search
- A 0–100 evidence score with an assessment, confidence level and summary
- Supporting signals, risk signals, missing information and an evidence trail
- Live progress in the browser using Server-Sent Events
- If one source fails, the analysis continues with the others
- Responsive interface with dark mode

## How it works

1. **Resolve:** turn a company name into its official domain.
2. **Collect:** gather WHOIS, website, GitHub and web search evidence.
3. **Normalize:** combine the results into one structured evidence packet.
4. **Analyze:** send the packet to Mistral AI and validate the JSON response.
5. **Report:** show the score, reasoning and underlying evidence.

## Tech stack

| Area | Technology |
|---|---|
| Backend | Python, Flask, Server-Sent Events |
| AI | Mistral AI API |
| Data collection | Tavily Search API, GitHub REST API, python-whois, BeautifulSoup, Requests |
| Frontend | HTML, CSS, JavaScript |
| Serverless backend | Modal, FastAPI |

## Getting started

You need Python 3 (tested with 3.12), a [Mistral API key](https://console.mistral.ai) and a [Tavily API key](https://app.tavily.com).

> **Note:** Mistral's Free mode does not include API usage. Without prepaid credits or a paid plan, the AI analysis step fails with a 402 error, but the collected evidence is still shown.

1. Clone the repository:

   ```bash
   git clone https://github.com/yakshmaja/TrustLens.git
   cd TrustLens
   ```

2. Create and activate a virtual environment outside the repository folder:

   ```powershell
   # Windows PowerShell
   python -m venv ..\.venv
   ..\.venv\Scripts\Activate.ps1
   ```

   ```bash
   # macOS / Linux
   python3 -m venv ../.venv
   source ../.venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and add your keys:

   | Variable | Required | Purpose |
   |---|---|---|
   | `MISTRAL_API_KEY` | Yes | AI analysis |
   | `TAVILY_API_KEY` | Yes | Web search and company name lookup |
   | `GITHUB_TOKEN` | No | Raises the GitHub API rate limit |
   | `MISTRAL_MODEL` | No | Defaults to `ministral-14b-2512` |

   Never commit `.env`.

5. Start the server:

   ```bash
   python server.py
   ```

6. Open <http://localhost:5000>.

The server listens on all network interfaces, so other devices on your network may be able to reach it.

To use the command line instead, run `python app.py`.

## Score guide

| Score | Meaning |
|---|---|
| 90–100 | Very strong evidence |
| 75–89 | Strong evidence |
| 55–74 | Moderate evidence |
| 35–54 | Limited or inconsistent evidence |
| 0–34 | Serious evidence-backed concerns |

## Project structure

| Path | Purpose |
|---|---|
| `server.py` | Flask web server and live progress stream |
| `app.py` | Command-line version |
| `modal_app.py` | Serverless backend for Modal |
| `whoislook.py` | WHOIS lookup |
| `websiteScrap.py` | Website scraper |
| `github_collector.py` | GitHub evidence collector |
| `tavily_collector.py` | Web search and domain lookup |
| `evidence_normalizer.py` | Builds the evidence packet |
| `mistral_reasoner.py` | AI prompt, analysis and response validation |
| `web/` | Frontend |

## Limitations

- The score measures the strength of the evidence found. It is not a probability of fraud, a financial risk rating or a guarantee of safety.
- Websites that rely heavily on JavaScript may return limited content.
- Private GitHub repositories are not visible to TrustLens.
- AI-generated analysis can be wrong, so check important findings against the original sources.
