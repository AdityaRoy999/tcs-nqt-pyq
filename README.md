# tcs-nqt-pyq

A clean, Apple-style viewer for **TCS NQT previous year question papers** — 10 full papers,
each in its own folder, plus a data-driven **"Most Repeated Questions"** analysis built by
scanning the text of every paper.

## ✨ Features

- 📄 **Built-in PDF viewer** for all 10 papers with an overlay sidebar
- 🌗 **Light / dark mode** that remembers your choice and follows your system by default
- ⭐ **Most Repeated Questions** — topics ranked by how many of the 10 papers they appear in,
  each with a real sample question (coding + aptitude + reasoning)
- 🔍 **Fullscreen** reading and open-in-new-tab
- ⚡ Zero dependencies — a single static `index.html`

## 🚀 Live site

Deployed automatically to **GitHub Pages** on every push to `main`
(see the workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)).

> https://adityaroy999.github.io/tcs-nqt-pyq/

## 📁 Structure

```
.
├── index.html              # the whole app (viewer + insights)
├── TCS NQT Paper 1/        # each paper in its own folder
│   └── TCS-NQT-Paper-1.pdf
├── ...
└── TCS NQT Paper 10/
    └── TCS-NQT-Paper-10.pdf
```

## 🖥️ Run locally

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## 📊 About the "Most Repeated Questions" analysis

The text of all 10 PDFs was extracted and scanned for topic keywords. Topics are ranked by
their **coverage** — the number of the 10 papers they appear in — so the highest-ranked
items are the safest to revise. These are trend indicators, not an official exam blueprint.

## ⚠️ Disclaimer

Question papers are collected for **educational / practice purposes** only. All rights to the
original content belong to their respective owners.
