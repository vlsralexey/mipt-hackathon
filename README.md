<h1 align="center">
  <img src="frontend/public/logo.png" alt="" width="96" /><br />
  Co7 × MIPT
</h1>

<p align="center">
  An AI agent that reads a procurement spec, finds comparable prices and drafts the price justification.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-C73A00?style=flat" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/FastAPI-C73A00?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-19-C73A00?style=flat&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Playwright-Chromium-C73A00?style=flat" alt="Playwright with Chromium" />
  <img src="https://img.shields.io/badge/Docker-C73A00?style=flat&logo=docker&logoColor=white" alt="Docker" />
</p>

<p align="center">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <img src="docs/assets/demo.webp" alt="Uploading a spec for a 3D printer, answering the agent's question, watching it browse supplier sites, and reading the finished report" width="960" />
</p>

<p align="center">
  <sub>A real search for a CreatBot D600 PRO printer, cut from about 13 minutes to 30 seconds.</sub>
</p>

When a Russian university runs a public tender, someone has to justify the starting price, known as the НМЦК (initial maximum contract price). The usual method is to find similar offers, bring them to the same units and VAT, drop the outliers and write it all up.

Upload the spec as DOCX, PDF, TXT or Markdown. The agent searches the state procurement registry and supplier websites, compares what it finds with your requirements, and writes a report with a source link for every price. You can export it to DOCX.

We built it in two days at a MIPT hackathon in November 2026. The interface and reports are in Russian.

## Features

<table>
<tr>
<td width="50%" valign="middle">

### Calculations you can check

The model only reads pages and compares specs. Prices are calculated in plain Python, and the report shows the formulas along with the accepted price range and the outliers.

A final price needs at least three usable offers and a coefficient of variation of 33% or less. Otherwise you get a warning, and the average is shown for reference only.

</td>
<td width="50%">
  <img src="docs/assets/calculation.webp" alt="Report section for office paper with a price chart, the average formula, a 13% spread and one outlier" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Excluded offers

They stay in the report with a link and a reason. Open one to see which requirements it failed.

</td>
<td width="50%">
  <img src="docs/assets/excluded.webp" alt="Three excluded offers with crossed-out prices and the reason for each" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Live browser

Supplier pages open in a real Chromium instance streamed to the app. If a site asks for a login or a captcha, you can take control and then hand the browser back to the agent, or skip the site.

</td>
<td width="50%">
  <img src="docs/assets/browser.webp" alt="Live browser panel showing a supplier page, with a button to take control" width="100%" />
</td>
</tr>
</table>

### Questions and edits

- If the spec is ambiguous, the agent asks a question and keeps searching with a default answer. The report is recalculated when you reply.
- You can edit the report in chat: ask why an offer was excluded, correct a price or repeat the search for one item. Every edit makes a new version and can be undone.

## Quick start

You need Docker with Compose and an [OpenRouter](https://openrouter.ai/) API key.

```bash
git clone https://github.com/vlsralexey/mipt-hackathon.git
cd mipt-hackathon
docker compose up --build --wait
```

Open <http://localhost:8000>, add your key under **Настройки** (Settings), and upload a spec. There are three to try in [`backend/tests/fixtures`](backend/tests/fixtures): office paper, cytokines and a 3D printer.

The default model is DeepSeek V4.1 Flash. You can pick another one in the settings. To run the app without Docker, see the [development guide](docs/development.md) (in Russian).

> [!NOTE]
> The app runs on your machine, but it sends the text of your spec and of the pages it visits to OpenRouter.

## Limitations

- Results depend on which sites respond that day. In our [saved test runs](docs/examples/README.md) from November 14, on GPT-4.1 mini, only 2 of 9 items got enough comparable prices.
- The consumer price index table ships empty because we couldn't get the full series from Rosstat. Older prices are flagged but not adjusted for inflation until you fill in [`cpi.yaml`](backend/config/cpi.yaml). Do that before the first launch: the app copies its config once and then uses the copy.
- There are no user accounts. It's a local, single-user tool.
- Check the sources before using a report in a real purchase.
