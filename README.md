# Solo Ops Tools

Free, client-side **2026 U.S. solo business & freelancer tax and entity calculators** built with plain HTML, CSS, and vanilla JavaScript. No sign-up, no tracking, and all calculations run locally in your browser.

## Included Calculators

- **2026 1099 Self-Employment Tax Estimator** (`1099-tax-estimator.html`) — Estimates federal SE tax, income tax brackets, and QBI deduction for solo contractors.
- **2026 Quarterly Estimated Tax Calculator** (`quarterly-tax-calculator.html`, `assets/quarterly-tax.js`) — Computes Form 1040-ES quarterly safe-harbor payments and IRS due dates.
- **LLC Formation & Annual Cost Comparison** (`llc-cost-compare.html`) — Compares filing fees, annual report fees, and franchise taxes across U.S. states.
- **S-Corp vs. LLC Tax Savings Calculator** (`scorp-vs-llc.html`, `assets/scorp-compare.js`) — Models reasonable salary, payroll tax savings, and compliance overhead to find the break-even net profit.

## Run Locally

```bash
git clone https://github.com/nydds/solo-ops-tools.git
cd solo-ops-tools
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser.

## Sources & Methodology

All 2026 tax thresholds, IRS publication references, and state fee schedules are documented in [`SOURCES.md`](SOURCES.md).

## Acknowledgments

- Development & code-review tooling powered by **[howtofix.si](https://howtofix.si)**

## License

[MIT](LICENSE)
