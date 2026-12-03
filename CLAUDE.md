# CLAUDE.md

@LESSONS.md

## About this project
- This is a course research project.
- The data is CPS ASEC from IPUMS.
- The analysis lives in a Python notebook (.ipynb).
- The notebook runs in Google Colab.
- `presentation_extras.ipynb` holds extra tables for the presentation. It copies the setup, label, trim cutoff, `wmean`, `wquantile` and `gap_by` cells from `analysis.ipynb`, so `kept_ft` is the same. Do not change `analysis.ipynb` for it, and keep the copied cells in step if the originals change.

## Project
- Question: How much has the gender wage gap closed in the US since 1976, and for whom?
- Data file: `jobs_assignment_data_20261104.csv`, in the root of My Drive. In Colab the path is `/content/drive/My Drive/jobs_assignment_data_20261104.csv`. The file is about 1.6 GB, so read only the columns we need.
- Data content: CPS ASEC 1976-2025 from IPUMS. Ages 16-64, worked last year, positive wages. Weight: `asecwt`. The `year` column is the income year (the year the wages were earned). Self-employed people were removed on purpose (their income has other sources and can be negative), so the file has wage and salary workers only.
- Main sample: full-time workers. Full-time means 35 or more hours a week (the IPUMS definition). The flag is `fulltime`. The flag has no weeks rule.
- Hourly wage: in 2025 dollars. The `_real` wage columns are already in 2025 dollars. Trim the bottom 1% and top 1% within each year, with men and women together (one cutoff per year, not one per sex). The cutoffs come from all workers in that year (full-time and not), weighted with `asecwt`. Use the same cutoffs in every table, including the full-time sample.
- Gap: women's hourly wage as a % of men's. Also report men minus women in dollars.
- Report both the median and the mean wage, weighted with `asecwt`.

### Planned tables
All tables are by year. Tables 3 to 10 also show the unweighted number of women and men (n) behind each gap, so thin cells are easy to spot.
1. Hourly wage of full-time workers by sex, with the gap. The mean is the main measure (men minus women in dollars, women as % of men). The median and its gap are shown for reference. The unweighted n of men and women is printed under the table.
2. Gap for full-time, part-time and all workers. Women as % of men (weighted means) for each group, full-time minus part-time in percentage points, and the share of women and of men who work part-time. Part-time means `fulltime == 0` inside `kept`. The unweighted n of men and women in each group and year is printed under the table, with the smallest count in any cell.
3. Women's hourly wage as % of men's by age group.
4. Women's hourly wage as % of men's by education.
5. Women's hourly wage as % of men's by race and ethnicity.
6. Women's hourly wage as % of men's by marital status.
7. Women's hourly wage as % of men's by number of children.
8. Women's hourly wage as % of men's by occupation.
9. Women's hourly wage as % of men's by class of worker.
10. Women's hourly wage as % of men's by metro and non-metro area.

