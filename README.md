# Developer QA Studio

[![License: MIT](https://img.shields.io/badge/license-MIT-12654c.svg)](https://github.com/vova12345678910/vova12345678910/blob/main/LICENSE)

We build small release checks for five decisions teams make before shipping. Start with one input or comparison in GitHub Actions. Use the paid offline edition when you need batch checks or a report to share.

| Before you ship | Free diagnostic | Paid edition |
| --- | --- | --- |
| A game translation | [Compare keys and placeholders in two JSON catalogs](https://github.com/vova12345678910/locale-proof-game-string-check) | [Locale Proof Studio · $39](https://app.lava.top/products/07777724-8cd8-4059-9c74-f0b96ce79dcd) scans a locale directory and writes JSON and JUnit reports. |
| A Shopify URL migration | [Check one redirect CSV for conflicts and self-loops](https://github.com/vova12345678910/redirect-ledger-shopify-csv-preflight) | [Redirect Ledger Agency · $49](https://app.lava.top/products/3782ce7b-e88d-4e7e-b760-9c5189ac2c99) traces chains and cycles and checks coverage against historical URLs. |
| A prompt or model change | [Compare mean scores on matched evaluation cases](https://github.com/vova12345678910/paired-eval-ledger) | [Paired Eval Ledger Studio · $29](https://app.lava.top/products/34a253a7-e8b2-4b4d-b0fa-f1638fa376d7) applies cohort limits and compares measured cost and latency. |
| An asynchronous AI batch | [Validate request IDs and envelopes in a JSONL file](https://github.com/vova12345678910/batch-return-check) | [Batch Return Ledger · $39](https://app.lava.top/products/ba0be869-d50e-4cc5-a21f-a187ae6cd60f) reconciles downloaded output and error files and reports missing IDs. |
| A Shopify product CSV overwrite | [Check a product CSV before import](https://github.com/vova12345678910/variant-shift-shopify-csv) · [Try the comparison](https://developer-release-checks.peakedart9.chatgpt.site/variant-shift/) | [Variant Shift Agency · $49](https://app.lava.top/products/adc61fed-a162-4a59-b43f-2902aa189191) compares two catalog exports and writes HTML and JSON findings. |

Try a broken input, fix it and rerun the check in your browser. [Game string examples](https://locale-proof-game-localization.peakedart9.chatgpt.site/) · [Redirect example](https://developer-release-checks.peakedart9.chatgpt.site/#redirect) · [Evaluation example](https://developer-release-checks.peakedart9.chatgpt.site/#eval) · [Batch results example](https://developer-release-checks.peakedart9.chatgpt.site/batch-return/)

## Sample reports

These fixtures show what each tool reports before you run it on your own files.

- Game localization · See the missing pause label and mismatched score placeholder in the [JSON findings](https://locale-proof-game-localization.peakedart9.chatgpt.site/sample-report.json) or [JUnit XML](https://locale-proof-game-localization.peakedart9.chatgpt.site/sample-junit.xml).
- [Redirect chains and cycles](https://developer-release-checks.peakedart9.chatgpt.site/samples/redirect-example.html)
- [Paired evaluation results](https://developer-release-checks.peakedart9.chatgpt.site/samples/eval-example.html)
- [Batch request reconciliation](https://developer-release-checks.peakedart9.chatgpt.site/samples/batch-example.html)
- [Shopify variant changes](https://developer-release-checks.peakedart9.chatgpt.site/samples/variant-example.html)
