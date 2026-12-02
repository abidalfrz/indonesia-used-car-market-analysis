# Indonesia Used-Car Market Analysis

An interactive report for exploring **21,553 used-car listings in Indonesia** and benchmarking asking prices across comparable vehicles. The overall median asking price was **IDR 233 million**. The data was cleaned in **Microsoft Excel**, and the dashboard was built in **Power BI Service**.

[Open the Power BI report](https://app.powerbi.com/groups/me/reports/f57f669b-52df-4c1a-bf4e-ba4963d8e7fb/3eaa075b6a849d078b01?experience=power-bi) 

## Business context

This portfolio project uses a hypothetical scenario in which a used-car commercial team needs to understand its listing sample, establish price benchmarks, and identify offers for manual review.

| Business question | How the report answers it |
| --- | --- |
| Which brands, regions, and transmissions appear most often? | Compare listing counts and shares to understand sample coverage. |
| What is a typical asking price for a segment? | Review the median and listing count after filtering by variant, production year, and transmission. |
| How do asking prices compare across regions? | Narrow the selection to comparable vehicles, then compare regional medians. |
| Which listings warrant a closer look? | Inspect individual asking prices and vehicle details against the relevant benchmark. |

## Data preparation in Excel

| Step | What was done |
| --- | --- |
| Standardize column names and types | Use consistent names and assign numeric types to prices, production years, and derived mileage fields. Keep labels and the original mileage range as text. |
| Normalize vehicle condition | Treat `Bekas` and `Used` as the same used-vehicle category and exclude rows labeled `Baru` from the used-car analysis. |
| Validate prices and production years | Check that asking prices are numeric and positive and review production years for plausible values. |
| Remove duplicates | Check for duplicate listing rows without treating the source index as a vehicle identifier, and remove confirmed duplicates where applicable. |
| Prepare mileage | Preserve the original `KM` text, derive lower and upper bounds in kilometers, and calculate their midpoint as an estimate. For example, `85 - 90K` corresponds to an estimated midpoint of 87,500 km. |

The source CSV contains 22,679 rows, including 1,126 labeled as new vehicles. The analysis uses the cleaned Excel workbook `data_clean.xlsx`, table `Car_Used1`, which contains 21,553 used-car listings.

## Dashboard development in Power BI

The cleaned Excel table was imported into Power BI Service. The report uses **Count** of `source_index` for listing volume and **Median** of `price` for typical asking price under the active filters. The detail table displays price, production year, and source index without aggregation.

### Market Overview

KPI cards summarize listing count and median asking price. Select a brand in the treemap or brand slicer to update the view. A bar chart compares listing counts by region, and a donut chart shows the transmission mix.

![Market Overview with KPI cards, brand treemap, regional bar chart, and transmission donut chart](assets/1.png)

### Price Benchmarking

Compare median asking prices across regions. Use the variant, production year, and transmission slicers to narrow the comparison, then check the number of listings behind the selection.


![Price Benchmarking with regional median asking prices and vehicle filters](assets/2.png)

### Listing Review

Inspect individual listings by region, brand, variant, transmission, production year, mileage range, and asking price. Filter by region and sort by price to guide manual review.

![Listing Review with a region filter and a table of vehicle listing details](assets/3.png)

## Key findings

Each filtered result uses only the filter named in the table. Sample shares use 21,553 listings as the denominator. Prices follow the precision displayed in the report.

| Scope | Listings | Share of sample | Median asking price |
| --- | ---: | ---: | ---: |
| All listings | 21,553 | 100.00% | IDR 233 million |
| Toyota | 5,974 | 27.72% | IDR 231 million |
| Audi | 67 | 0.31% | IDR 235 million |
| Manual transmission | 2,685 | 12.46% | IDR 125 million |

- **Toyota provides broad coverage for initial exploration.** It accounts for 27.72% of listings, with a median asking price IDR 2 million below the overall median. Check how many listings remain after selecting a specific variant and production year.
- **Similar medians can hide differences in sample coverage.** The Toyota and Audi medians are IDR 4 million apart, but Audi has only 67 listings. The brand-level figures summarize different mixes of vehicles. Use matching vehicle characteristics for a specific price comparison.
- **Manual listings have a lower median in this sample.** Their median is IDR 108 million below the overall figure. Check comparable variants and production years before interpreting the gap as an effect of transmission.

## Limitations

- The dataset records advertised asking prices. Final transaction prices and sale outcomes are unavailable.
- Listing counts describe coverage in this dataset. Geographic and vehicle coverage varies, which limits conclusions about market share or demand in Indonesia.
- Listing dates are unavailable. Production year groups vehicles and does not indicate when they were listed.
- Vehicle condition assessments and verified vehicle IDs are unavailable. The report supports manual review of listing prices. It does not currently display P25–P75 price ranges or automated deviation flags.

## Credits

**Dataset** | Ali Abdurrahman ([`@aliabdurrahman10`](https://github.com/aliabdurrahman10)) published the dataset in [Used Car Analysis in Indonesia](https://github.com/aliabdurrahman10/Used-Car-Analysis-in-Indonesia). The source documentation attributes the listings to **Mobil123**, collected through web scraping. [Source CSV](https://github.com/aliabdurrahman10/Used-Car-Analysis-in-Indonesia/blob/main/P0M1_Ali_Abdurrahman.csv)