Tables 3 to 10 are built with the notebook function `gap_by(group_col, order)`. It uses `kept_ft` (full-time workers inside the trim cutoffs), computes women's weighted mean hourly wage as % of men's for each year and group, and leaves out rows with a missing group value. It returns two tables: the gap (years down the rows, groups across, in the order given) and the unweighted number of men and women in each year and group. Under each table, print the counts, the smallest count in any cell, and how many rows were left out. Table 3 (age group) uses `agegrp_label` in the order 16-24, 25-34, 35-44, 45-54, 55-64, and has a last column, All full-time workers, which is the full-time mean gap from Table 1. Table 8 (occupation) uses `occ6_label` in the order Managers and professionals, Technical, sales and admin, Service, Farming, forestry and fishing, Craft and repair, Operators and laborers, and has a last column, All full-time workers, which is the full-time mean gap from Table 1 (it includes the rows with missing occupation, which the six groups leave out). Under it, print the unweighted counts, the smallest count in any cell, and how many rows were left out for missing occupation. Some groups may have few women or few men in some years. Table 9 (class of worker) uses `classwkr3_label` in the order Private, Government, and has a last column, All full-time workers, which is the full-time mean gap from Table 1. The self-employed are not in the file, so there are only two groups. Under it, print the unweighted counts, the smallest count in any cell, and how many rows were left out for a missing group. Table 10 (metro and non-metro) uses `metro_label` in the order Metro, Non-metro, and has a last column, All full-time workers, which is the full-time mean gap from Table 1 (it includes the rows with no metro value, which the two groups leave out). The row index is labeled "Income year". Under the table, print the line "All full-time workers includes those with no metro value, which are left out of Metro and Non-metro." and the source line "Source: CPS ASEC 1977-2026 via IPUMS (income years 1976-2025), full-time workers ages 16-64, weighted with asecwt.", then the unweighted counts, the smallest count in any cell, how many full-time rows have no metro value, and the share with no metro value in 1977-1985 and in 1986-2025. The text above it says rows with no metro value are left out (of all rows in the file: 0.0% in 1976, 12.4% to 17.1% in 1977-1985, 1.6% to 1.9% in 1986-1995, 0.3% to 1.1% in 1996-2025) and that metro areas were redrawn over time, so part of a change may come from which places count as metro and not from pay.
Table 4 (education) uses `educ4_label` in the order Less than HS, High school, Some college, Bachelor's+, built in the notebook from `educ5` with codes 1 and 2 (None/preschool and Less than HS) put together as Less than HS. It has a last column, All full-time workers, which is the full-time mean gap from Table 1. The title is "Table 4. Women's hourly wage as % of men's by education, US full-time workers, income years 1976-2025". Under it, print the unweighted counts and, for each education group, the smallest count of women and of men across all years (with the year). Some groups may be thin in some years.
Table 5 (race and ethnicity) uses `raceeth_label` in the order White, Black, Hispanic, Other, and has a last column, All full-time workers, which is the full-time mean gap from Table 1. Rows with missing race are left out of the four groups but are in All full-time workers, so the two can differ slightly. Under it, print the unweighted counts, the smallest count in any cell, and how many rows were left out for missing race.
Table 6 (marital status) uses `marst3_label` in the order Married, Previously married, Never married, and has a last column, All full-time workers, which is the full-time mean gap from Table 1. Under it, print the unweighted counts, the smallest count in any cell, and how many rows were left out for a missing group.
Table 7 (number of children) uses `nchild_cat_label` in the order 0, 1, 2, 3+, and has a last column, All full-time workers, which is the full-time mean gap from Table 1. Each cell compares women with men who have the same number of children (for example, mothers of one child with fathers of one child). CPS counts only children living in the household, so parents whose children live elsewhere are counted as having 0 children; the text above the table says so. The title is "Table 7. Women's hourly wage as % of men's with the same number of children, US full-time workers, income years 1976-2025". Under it, print the unweighted counts, the smallest count in any cell, and how many rows were left out for a missing group.

Figure 3 (right after Table 3): one line chart of Table 3 as printed (1 decimal), laid out and styled like Figure 4 (single panel): the five age groups from light to dark blue, youngest lightest (`#84b9f3`, `#519ced`, `#2370cd`, `#1757ac`, `#0e3d7e`), all solid and 2 wide, and All full-time workers (gray `#8c8c88`, dashed, 2.5 wide). The legend is titled "Age group". The title is "Figure 3. Women's hourly wage as % of men's by age group, US full-time workers, income years 1976-2025", split onto two lines. It is saved to My Drive as `fig3_gap_by_age.png`. A "Write-up (50-100 words)" cell follows it.

