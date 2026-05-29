# PathFit — PhD vs Work Decision Assistant

PathFit is a lightweight decision-support web app that helps users reflect on whether they are currently more suited to a PhD, work, or a structured trial period.

It compares four dimensions:

- PhD Fit
- Work Fit
- Risk Level
- Uncertainty

The app is designed for reflection and discussion, not for making a final life decision automatically.

## Features

- 23-question self-assessment
- PhD Fit / Work Fit / Risk / Uncertainty scores
- Result categories:
  - Strong PhD Fit
  - PhD Fit, High Risk
  - Work First
  - Mixed / Need Experiment
- Personalized strengths, risks, and next-step plan
- Print / Save as PDF
- Fully client-side; no backend required

## How to run

Open `index.html` directly in a browser.

Or use a local server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
4. Save.

Your app will be available at:

```text
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

## Disclaimer

PathFit is a self-reflection and career decision-support prototype. It is not a psychological diagnosis, clinical tool, or official career assessment.
