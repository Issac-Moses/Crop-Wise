<div align="center">

<img src="logo.png" width="220" alt="CropWise">

# CropWise — Precision Agriculture

**Soil parameters in, ranked crop recommendations out — powered by Google Gemini.**

</div>

![CropWise](docs/screenshot.png)

## Overview

CropWise reads seven soil and climate measurements — nitrogen, phosphorus,
potassium, pH, moisture, soil type, temperature and rainfall — and asks Gemini to
recommend the crops that will actually thrive in those conditions, with a
suitability ranking and the reasoning behind each pick.

Built as a single-page app with no framework and no build step. The interface uses
a dark "sakura" anime aesthetic: falling petals, a serif display face, and a
brutalist form grid.

![Parameter input](docs/screenshot-form.png)

## Features

- **Seven-parameter soil profile** — N, P, K, pH, moisture, soil type, plus
  temperature and rainfall.
- **Gemini-powered recommendations** — ranked crops with suitability scores and
  a short agronomic rationale.
- **Input validation** — each field is range-checked (e.g. pH 3.5–9.5) before the
  request is sent.
- **Animated UI** — canvas petal fall, scroll reveals, no runtime dependencies.

## Tech Stack

| Layer | Choice |
| --- | --- |
| Markup | HTML5 |
| Styling | Hand-written CSS3 |
| Logic | Vanilla JavaScript (ES6+) |
| AI | Google Gemini (`gemini-1.5-flash`) |

## Getting Started

```bash
git clone https://github.com/Issac-Moses/Crop-Wise.git
cd Crop-Wise
python -m http.server 8124
```

Open <http://127.0.0.1:8124>.

### API Key

CropWise calls Gemini directly from the browser, so it needs your own key. Get one
free at [Google AI Studio](https://aistudio.google.com/app/apikey), then set it in
`app.js`:

```js
// app.js, near the top
const API_KEY = 'your-gemini-api-key';
```

Without a key the interface loads and validates normally, but the analysis call
will fail.

> Because the key is used client-side, it is visible to anyone using the page.
> Restrict the key to this site in Google Cloud Console, and never commit a real
> production key.

## Project Structure

```
Crop-Wise/
├── index.html       # Hero, parameter form, results panel
├── styles.css       # Sakura / ronin theme, petal animation
├── app.js           # Validation, Gemini call, result rendering
├── logo.png
└── docs/            # Screenshots
```

## License

MIT © Issac Moses D