Table 4b (right after Table 4): women's weighted mean hourly wage as % of men's for each education group (Less than HS, High school, Some college, Bachelor's+) and All full-time workers last, pooled for 1976-1980 and 2021-2025 like Table 8b (`kept_ft`, same cutoffs, `asecwt`), with a "Change (pp)" column (2021-2025 minus 1976-1980). Rows stay in education order, not sorted. The title is "Table 4b. Women's hourly wage as % of men's by education, US full-time workers, income years 1976-1980 and 2021-2025". Under it, print the unweighted counts of men and women in each cell, the smallest count, and how many rows were left out for missing education. Table 4 stays as it is.

Figure 4 (right after Table 4b): a single-panel dot plot of Table 4b as printed (1 decimal), in the same style as the left panel of Figure 8: one row per education group in the table's order from the top, All full-time workers last in bold on a light gray band; gray dot 1976-1980, near-black dot 2021-2025, light gray line between; change labels at the right end of each line; x-axis 50 to 100 (a warning prints if a value falls outside); dashed line at 100 labeled "No gap"; legend titled "Period" below the panel. 16:9. The title is "Figure 4. Women's hourly wage as % of men's by education, US full-time workers, income years 1976-1980 and 2021-2025", split onto two lines. The source note says Less than HS includes none/preschool. It is saved to My Drive as `fig4_gap_by_educ.png`. A "Write-up (50-100 words)" cell follows it.

Figure 5 (right after Table 5): one line chart of Table 5 as printed (1 decimal): White (blue), Black (orange), Hispanic (aqua), Other (violet, dash-dot) and All full-time workers (gray, dashed), income years on the x-axis. The y-axis starts at 0 and goes high enough for every value. A thin dashed line at 100 is labeled "No gap". The legend is titled "Race and ethnicity". It is saved to My Drive as `fig5_gap_by_race.png`. A "Write-up (50-100 words)" cell follows it.

Figure 6 (right after Table 6): one line chart of Table 6 as printed (1 decimal): Married (blue), Previously married (orange), Never married (aqua) and All full-time workers (gray, dashed), income years on the x-axis. The y-axis starts at 0 and goes high enough for every value. A thin dashed line at 100 is labeled "No gap". The legend is titled "Marital status". It is saved to My Drive as `fig6_gap_by_marital.png`. A "Write-up (50-100 words)" cell follows it.

Figure 7 (right after Table 7): one line chart of Table 7 as printed (1 decimal): 0, 1, 2 and 3+ children as one blue ramp, light to dark (more children = darker), and All full-time workers (gray, dashed), income years on the x-axis. The number of children is ordered, so the color shows the order. The y-axis starts at 0 and goes high enough for every value. A thin dashed line at 100 is labeled "No gap". The legend is titled "Number of children". The title is "Figure 7. Women's hourly wage as % of men's with the same number of children, US full-time workers, income years 1976-2025", and the title and the source note are each split onto two lines. The source note ends with "Women are compared with men who have the same number of children in the household." It is saved to My Drive as `fig7_gap_by_children.png`. A "Write-up (50-100 words)" cell follows it.

Table 8b (right after Table 8): the gap by occupation pooled into two periods, 1976-1980 and 2021-2025, using `kept_ft`. Pooling puts all rows from the five years into one group, each person counting by their own `asecwt` (it is not an average of yearly ratios). Columns: the two periods, and Change (pp) = 2021-2025 minus 1976-1980. Rows are sorted by the 2021-2025 value, smallest first, with All full-time workers last (all full-time workers in the period, including rows with no occupation). Under it, print the unweighted number of women and men in each cell, the smallest count, and how many rows were left out for missing occupation. Occupation codes changed in 1983, 2003 and 2011, so part of a change may come from the recode and not from pay.

Table 8c (right after Table 8b): where full-time women and men work. Four columns: Women 1976-1980, Men 1976-1980, Women 2021-2025, Men 2021-2025. Each cell is the weighted share (`asecwt`) of that group's full-time workers (`kept_ft`, same pooled periods as Table 8b) in the occupation, so each column adds up to 100. Rows with no occupation are left out and the number left out is printed. The rows are in Table 8b's order. The title is "Table 8c. Full-time workers by occupation, women and men, US, income years 1976-1980 and 2021-2025 (% of each column)". Under it, print the unweighted counts in each cell.

Figure 8 (right after Table 8c): two panels side by side. Left, "Women's hourly wage as % of men's": the dot plot of Table 8b as printed (1 decimal), one row per occupation in the table's order, All full-time workers last in bold on a light gray band; gray dot 1976-1980, near-black dot 2021-2025, light gray line between; x-axis 50 to 100 (a warning prints if a value falls outside); dashed line at 100 labeled "No gap"; a label at the right end of each line gives the change in points from Table 8b, with a sign and 1 decimal (for example +12.9). Right, "Where women and men work": a horizontal 100% stacked bar chart of Table 8c as printed, four bars from the top (Women 1976-1980, Men 1976-1980, Women 2021-2025, Men 2021-2025) with a small gap between the two periods; each bar is split into the six occupations in Table 8b's order, one fixed color per occupation; the share (no % sign) is printed inside segments of 8% or more, fontsize 12; x-axis 0 to 100 labeled "% of full-time workers"; the legend is one column to the right of the bars, top to bottom in the same order as the segments, with no text wrapping. The title and the source note are split as in the notebook, and the source note mentions the 1983, 2003 and 2011 occupation code changes. It is saved to My Drive as `fig8_gap_by_occupation.png`. A "Write-up (50-100 words)" cell follows it.

Figure 9 (right after Table 9): one line chart of Table 9 as printed (1 decimal): Private (blue) and Government (orange), and All full-time workers (gray, dashed), income years on the x-axis. The y-axis starts at 0 and goes high enough for every value. A thin dashed line at 100 is labeled "No gap". The legend is titled "Class of worker". The source note says self-employed workers are not included. It is saved to My Drive as `fig9_gap_by_class.png`. A "Write-up (50-100 words)" cell follows it.

Figure 10 (right after Table 10): the same chart as Figure 9, for Table 10 as printed (1 decimal): Metro (blue) and Non-metro (orange), and All full-time workers (gray, dashed). Same axes, 100 line and "No gap" label. The legend is titled "Area". The title and the source note are each split onto two lines so the plot keeps its width. The source note says All full-time workers includes rows with no metro value, which are left out of Metro and Non-metro. It is saved to My Drive as `fig10_gap_by_metro.png`. A "Write-up (50-100 words)" cell follows it.

Write-ups: the "Write-up (50-100 words)" cell after each figure holds the user's own text under that heading. All ten write-ups (Figures 1 to 10) have a "Question:" line with the finding text below it, and no "Finding:" label. The user replaced the earlier texts with new ones, and Figure 10 now has its write-up cell. Never reword, shorten, fix, re-order or add labels to it, and keep it when the notebook is rebuilt. If something in it looks wrong, say so in the reply and leave the words as they are.

Response to peer review: a markdown cell right after the Setup markdown cell and before the first code cell, starting with "---" and headed "## Response to peer review". It holds the user's own paragraph. Same rule as the write-ups: never reword, shorten, fix or re-order it (dashes and punctuation stay as written), keep it when the notebook is rebuilt, and raise any concern in the reply.

Figure 1 (right after Table 1): two panels side by side, laid out like Figure 2, plotting four columns of Table 1 as printed (1 decimal). Left, "Women's hourly wage as % of men's": the mean (`#191919`) and median (`#9c9c9c`) "Women as % of men", both solid, y-axis 0 to 120. Right, "Mean hourly wage by sex": Mean: Men (orange) and Mean: Women (blue), both solid, y-axis in 2025 dollars starting at 0. Same x-axis, grid, ticks and frame as Figure 2. It is saved to My Drive as `fig1_gap_ratio.png`. A "Write-up (50-100 words)" cell follows it. Each line has a small dot (`marker="o"`, `markersize=4`, in the line's color) only at the labeled years (1976, 1980, 1985, and every 5 years to 2025), placed with `markevery` at the positions of those years in the table.

Figure 2 (right after Table 2): one figure with two side-by-side panels that plot five columns of Table 2 as printed (1 decimal). Do not rename those columns, or the figure breaks. The "Full-time minus part-time (pp)" column is not plotted. Left, "Women's hourly wage as % of men's": full-time (`#00b894`) and part-time (`#6a4ce2`), both solid, and all workers in the overall style (gray `#8c8c88`, dashed, 2.5 wide) "Women as % of men", with legend labels "Full-time", "Part-time" and "All workers", and a dashed line at 100 labeled "No gap" at its left end. The y-axis starts at 0 and goes high enough to show every value. Right, "Share working part-time": women (blue) and men (orange), both solid, with legend labels "Women" and "Men", y-axis 0 to 100. Both x-axes are income years. It is saved to My Drive as `fig2_work_status.png`, and the notebook removes the old file `fig2_fulltime_vs_all.png`. A "Write-up (50-100 words)" cell follows it.

### Figure format (every figure and table; these rules win over color, line-style and size details in the older notes)
- Titles: no title says "Gap by". Use "Women's hourly wage as % of men's by [group], US full-time workers, income years 1976-2025" for each figure and its table. Table 2 and Figure 2 say "US workers", because they include part-time workers, and Figure 2's left panel is "Women's hourly wage as % of men's". Overall figure titles are two lines, fontsize 18, drawn with `fig.text` (not `suptitle`) so `tight_layout` adds no extra space. Markdown section headings use the same wording.
- Overall line and column: every overall entry is named "All full-time workers", including Table 8b's last row. Figure 2 keeps "All workers" because it includes part-time workers. The overall line is gray `#8c8c88`, dashed, 2.5 wide. It is the only dashed line, apart from the thin "No gap" line.
- Colors: groups with no order take `#257de0`, `#f47230`, `#00b894`, `#f2a600`, `#ee7fac`, `#008a17` in that order (race, marital status, class of worker, metro, occupation, Figure 2's three work-status lines, Figure 1's mean and median). Ordered groups use one blue, light to dark: 4 groups `#84b9f3`, `#338ced`, `#1b64be`, `#0e3d7e` (number of children); 5 groups `#84b9f3`, `#519ced`, `#2370cd`, `#1757ac`, `#0e3d7e` (age). Women are `#257de0` and men `#f47230` in the right panels of Figures 1 and 2. In Figure 8 the 1976-1980 dot is `#9c9c9c`, the 2021-2025 dot is `#191919`, and the stacked bar uses the six colors in Table 8b's occupation order.
- Lines: every group line is solid and 2 wide, with a dot (`marker="o"`, `markersize=4`) only at the labeled years 1976, 1980, 1985 and every 5 years to 2025 (`markevery` positions from the table index). In the two-panel figures only some of those years are named on the x-axis (1976, 1985, 1995, 2005, 2015, 2025). The tick marks and dots stay at every labeled year.
- Y-axis: every line chart of "Women's hourly wage as % of men's" runs 0 to 120, ticks every 20, with the thin dashed "No gap" line at 100. The label sits at the right end (at the left end in Figure 2's left panel). Figure 8's left panel stays 50 to 100.
- Look: the setup cell sets `font.size` 14, `axes.titlesize` 16, `axes.labelsize` 16, tick label sizes 14, `legend.fontsize` 14, white `figure.facecolor` and `savefig.dpi` 300. Every figure is 16:9, `figsize=(13.33, 7.5)`, saved without `bbox_inches="tight"`. Source notes are fontsize 11, drawn at the bottom of the canvas, and start "Source: CPS ASEC 1977-2026 via IPUMS (income years 1976-2025),". The numbers inside Figure 8's bars have no % sign (the axis says %), so they fit inside the segments, and only segments of 8% or more get a number.
- Slide copies: `save_figure(fig, file_name, title)` saves each figure to My Drive and a copy to `/content/drive/My Drive/slides/` (the folder is created if missing) with the same file name. The slide copy hides only the overall figure title, and `save_figure` moves the plot area (and a figure legend above the panels) up to fill the freed band, then puts everything back.
- Helpers are in the "Figure style" cell: `draw_line`, `style_axes`, `pct_axis`, `save_figure` and the palette lists.

### Presentation extras (`presentation_extras.ipynb`)
Table X1: women's hourly wage as % of men's by marital status and children, pooled for 1976-1980 and 2021-2025 like Table 8b. `family_label` has four groups, built in the notebook from `marst3_label` and `nchild_cat_label` (the same labels as Tables 6 and 7): "Married, no children", "Married, with children", "Not married, no children", "Not married, with children". Not married means previously married or never married. With children means 1, 2 or 3+. A row missing either part has no `family_label`. The table uses `gap_by` (the notebook swaps the period name into the `year` column of `kept_ft` for the call, then puts the yearly table back), so each period is pooled and each person counts by `asecwt`. Rows are in the order above, then a "Change (pp)" column (2021-2025 minus 1976-1980) and an "All full-time workers" row. The title is "Table X1. Women's hourly wage as % of men's by marital status and children, US full-time workers, income years 1976-1980 and 2021-2025". Under it, print the unweighted counts, the smallest count in any cell, and how many rows were left out. No chart yet.

Table X1b (right after Table X1): the same as Table X1, but only full-time workers aged 25-44 (`agegrp_label` is 25-34 or 35-44, the Table 3 groups). Same periods, layout, counts and smallest-count check. The trim cutoffs still come from all workers of all ages, because the age filter is applied after `kept_ft` is built. The "All full-time workers" row is all full-time workers aged 25-44. The title is "Table X1b. Women's hourly wage as % of men's by marital status and children, US full-time workers aged 25-44, income years 1976-1980 and 2021-2025". No chart yet.

Table X2 (right after Table X1b): education by age, one grid per period, pooled like Table 8b (`kept_ft`, same cutoffs, `asecwt`). Rows are the four education groups (`educ4_label`, in education order) and columns are the five age groups (`agegrp_label`, youngest first). Each cell is women's weighted mean hourly wage as % of men's in that same education and age group. The titles are "Table X2a. Women's hourly wage as % of men's by education and age, US full-time workers, income years 1976-1980" and the same with "2021-2025" for X2b. Print each grid with 1 decimal. Under each, print the unweighted number of women and of men in every cell, then flag every cell with fewer than 200 women or fewer than 200 men (count and list), and print how many rows were left out for a missing education or age group. No chart yet.

Table X3 (right after Table X2): women's hourly wage as % of men's by number of children, pooled for 1976-1980 and 2021-2025 like Table 8b, using `nchild_cat_label` in the Table 7 order 0, 1, 2, 3+ (each cell compares women with men who have the same number of children; CPS counts only children in the household). Table X3a is all full-time workers aged 16-64 and Table X3b is only workers aged 25-44 (`agegrp_label` 25-34 or 35-44). The trim cutoffs still come from all workers of all ages. Both use `gap_by` with the period swap described under Table X1, a "Change (pp)" column (2021-2025 minus 1976-1980) and an "All full-time workers" row (all full-time workers in that sample). The titles are "Table X3a. Women's hourly wage as % of men's by number of children, US full-time workers aged 16-64, income years 1976-1980 and 2021-2025" and the same with "aged 25-44" for X3b. Under each, print the unweighted counts, the smallest count in any cell, and how many rows were left out. No chart yet.

Table X4 (right after Table X3): women's hourly wage as % of men's by education and children, pooled for 1976-1980 and 2021-2025 like Table 8b. `educ_children_label` has eight groups, built in the notebook (before the trim step, like `family_label`) from `educ4_label` crossed with "no children" (`nchild_cat_label` is 0) or "with children" (1, 2 or 3+), in education order, for example "Bachelor's+, with children". A row missing either part has no label. Table X4a is all full-time workers aged 16-64 and Table X4b is only workers aged 25-44 (`agegrp_label` 25-34 or 35-44). The trim cutoffs still come from all workers of all ages. Both use `gap_by` with the period swap described under Table X1, a "Change (pp)" column and an "All full-time workers" row (all full-time workers in that sample). The titles are "Table X4a. Women's hourly wage as % of men's by education and children, US full-time workers aged 16-64, income years 1976-1980 and 2021-2025" and the same with "aged 25-44" for X4b. Under each, print the unweighted counts, flag every cell with fewer than 200 women or fewer than 200 men (list and count), and print how many rows were left out. No chart yet.

Figure X1 (right after Table X1b, in `presentation_extras.ipynb`): a dot plot of Table X1b as printed (1 decimal), in the same style as Figure 4 of `analysis.ipynb` (gray 1976-1980 dots, near-black 2021-2025 dots, light gray connecting lines, change labels, "No gap" line at 100, x-axis 50 to 100, All full-time workers last in bold on the gray band, 16:9, same fonts). Rows from the top: Not married, no children; Married, no children; Not married, with children; Married, with children; All full-time workers. The table as plotted (in that order) is printed before the chart. The title is "Figure X1. Women's hourly wage as % of men's by marital status and children, US full-time workers aged 25-44, income years 1976-1980 and 2021-2025", split onto two lines. The source note is "Source: CPS ASEC 1977-2026 via IPUMS (income years 1976-2025), full-time workers ages 25-44, weighted with asecwt. Children are those living in the household." (second sentence on the second line). Only two slide copies are saved, both without the overall title, to `/content/drive/My Drive/slides/`: `figX1_build1.png` (only the 1976-1980 dots, no 2021-2025 dots, connecting lines or change labels, same axes and rows) and `figX1_build2.png` (everything). Both builds have exactly the same plot area (build 1 draws the change labels invisible so the layout matches). The notebook copies the "Figure style" cell from `analysis.ipynb` for the palette and sizes, and has its own `save_slide_copy`.

Figure 2, left panel, for the slides (end of `presentation_extras.ipynb`): the left panel of Figure 2 of `analysis.ipynb` redrawn as a single 16:9 chart with the same colors (full-time `#00b894`, part-time `#6a4ce2`, both solid and 2 wide; All workers in the overall style, gray `#8c8c88`, dashed, 2.5 wide), dots at the labeled years, the "No gap" line at 100 labeled at the left end, y-axis 0 to 120, and all labeled years named on the x-axis. The notebook works out the three gaps the same way as Table 2 (women's weighted mean wage as % of men's by year, for `kept_ft`, part-time `kept`, and `kept`) and prints the table as plotted first. Only two slide copies are saved, without the overall title, to `/content/drive/My Drive/slides/`: `fig2_build1.png` (only the All workers line, no legend) and `fig2_build2.png` (all three lines and the legend, in the order Full-time, Part-time, All workers). Both have exactly the same axes and plot area.

### Columns in the data
The file has 85 columns and 3,763,273 rows, with all 50 income years present (55,270 to 101,128 rows a year). "Clear" means the meaning is settled. "Check" means something is still unknown, so do not rely on it until it is fixed. Codes were printed in Colab on 2026-11-05.

| Column | What it means | Status |
|---|---|---|
| `year` | Income year, 1976 to 2025. | Clear |
| `period`, `period_label` | 1 = 1970s, 2 = 1980s, 3 = 1990s, 4 = 2000s, 5 = 2010s, 6 = 2020s. The data starts in 1976, so the 1970s group is 1976 to 1979 only. | Clear |
| `asecwt` | Person-level survey weight. Use it in every table and chart. | Clear |
| `age` | Age in years. | Clear |
| `agegrp`, `agegrp_label` | 1 = 16-24, 2 = 25-34, 3 = 35-44, 4 = 45-54, 5 = 55-64. | Clear |
| `female`, `female_label` | 0 = Male, 1 = Female. No missing values. | Clear |
| `fulltime`, `fulltime_label` | 1 = full-time, 0 = not. Full-time means 35 or more usual hours a week last year. In the data, `hrswk` is 35 to 99 when it is 1, and 1 to 34 when it is 0. Weeks worked play no part. | Clear |
| `wkswork` | Weeks worked last year, 1 to 52. | Clear |
| `hrswk` | Usual hours worked per week last year, 1 to 99. 4,398 rows (0.1%) are exactly 99, which may be a cap. | Clear |
| `incwage_real` | Yearly wage and salary income, in 2025 dollars. | Clear |
| `wkearn_real` | Weekly earnings, in 2025 dollars. It equals `incwage_real` divided by `wkswork`. Tested: no difference. | Clear |
| `hrwage_real` | Hourly wage, in 2025 dollars. It equals `incwage_real` divided by (`wkswork` times `hrswk`). Tested: no difference. No missing values. It runs from 0.0006 to 603,445 dollars an hour, so it must be trimmed. | Clear |
| `educ5`, `educ5_label` | 1 = None/preschool, 2 = Less than HS, 3 = High school, 4 = Some college, 5 = Bachelor's+. No missing values. | Clear |
| `raceeth`, `raceeth_label` | 1 = Hispanic, 2 = White, 3 = Black, 4 = Other. White and Black are non-Hispanic (user confirmed). 26,041 rows (0.7%) are missing: the "don't know" and "no response" answers. By year it is at most 2.5% (1978) and 0.0% from 2003 on. | Clear |
| `hispanic`, `white`, `black`, `other_race` | 0/1 flags that never overlap. 26,041 rows have none set, the same count as the missing `raceeth` rows. Use `raceeth` instead. | Clear |
| `marst3`, `marst3_label` | 1 = Married, 2 = Previously married, 3 = Never married. No missing values. | Clear |
| `nchild_cat`, `nchild_cat_label` | 0, 1, 2, or 3+ children. No missing values. | Clear |
| `child_u5`, `child_u5_label` | 0 = No child under 5, 1 = Child under 5. No missing values. | Clear |
| `occ6`, `occ6_label` | 1 = Managers and professionals, 2 = Technical, sales and admin, 3 = Service, 4 = Farming, forestry and fishing, 5 = Craft and repair, 6 = Operators and laborers. 19,838 rows (0.5%) are missing: NIU, military (905), 999, and anything else. By year it is 0.0% in 1976 to 1983, then 0.1% to 1.0%. | Clear |
| `classwkr3`, `classwkr3_label` | 1 = Private, 2 = Government. The name says 3 groups. The third was self-employed, removed on purpose. No missing values. | Clear |
| `region4`, `region4_label` | Census region, 4 groups. Not in the planned tables, so do not load it. | Clear |
| `metro`, `metro_label` | 1 = In a metro area, 0 = Not in a metro area. 122,797 rows (3.3%) are missing. By year: 0.0% in 1976, 12.4% to 17.1% in 1977 to 1985, 1.6% to 1.9% in 1986 to 1995, and 0.3% to 1.1% in 1996 to 2025. So table 10 is weak for 1977 to 1985. | Check |
| `*_label` columns | Text label for the code in the column with the same stem. | Clear |
| `female_0`, `female_1`, `fulltime_0`, `fulltime_1`, and every other `name_number` column | 0/1 dummy columns, one per code. They repeat what the code column already says. Do not load them. | Clear |

Load only the columns we need (use `usecols`), because the file is 1.6 GB.

### Settled
- Year: `year` is the income year.
- Dollars: all `_real` wage columns are in 2025 dollars. No CPI adjustment needed.
- Hourly wage: already built in the file as yearly wage divided by (weeks worked times hours per week). Use `hrwage_real` as it is.
- Full-time: 35 or more hours a week (IPUMS). There is no full-year rule, so a person who worked 1 week at 40 hours counts as full-time. Keep it this way for now.
- Self-employed: removed on purpose, so class of worker has two groups (Private, Government).
- Trimming: one set of cutoffs per year, from all workers, weighted with `asecwt`. Use it in every table, including the full-time sample (user confirmed).
- Hours: `hrswk` is usual hours worked per week last year.
- Weighted percentile (used for the trim cutoffs and the medians): sort by value, add up `asecwt`, take the first value where the running share reaches the percentile. Keep wages from the 1st to the 99th percentile, ends included. Defined as `wquantile` in the notebook.
- Race flags: White and Black mean non-Hispanic.
- Missing group values (`raceeth`, `occ6`, `metro`): keep these rows in tables 1 and 2. Leave a row out only of the table grouped by the column it is missing. Print under each table how many rows were left out (user confirmed). The trim cutoffs still come from all workers.
- Education groups in Table 4 and Figure 4: four, with None/preschool put together with Less than HS (`educ4_label`). The five-group `educ5_label` stays in the notebook (user decided).
- Table 10: keep 1977 to 1985, with a note that 12.4% to 17.1% of rows have no metro answer in those years (user decided).
- Label columns: do not load the `*_label` columns (they use a lot of memory). Labels live in the notebook setup cell, written like the course sample notebook: `df["x_label"] = df["x"].map({...})`, with a `pd.crosstab` check under each one. The meanings are in a Variable | Meaning table in the Setup text. If a code changes, change it in both places.
- Summary table: one weighted row for every column we load, including coded columns like `educ5` where the mean has no meaning by itself (user agreed).

### Open questions
- Top codes: check the 4,398 rows at 99 hours, and the extremes of `hrwage_real`, before any math.

## Code rules
- Write simple code. Pick the plain way over the clever way.
- Put a short comment on each line of code.
- Use pandas, numpy, and matplotlib unless there's a good reason to add more.
- Use clear variable names, like `income_2022` and not `x1`.
- Keep each notebook cell small and focused on one step.

## Colab rules
- Write code that runs top to bottom in a fresh Colab session.
- Put all `pip install` and import lines in the first cell.
- Load data from a path at the top of the notebook, so it's easy to change.
- Don't use local file paths. Use Google Drive or an uploaded file.

## Data rules
- Never edit the raw IPUMS file. Make changes on a copy.
- Use the IPUMS codebook to check what each variable means.
- Use asecwt for person-level survey weights. Use it in every table and chart.
- Weight results with asecwt when you report totals or averages.
- Check for missing and top-coded values (like 99999999) before any math.
- Don't commit large data files or anything with restricted data terms. IPUMS data can't be redistributed.

## Chart rules
- Before any chart, print the weighted table it will show, with labels and 1 decimal.
- A chart shows exactly the printed table, and axis labels give units.
- All y-axis scales and labels should include 0.

## How to explain changes
- Explain every change in plain English.
- Say what you changed, why you changed it, and what it does to the results.
- Show the logic step by step, like you're explaining it to a friend.
- If you're not sure about something, say so. Don't guess.

## Git rules
- Work on the designated feature branch.
- Always sync to main so you have the latest file in the repo.
- Commit with a clear message that says what changed.
- When the work is done, push the branch and merge it into main.
- Don't open pull requests.

## Lessons rules
- When I correct you or state a preference, add a line to LESSONS.md: what happened and the rule for next time.
- When I paste an error from Colab, or you find a mistake in your code, fix it and add a line on the cause.
- Update an existing line instead of repeating it. Keep each line short.
- Commit LESSONS.md with your other changes.
