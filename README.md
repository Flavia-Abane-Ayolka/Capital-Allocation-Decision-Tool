# Capital Allocation Decision Tool

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25540427.svg)](https://doi.org/10.5281/zenodo.25540427)

A free, plain-language tool that helps small businesses compare investments before they commit cash. Enter what each option costs and what you expect it to bring in. The tool estimates the value created, the return, and the payback period, then lines your options up side by side. No finance background is needed.

**Use it online:** https://flavia-abane-ayolka.github.io/Capital-Allocation-Decision-Tool/

**Use it offline:** download [`Capital_Allocation_Toolkit.xlsx`](Capital_Allocation_Toolkit.xlsx)

Developed by Flavia Abane Ayolka, MBA, CA ([ORCID 0009-0002-0001-7550](https://orcid.org/0009-0002-0001-7550)).

## Who it is for

Businesses that do not have a finance team but still need a disciplined way to weigh a decision, such as buying equipment, hiring, adding software, or opening a second location.

## What is here

| File | What it is |
|---|---|
| `index.html` | The online tool. It is one page that runs in your browser. |
| `Capital_Allocation_Toolkit.xlsx` | The Excel version, with a scorecard, worked examples and a post-investment check-in. |
| `CITATION.cff` | How to cite the tool. |
| `LICENSE` | Terms of use (MIT). |

## How to use the online tool

1. Add each option and enter its upfront cost.
2. Enter the extra cash you expect each year, or build it up from sales, costs, savings and growth.
3. Set your required return. It starts at 10%.
4. Answer five readiness questions for each option.
5. Compare the options. Those that pass all five questions and meet your required return are ranked by value created.

## How the numbers are calculated

| Measure | Method |
|---|---|
| Value created (NPV) | Five years of expected cash, each discounted at your required return, minus the upfront cost |
| Return on capital | Average yearly cash divided by the upfront cost |
| Payback | Upfront cost divided by average yearly cash |

**Example.** An option costs $15,000 and brings in $8,700 a year. At a 10% required return, it creates about $17,980 in value, returns 58% a year, and pays back in about 1.7 years.

The two versions rank options differently:

- **Online tool:** ranks ready options by value created.
- **Excel version:** asks six readiness questions, then ranks ready options by a weighted score. The default weights are financial 40%, execution 20%, readiness 15%, operational need 15% and strategic fit 10%. You can change them.

## Limits

- Results depend on the estimates you enter. The tool does not check whether they are realistic.
- The projection covers five years and leaves out taxes, financing costs and any resale value.
- Return on capital and payback use simple averages and ignore the timing of cash.
- All examples are fictional.

This tool is for education and decision support. It is not investment, accounting, tax, legal or other professional advice.

## Privacy

The figures you type are saved only in your own browser. The page uses GoatCounter to count visits and loads fonts from Google. The optional feedback form is a Google Form.

## Feedback

Tell us what worked and what did not through the [feedback form](https://docs.google.com/forms/d/e/1FAIpQLSdXpyfPu41JumHB-tTgnjGCfbjGIhim-3o6NdVM0lRvaFr-dA/viewform).

## Cite

Ayolka, F. A. (2026). *Capital Allocation Decision Tool* (Version 1.1.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25540427

To cite the tool in general, whatever the version, use https://doi.org/10.5281/zenodo.25540426.

## License

[MIT](LICENSE). You may use, change and share the tool, including commercially, as long as you keep the copyright notice.
