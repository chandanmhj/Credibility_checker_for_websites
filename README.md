<h1 align="center">Website Credibility Checker</h1>

Review a website’s trust signals and explore the factors behind its credibility score on a scale from 0 to 100.

<p align="center">
  Enter a website URL to get a trust score out of 100 and see which details raised or lowered it.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-663399?logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
</p>

<!-- Add a screenshot of the results here.
<p align="center"><img src="./assets/demo.png" alt="Trust score and detailed results for the four website checks" width="800"></p>
-->

> [!NOTE]
> The score reflects patterns found in a URL and a single page. A high score cannot confirm that a website is legitimate or that its claims are accurate.

## Contents

- [About](#about)
- [How the score works](#how-the-score-works)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Running it locally](#running-it-locally)
- [Using the API](#using-the-api)
- [Limitations](#limitations)
- [Author](#author)

## About

Website Credibility Checker is a Flask app that looks for signs of credibility and potential red flags on a web page. Enter a URL and select **Check Credibility** to see the overall score, a short summary, and the findings behind each check.

For example, a page might list an email address and phone number but also contain repeated pop-up prompts. The detailed report shows both findings so you can decide what to investigate further.

## How the score works

The app adds `https://` when you enter a domain without a scheme. It then fetches the page and applies four sets of rules to the URL and returned HTML.

| Check | What it looks for | Max points |
| :--- | :--- | ---: |
| HTTPS | Whether the submitted URL starts with `https://` | 30 |
| Contact information | Email addresses, phone numbers, address-related terms, and contact links | 35 |
| Content quality | Word count, sentence count, capitalization, and punctuation | 25 |
| Suspicious patterns | Flagged phrases, hidden text, repeated pop-up code, and unusual URL patterns | 40 |
| **Total** | | **130** |

The suspicious-pattern check starts at 40 points and deducts points for each matching rule. The other checks add points for the signals they find.

The app divides the total by 130, multiplies by 100, and rounds down. For example, **104 out of 130 points gives a trust score of 80**.

| Trust score | App summary |
| :--- | :--- |
| 80–100 | High credibility |
| 60–79 | Moderate credibility |
| 40–59 | Low credibility |
| 0–39 | Suspicious |

## Tech stack

| Part | Tool |
| :--- | :--- |
| Backend | Python, Flask |
| Page requests | Requests |
| Pattern matching | Python regular expressions (`re`) |
| Frontend | HTML, CSS, JavaScript |
| Deployment configuration | Vercel |

## Project structure

| File | What it does |
| :--- | :--- |
| [`app.py`](./app.py) | Serves the web interface and handles API requests |
| [`credibility_checker.py`](./credibility_checker.py) | Fetches the page, runs the four checks, and calculates the trust score |
| [`templates/index.html`](./templates/index.html) | Contains the URL form, styles, and JavaScript that displays the results |
| [`requirements.txt`](./requirements.txt) | Lists Python dependencies |
| [`vercel.json`](./vercel.json) | Configures the Flask function for Vercel |

## Running it locally

You need Git, Python 3 with pip, and an internet connection to fetch websites. No API key is required.

### 1. Clone the repository

```bash
git clone https://github.com/chandanmhj/Credibility_checker_for_websites.git
cd Credibility_checker_for_websites
python -m venv .venv
```

### 2. Activate the virtual environment

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies and start the app

```bash
python -m pip install -r requirements.txt
python app.py
```

Open [localhost:5000](http://localhost:5000), enter `www.wikipedia.org`, and select **Check Credibility**. Scroll to **Detailed Analysis** to see how each check contributed to the score.

> [!TIP]
> To try the scoring logic without starting Flask, run `python credibility_checker.py`. The script checks Wikipedia and prints the score, summary, contact details, and suspicious patterns in the terminal.

## Using the API

| Method | Route | Purpose |
| :--- | :--- | :--- |
| GET | [`/`](http://localhost:5000/) | Open the web interface |
| POST | `/check` | Analyze a URL supplied in a JSON request |
| GET | [`/test`](http://localhost:5000/test) | Run the built-in Wikipedia check and return JSON |

With the Flask server running, you can also submit a URL from Python.

```python
import requests

response = requests.post(
    "http://localhost:5000/check",
    json={"url": "https://www.wikipedia.org"},
    timeout=20,
)
response.raise_for_status()
result = response.json()

if "error" in result:
    print(result["error"])
else:
    print(f"Trust score: {result['trust_score']}/100")
    print(result["summary"])
    for check in result["checks"].values():
        print(check["message"])
```

## Limitations

- **Page coverage.** The checker reads the HTML returned by one request. It does not follow contact links or run JavaScript to load additional content.
- **Contact details.** The rules recognize common formats but cannot verify who owns an email address or phone number.
- **Content quality.** Length and formatting affect the score. A short, accurate page may earn fewer points than a long, misleading one.
- **Failed requests.** If the page cannot be fetched, the response can contain an `error` and a default score of zero. Treat that as an incomplete check.

## Author

**Chandan MHJ**

[![GitHub](https://img.shields.io/badge/GitHub-chandanmhj-181717?logo=github&logoColor=white)](https://github.com/chandanmhj)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-chandanmhj-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chandanmhj)
[![Website](https://img.shields.io/badge/Website-chandanmhj.in-000000?logo=googlechrome&logoColor=white)](https://chandanmhj.in)
