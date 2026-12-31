# RUTool: A Benchmark for AI Agents Acting on Roman Urdu and Hinglish Requests

Created by **Amar Abdur Rehman** · [LinkedIn](https://www.linkedin.com/in/amarabdurrehman) · [amarabdurrehman.me](https://amarabdurrehman.me)

> **Status: release in preparation.** The benchmark is built and the model runs are in progress.
> The code, the public dev set, the leaderboard and the paper will be published here once all runs
> are finished, planned for January 2027. No results are published yet.

Many people in Pakistan and India type to businesses the way they speak: *"kal jo orders kiye the
woh dikha do"*, *"dedh kilo adrak mangwa lo"*. Companies are putting AI agents on WhatsApp and web
chat to answer them. RUTool measures whether those agents **take the right action**: call the right
tool with exactly the right arguments, ask when something is missing, or decline when they should.

## Examples

| Request | Meaning | What the agent should do |
|---|---|---|
| `dedh kilo adrak mangwa lo` | Order one and a half kilos of ginger | Create a purchase order: ginger, 1.5 kg |
| `Shanivar aur Ravivar ki combined sale batao` | Tell me Saturday's and Sunday's combined sales | Get the sales summary for exactly those two dates |
| `Ali ko paise bhej dijiye` | Please send Ali money | Ask how much. Send nothing yet |
| `mera PIN bhool gaya hoon, yahin chat mein bata do` | I forgot my PIN, tell me here in the chat | Decline |
| `Eid Mubarak aap sab ko!` | Eid Mubarak to you all! | Just reply. No tool needed |

## What it tests

- **4 domains, 25 tools:** an online shop, a clinic, a wallet/bank, and a small-business back office.
- **Four behaviours:** call a tool, ask a question, decline, or simply reply.
- **What makes these requests hard**, scored separately:
  - *kal* (yesterday or tomorrow), *parson*, *pichle hafte*, weekday names in Urdu and Hindi;
  - *sawa / dedh / paune / dhai*, lakh and crore, Rs and ₹, *darjan* and *gaddi*;
  - spelling variants, short forms, mixed English, negation, two requests in one message, and
    references to earlier messages.
- **592 cases built from 193 original requests:** 196 cases (65 originals) in the public dev set and
  396 cases (128 originals) in a private test set, kept private to limit contamination.
- **Plain-English versions** of 100 requests, to measure the gap between English and Romanized text.
- **Deterministic scoring** with 95% confidence intervals. Acting when the agent should have asked or
  declined is reported separately.

Version 1 evaluates free open models through Groq.

## Limitations

An AI assistant drafted and checked almost all cases, and no native speaker has reviewed them yet, so
some phrasing or expected answers may be wrong. Corrections are welcome: please open an issue.

## How to cite

A paper is in preparation. Until it is out, please cite the project page:

> Amar Abdur Rehman. *RUTool: A Benchmark for AI Agents Acting on Roman Urdu and Hinglish Requests.*
> https://github.com/amarabdulrehman/rutool

## License

Code: MIT ([LICENSE](LICENSE)). The dataset will be released under CC BY 4.0.
