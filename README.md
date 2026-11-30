# Malaysian Staple Food Prices: Where Are the Gaps?

## Business question
Where are the biggest price gaps for everyday staple items across premise types and states in Malaysia, and which items are the most volatile month to month?

## Key findings
**Price gaps by premise type.**
Across the 17 basket items sold in all five premise types (Jan-Jun 2026), hypermarkets were the cheapest, averaging 7.8% below the typical premise price, and wet markets (Pasar Basah) the most expensive, averaging 7.2% above it. The order stayed the same when onions or cooking oil were excluded, although the hypermarket-to-wet-market gap ranged from 7.6 to 19.3 points depending on which items were included. The data covers six months and only these basket items, and it compares premise types rather than measuring inflation.

**Price gaps by state.**
Measured against the national median price for each item, Sabah (+13.9%) and Sarawak (+10.1%) show the largest average gaps, every other state falls between -3.7% and +2.6%. The typical item is much closer to the national price (median gap +2.0% in Sabah, +1.6% in Sarawak): in supermarkets, the premium comes mainly from a few items — onions, standard chicken and eggs — and Sabah and Sarawak stay on top when only supermarkets are compared (+18.7% and +14.1%). Labuan, Perlis and Putrajaya have the fewest premises (15, 38 and 28), so their figures are less reliable, and the data cannot show why prices differ.

**Month-to-month movement.**
Egg prices. Between January and May 2026, median egg prices fell for all three grades: Grade A by 12% (RM13.99 to RM12.25), Grade B by 21% (RM13.50 to RM10.60) and Grade C by 26% (RM12.90 to RM9.60), with the lowest points in April and May. Eggs were not on the official Eid al-Fitr maximum-price list (KPDN, SHMMP, 27 items, 14-28 March), and the largest drops came after it ended, so the scheme does not explain the fall. An Utusan report of an egg supply surplus in early 2026 
(Harga telur ayam jatuh lebihan bekalan di pasaran, 14 Apr 2026) fits the pattern, but this data cannot test it.

Items whose prices barely moved. Onions and garlic were on the scheme list, but excluding 14-28 March changed only 2 of 20 premise-type medians, both slightly, so the scheme does not drive the results. Chicken wing and Sauh flour had the same national median in all six months (RM15.90 and RM3.20) although neither was price-controlled in Peninsular Malaysia (wing only in Sabah, Sarawak and Labuan; flour not listed); the reason is unknown.

Regulated items and shop-to-shop spread. Bottled cooking oil sits at or near the government’s maximum retail prices (RM13.30 for 2 kg, RM30.90 for 5 kg), so it shows almost no variation by design. For wing and flour, shops differ widely even though the median is stable: the middle 80% of shops charge RM13.59-17.90 for wing and RM2.90-3.80 for flour, a spread of about 27-28% of the median.

## Method
Short version of what I did and why. Details: `docs/data_issues.md` (issues log), `notebooks/01_explore.ipynb` (exploration), `sql/` (numbered scripts).

1. Data quality checks and cleaning decisions.

- Item codes missing from the lookup: checked each price row’s item code against the item table; 154,441 rows (1.52%) had no match, steadily 1.3-1.7% in every month. Decided to exclude them from item-level analysis and report the share, and not to enforce a foreign key on item_code in the database.
- Missing days and uneven reporting: checked all 181 days; 14 were missing (9 match public holidays, 1 probably an extra Raya holiday, 4 unexplained). In January, daily row counts jumped from about 38,000 on a typical day to 190,000-215,000 on some days (cause unconfirmed, possibly bulk uploads). Decided not to fill the gaps or compare totals, and to take each premise’s median price first, so busy and missing days wouldn’t skew the results.
- Extreme prices: compared each price with its item’s median; across all items, 1,856 rows were extreme (207 above 5x the median, 1,649 below 0.2x). In the 21-item basket, 159 rows (0.012%) were flagged and excluded, since they are probably data-entry errors or extreme discounts that I can’t tell apart.
- Premise types: checked which shop types report prices; five retail types carry the data (supermarkets alone are 53.7% of rows), wholesale (Borong) had 207 rows and restaurant-type premises reported none. Decided to analyse the five retail types and give each premise equal weight within its type.

2. Exploratory analysis (notebooks/01_explore.ipynb)

- First look (January): 1,976,483 rows, no nulls and no duplicate premise-item-days. The lookup tables held 797 items and 3,929 premises, each including a -1 placeholder row.
- What it showed and what it led to: 31,242 rows (1.58%) in January had item codes missing from the item table (154,441, or 1.52%, over six months), so I excluded them from item-level analysis. 14 of 181 days were missing, so I filled no gaps. Daily row counts jumped from about 38,000 to 190,000-215,000 on some January days, so I take each premise's median first. Extreme prices relative to each item's median led to the 0.2x-5x rule. A trailing space in one premise-type label ("Pasar Basah ") was stripped and merged, and only five retail types reported at scale, so I limited the analysis to them.
- Basket: I chose seven staple categories (rice, cooking oil, eggs, chicken, onions, flour, meat), built a coverage table (months present, reporting premises and row volume per item), and kept items present in all six months with at least 500 premises, up to four per category. Meat gave no qualifying item, leaving 21 items, saved to docs/basket_items.csv.

3. Data model.

