# Contributing

Thanks for helping keep this explainer current. Direct-to-cell changes month to month, so status updates are especially welcome.

## Good contributions
- A newer or corrected figure, with a link to the original source and its publication date
- A display problem on a specific browser, phone or embed
- A clearer explanation, or a new market launch or partnership with a primary source

## How
1. Open an issue first for anything larger than a typo, so we can agree on the approach.
2. Fork, then edit `data/*.csv` (numbers) or `index.html` (text and layout).
3. Run `python3 scripts/build.py` and open `index.html` to check desktop and phone widths.
4. Open a pull request using the template.

## Rules for numbers
- Every figure needs a primary or reputable secondary source and a date.
- Don't mix measurement methods in one comparison (for example wholesale and retail revenue, or Ookla and operator-reported users).
- Say what a figure does **not** show; caveats belong in the Method section.

By contributing you agree your code is released under MIT and your text under CC BY 4.0.
