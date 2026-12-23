# JEE College Predictor

A single-page rank ladder for JoSAA / CSAB 2026. Enter a JEE Main CRL rank and see how it compares with the closing ranks on file for CSE/AIML, IT, ECE and EE.

## Features

- Rank ladder showing the institutes closest to your rank
- Results marked **Clears now**, **Live chance** or **Long shot**
- Home State / Other State filtering for West Bengal, Tamil Nadu, Karnataka, Telangana or other states
- Works on phones, with no build step or dependencies

## Run it

Open `index.html` in any browser.

To host it on GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.

## How results are labelled

| Label | Meaning |
|---|---|
| Clears now | Your rank is within the closing rank |
| Live chance | Your rank is up to 25% past the closing rank |
| Long shot | Your rank is more than 25% past the closing rank |

The 25% band is a rough allowance for movement in later rounds, not a guarantee.

## Data and limits

- Figures are Open category, Gender-Neutral seats.
- They come from JoSAA 2026 Round 1, with 2025 Round 3 used as a reference where marked. They are not final-round cutoffs.
- The numbers have not been independently verified.
- Coverage is incomplete: IT and ECE have very few entries, EE has none, and IITs are excluded.
- IIEST Shibpur has only its Other State figure, so it is hidden for West Bengal.

Always confirm cutoffs on [josaa.nic.in](https://josaa.nic.in) or [csab.nic.in](https://csab.nic.in) before making any choice.

## Updating the data

Edit the `DATA` list in `index.html`. Each entry looks like this:

```js
{inst:"NIT Durgapur", type:"NIT", branch:"cse", program:"Computer Science Engg.", quota:"OS", open:6910, close:10642, src:"2026 · Round 1"},
```

`branch` is `cse`, `it`, `ece` or `ee`. `quota` is `OS`, `HS` or `AI` (All India).

If you add HS or OS rows for a new institute, also add its state to `INST_STATE`, and add the state to the home state dropdown if it isn't listed.
