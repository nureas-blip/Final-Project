# Final project proposal

## Where do rich countries' emissions really happen?

Countries typically report CO₂ emissions within their own borders. But many of the items people in rich countries buy are created elsewhere, so the emissions from creating them are attributed to the country that made them, not the country that uses them. In Module 1 I discovered that the UK’s consumption-based emissions were roughly 60% greater than its production-based emissions. This project examines how frequent that is: which nations “outsource” the most emissions through trade, which countries take them on, and if it has grown or diminished since 1990. It matters because climate objectives are based on production-based totals, so a country can appear to be decreasing emissions while some of them merely shift abroad.

**Team:** Channureas Tan, working alone.

## Data

- Our World in Data CO₂ data (production-based `co2` and consumption-based `consumption_co2`, by country and year, 1990 onward): <https://raw.githubusercontent.com/owid/co2-data/master/owid-co2-data.csv>
- EXIOBASE 3 environmental extensions for 2022, cloud-optimized Parquet on source.coop: <https://data.source.coop/youssef-harby/exiobase-3/4588235/parquet/year=2022/format=ixi/matrix=F_satellite/data.parquet>

## Analysis tasks

1. **Trade-adjusted emissions over time.** Using the OWID data, compute each country's net emissions in trade (consumption minus production) from 1990 on. Find the biggest net importers and exporters of emissions, and whether the gap has grown or shrunk for each since 1990.
2. **Production-based emissions at scale.** Use ibis on DuckDB to stream the EXIOBASE extensions table and compute fossil and industrial CO₂ by region for 2022, choosing the stressors the same way as in Module 1, and measure the memory and time it takes.
3. **Reconciliation.** Compare the EXIOBASE totals from task 2 with OWID's production-based figures for 2022 for every region the two share, quantify the gaps, and explain the largest ones.

## Optional elements

- **A. Tabular data at scale:** ibis on DuckDB over the EXIOBASE Parquet, with memory and time measured.
- **F. Verification against an independent source:** reconciling OWID with EXIOBASE in task 3.
- **G. Web page:** a short write-up of the question, main figures and conclusion, published from `web/` to GitHub Pages.

## Presentation

A notebook with the full analysis, and a web page summarizing the results for a reader outside the class, linked from the README.