- Tables: prices holds one price per premise, item and day (Jan-Jun 2026); dim_item holds item name, unit, group and category; dim_premise holds premise name, address, type, state and district; basket_items lists the 21 items chosen by the basket rule.
- Keys: prices has a primary key on (date, premise, item), so no premise-item-day can appear twice. premise_code has a foreign key to dim_premise; item_code deliberately has none, because 154,441 rows (1.52%) use item codes missing from dim_item and a foreign key would have rejected them. I kept them and excluded them at analysis time instead.
- Views: the raw prices table is never edited; exclusions (unmatched items, outliers, wholesale) are applied in views, so every decision is visible in SQL and reversible. Materialized views store their results, so heavy steps over 10 million rows are fast to read, but they must be refreshed if the source data changes.
- Gap measure: For each item, I take every premise’s median price, so a premise counts once however often it reports. I then take the median of those across premises of one type (the “type price”) and across all premises (the “overall price”). The gap is (type price − overall price) ÷ overall price × 100, averaged over the 17 like-for-like items. For example, small Indian onions had a hypermarket type price of RM2.79 against an overall price of RM4.00, a gap of −30.3%; averaged across the 17 items, hypermarkets come out 7.8% below the typical premise price. Medians are used so that extreme prices don’t pull the result.

## Dashboard
Power BI report: `powerbi/staple_prices.pbix` (three pages, each with a caption).

![Price gap by premise type](docs/dashboard_shop_types.png)
![Price gap by state](docs/dashboard_states.png)
![Egg prices by month](docs/dashboard_eggs.png)

## Data
PriceCatcher dataset, published on OpenDOSM (open.dosm.gov.my) under CC BY 4.0.
Note: this data is collected for price surveillance, so this project does not make inflation claims.

## Staple basket (selection rule)
Categories were chosen before looking at prices: rice, cooking oil, eggs,
chicken, onions, flour and meat. An item enters the basket if it:
1. has prices in all six months (Jan-Jun 2026);
2. is reported by at least 500 distinct premises (about a quarter of the
   roughly 2,130 premises that report);
3. ranks in the top 4 of its category by number of reporting premises.

Prices are only compared within the same item, because pack sizes differ.
The final list is in docs/basket_items.csv.

Limitations
- The 500-premise threshold and the cap of 4 per category were set after
  inspecting coverage.
- Meat is excluded: no meat item reaches 500 premises.
- Rice coverage is limited to imported brands.
- Only 30-egg trays qualify for eggs.

## Tools
PostgreSQL, Python (pandas), Power BI

## Limitations

Coverage: the analysis uses 21 basket items (rice, cooking oil, eggs, chicken, onions and flour) in five retail premise types. Only 339 of the 796 items in the lookup have any price in this period, and restaurants and wholesale (Borong) are not covered.
Time: six months (Jan-Jun 2026). 14 of 181 days are missing: 9 match public holidays, 1 (20 March) was probably an additional Raya holiday, and 4 are unexplained.
Data quality: 154,441 rows (1.52%) have item codes that don’t appear in the item lookup and are excluded from item-level analysis. 159 basket rows (0.012%) were flagged as extreme prices (below 0.2× or above 5× the item median) and excluded.
Choices made after looking at the data: the 500-premise threshold for the basket, the cap of four items per category, the 10-premise minimum per group and the outlier rule. Different thresholds could change the numbers.
Interpretation: gaps are measured against the median premise price for each item. They are not shop margins, and the data is for price surveillance, so this is not an inflation measure. It also cannot explain why prices differ, such as the egg fall or the Sabah and Sarawak premium.

## How to reproduce
1. Install PostgreSQL and create a database named `malaysia_staple_prices`.
2. Run `notebooks/01_explore.ipynb`: it downloads the PriceCatcher files (Jan-Jun 2026) into `data/raw` and builds `docs/basket_items.csv`.
3. Run `sql/01_schema.sql` in pgAdmin to create the tables.
4. Run `notebooks/02_load_postgres.ipynb`. Edit the port in its first cell if yours differs; it asks for your PostgreSQL password when you run it.
5. Run `sql/02_constraints.sql` to `sql/09_dashboard_view.sql`, in numeric order (09 builds the views used by the Power BI report).

## Status
- [x] Load and clean data
- [x] SQL analysis
- [x] Power BI dashboard
- [ ] Findings and recommendations

## Sources
- PriceCatcher, OpenDOSM (CC BY 4.0): https://open.dosm.gov.my/data-catalogue/pricecatcher
- KPDN, Eid al-Fitr 2026 maximum-price scheme list: (https://www.kpdn.gov.my/images/2025/pengumuman/SENARAI-BARANGAN-SHMMP-HARI-RAYA-PUASA-2026.pdf)
- Utusan Malaysia, "Harga telur ayam jatuh lebihan bekalan di pasaran", 14 Apr 2026: (https://www.utusan.com.my/berita/2026/04/harga-telur-ayam-jatuh-lebihan-bekalan-di-pasaran/)
- Astro Awani, Eid al-Fitr 2026 scheme ceilings: (https://www.astroawani.com/berita-malaysia/shmmp-aidilfitri-2026-27-barangan-disenaraikan-kacang-dal-tambahan-baharu)
- ZS Commerce, Grade A egg price chart (average price per 30 eggs): (https://zscommerce.my/harga/telur-ayam-gred-a, average price per 30 eggs)