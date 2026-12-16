# Confidence Calibrator

A tool for the question "do I know what I know?" Built for **Syntax Hacks 2026**.

- 12 true/false questions with a 50–100% confidence slider.
- Accuracy, average confidence, bias, Brier score and a calibration plot.
- An exam tracker (predicted vs actual score) that shows a systematic gap.

**Run it:** open `index.html`. No dependencies. Data stay in the browser.

**Background:** Brier (1950); Lichtenstein, Fischhoff & Phillips (1982) on calibration; Bandura (1997) on self-efficacy.

**Limits:** 12 questions give a noisy picture, so results are for reflection, not diagnosis.

**AI disclosure:** the code was written with AI assistance (Claude) and tested with Playwright.
