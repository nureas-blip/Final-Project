# Final Project

[![Notebook check](https://github.com/nureas-blip/Final-Project/actions/workflows/main.yml/badge.svg)](https://github.com/nureas-blip/Final-Project/actions/workflows/main.yml)

## Team Members

🦸 Channureas Tan

**Web page:** https://github.com/nureas-blip/Final-Project.git

## Question

How much of rich countries' CO₂ is emitted abroad, in the goods they import, and can the data behind that be trusted?

## Findings

- In 2024, consumption-based emissions were higher than production-based ones by 11% for the US, 19% for Japan, 32% for Germany, 53% for France and 56% for the UK. China produced 1,508 million tonnes more than it consumed.
- The US went from a small net exporter of emissions in 1990 to importing 535 million tonnes in 2024.
- Against EXIOBASE 3 (2022, 44 countries), OWID's production-based numbers agree within about 4% for the typical country, but the US differs by 25% and EXIOBASE has a clear error for Estonia.

## Data

- [Our World in Data CO₂ dataset](https://github.com/owid/co2-data)
- [EXIOBASE 3 environmental extensions, 2022](https://source.coop/youssef-harby/exiobase-3), streamed with ibis and DuckDB

## Running it

Open `notebook.ipynb` and run all cells. Packages are in `requirements.txt`. The notebook reads both datasets from the web, so it needs an internet connection; it also writes the two figures used on the web page into `web/`.

## AI use

I suggested the project idea and structure, wrote most of the code cells, and drafted the markdown write-ups, and Claude corrected it by comparing the data and wordings. I also suggested the checks for placeholder zeros, the US stressors and the Estonia sectors and Claude wrote the checks code.