# Assignment-4

## To run the dashboard
From the repository root, run the following in PowerShell with Python installed. If you downloaded the assignment folder separately, start inside that folder and skip the first command.

cd assignment-4
python -m pip install -r requirements.txt
python Task1.py

Data and calculation. The cleaned Square file contains 2,676 sales records across 19 dates from September 8 through October 2, 2026. The dashboard uses 1,490 records flagged as drinks with an item of Latte, Matcha Latte, or Chai Latte, a milk value in the cleaned file, and an hour from 9 through 15 inclusive. Each row counts once, including when its quantity exceeds one. For each group, oat milk share is 100 times the number of rows coded Oat divided by all eligible rows in that group. Whole-drink and grouped-period percentages use pooled counts. Each is computed before rounding. The final CSV retains blank milk entries, including 116 regular Latte rows. The dashboard excludes blank milk values. If those orders differ systematically from the included rows, the observed shares may differ from the shares for all sales


## Task 1 · Final interface and design decisions
I extended the Assignment 3 heatmap with a linked bar chart. The heatmap shows all three drinks at once. Its dropdown switches between individual hours and grouped periods. The bar chart keeps two selections visible and reports the second value minus the first. A third selection replaces the oldest. The heatmap labels include sample sizes, and the app suppresses percentages based on fewer than eight records.

Time cell selects a drink in a particular hour or period. Whole drink pools that drink’s records across all displayed hours. After choosing two groups, switch between Oat milk share and Recorded drink count to see how two similar percentages can represent very different sales volumes.

Two results from the Assignment 3 evaluation shaped the final interface. Ten participants answered questions with both the static and interactive heatmaps. On aggregation questions, both versions produced eight correct answers out of ten. Average completion time was 15.2 seconds with the static views and 24.7 seconds with the interactive view, including one 90-second timeout. Keeping the first selection visible while switching views addresses the need to remember a value. On change questions, participants answered ten out of ten correctly with the interactive heatmap and nine out of ten with the static version. I retained the time-grouping control and added the signed difference to show the direction and size of a change. The revised interface has been functionally tested. Its effect on participant completion time has not been measured. Assignment 3 evaluation and results

Before and after. The earlier static figure displayed both time scales at once. In the final dashboard, the bars preserve a chosen value from each scale, including its denominator. The example below keeps 9 AM Latte visible after switching to the 9–10 AM group. 

<img width="940" height="891" alt="Screenshot 2026-12-11 220141" src="https://github.com/user-attachments/assets/3062de6a-da46-4fe6-ad3f-b82f8917648c" />


## Task 2 · Three findings
1. Chai’s oat milk share fell mainly between morning and midday
Question and process. Did Chai Latte’s oat milk share rise or fall over the day? In Grouped time and Time cell mode, select each of the three chai cells in sequence. Then select the afternoon followed by the early morning cell to display the full gap.


<img width="952" height="1017" alt="chai" src="https://github.com/user-attachments/assets/99619dd2-c9ba-41ea-a5f8-47094078319f" />


| Chai Latte period | Oat records / eligible records | Oat milk share |
|---|---:|---:|
| 9–10 AM | 20 / 52 | 38.5% |
| 11 AM–12 PM | 7 / 36 | 19.4% |
| 1–3 PM | 11 / 61 | 18.0% |

Morning exceeded afternoon by 20.4 percentage points using unrounded shares. About 19.0 points of the decline had already occurred by midday. The afternoon period actually included more chai records than the morning period, yet fewer of them used oat milk. The midday estimate rests on seven oat records, so the small midday-to-afternoon difference is especially sensitive to a few orders. The three periods also span different numbers of hours. Percentages describe the composition of orders within each period.


2. Matcha had the highest oat milk share, and regular latte had the most oat milk records
Question and process. Does the drink most likely to include oat milk also account for the most oat milk records? Choose Whole drink and click each drink row. Compare regular Latte and Matcha Latte under Oat milk share, then switch those same selections to Recorded drink count. The bars show rounded shares and total eligible records. To reproduce each oat count exactly, filter the CSV using the eligibility rules above, group by Item, and count rows where Milk equals Oat.

<img width="955" height="1077" alt="drink shares" src="https://github.com/user-attachments/assets/f93ebdfd-7cbd-4ca0-b8f2-a2a16d7dc525" />

<img width="955" height="1020" alt="drink counts" src="https://github.com/user-attachments/assets/96367a28-22af-4109-acef-1bfc68d44418" />


| Drink, all displayed hours | Oat records / eligible records | Oat milk share |
|---|---:|---:|
| Matcha Latte | 109 / 343 | 31.8% |
| Latte | 261 / 998 | 26.2% |
| Chai Latte | 38 / 149 | 25.5% |


Matcha led regular latte by 5.6 percentage points, but regular latte accounted for 261 of the 408 oat records across the three drinks, about 64%. For a menu question about how often a drink is customized with oat, share is the relevant measure. For understanding which drink appears most often in oat orders, its higher overall volume matters. The count bars display all eligible records. Estimating actual milk consumption would also require drink sizes, quantities, and milk volume per drink.


3. A single morning percentage hides a rise in oat milk use for regular latte
Question and process. Is the 9–10 AM group representative of both hours? Choose Time cell and Individual hours. Select Latte at 9:00 and 10:00. Then clear the bars, select 9:00 Latte, switch to Grouped time, and select the 9–10 AM Latte cell. The dashboard retains the hourly selection while showing the pooled value.

<img width="955" height="1020" alt="lattehours" src="https://github.com/user-attachments/assets/6294d8b2-fcc1-40d3-8961-3985bdfac66a" />


| Regular Latte time | Oat records / eligible records | Oat milk share |
|---|---:|---:|
| 9 AM hour | 34 / 175 | 19.4% |
| 10 AM hour | 56 / 206 | 27.2% |
| Pooled 9–10 AM | 90 / 381 | 23.6% |


The hourly share rose 7.8 percentage points. The pooled 23.6% obscures that difference and sits closer to the 10 AM value because more records came from that hour. The pooled estimate is 4.2 points above the 9 AM estimate. The grouped and hourly estimates overlap because the group includes both hours. This comparison shows the effect of aggregation. It cannot establish that the hourly increase occurred on each of the 19 dates. The evidence for the cross-view comparison appears under Task 1.


Question the data could not resolve. Do the same customers switch away from oat milk in chai later in the day, or do different customers buy chai at those times? The records have no customer identifier. Both explanations fit the observed morning-to-afternoon decline. Following within-person choices would require repeated observations that can be linked to the same customer.



## Task 3 · How the project evolved

1. From modifiers to a measurable question. Assignment 1 proposed studying modifier frequency, ordering time, price, and combinations. An early line sketch compared modifier counts over time. A busy hour could increase every line even if the fraction choosing oat stayed constant. This led to measuring the share within each drink and time group. The unit of analysis became a sales record, which can be identified consistently from the file. 

[Original questions, sketches, and collection notes](https://github.com/jzach-rgb/CS-424-Activity-1).

   
2. From alternative designs to the heatmap. Assignment 2 explored normalized stacked bars for milk choices and a heatmap for oat share across hours. The stacked bars made overall differences easy to read, but hid variation within a drink over time. Adding cell counts to the heatmap made small samples visible. Grouping hours provided a second level of detail. The final interface brings back bars for selected comparisons while retaining the heatmap for exploring the complete pattern. 

[Assignment 2 visualization alternatives and iterations](https://github.com/jzach-rgb/CS-424-homework-2).

3. From switching views to retaining a comparison. Assignment 3 compared a static pair of heatmaps with a dropdown-controlled heatmap. The aggregation task exposed a practical drawback of switching views. The viewer could lose sight of the first number. Assignment stores selections independently of the dropdown, so the 9 AM value stays visible when the pooled period appears. Study measurements

[Assignment 3 participant measurements](https://github.com/jzach-rgb/CS-424-Assignment-3/blob/15abbe0/results_answers.csv).

4. What the final exploration changed. The all-hours ranking suggested matcha was the leading oat drink. Splitting by time revealed that morning chai had a higher oat share than morning matcha, 38.5% versus 31.0%. Switching from share to count revealed another meaning of “leading”: regular latte contributed the most oat records. A useful follow-up is whether the morning chai pattern recurs on individual dates with enough observations.


## Task 4 · Development and contributions
Challenge 1 — Retaining a selection when the heatmap changes. The original dropdown replaced the x-axis categories and displayed values. A column position can mean 9 AM in one view and 9–10 AM in another. Looking up an old position in the new view risks comparing the wrong groups. The final callback reads the drink and time labels at click time, chooses the corresponding summary, and saves the label, percentage, and count in a Dash store. The comparison callback reads these stored values even after the dropdown changes. The implementation also ignores a duplicate selection and limits the store to the two most recent distinct groups. The 9 AM versus pooled-morning screenshot above exercises this exact case. The lesson was to save the meaning and value of each selection at the moment of the click.

The callback saves the drink, time, record count, and oat milk share at the moment of the click. These two lines keep the most recent previous selection and add the new one:

```python
selection = {"label": label, "n": int(counts.loc[drink, time]), "share": float(share)}
return picks[-1:] + [selection]
```

The hourly-versus-grouped Latte screenshot under Task 1 shows the result. [View the callback in Task1.py](Task1.py).


Challenge 2 — Getting from a working heatmap export to a working dashboard. Opening the standalone HTML showed the heatmap alone. An intermediate export attempted to read a separate comparison template. During local debugging, removing the path variable caused a NameError, calling read_text on a string caused an AttributeError, and switching to open exposed the underlying FileNotFoundError for comparison.html. Changing path syntax could not supply the missing file. The uploaded Python version removed that dependency, kept a standalone heatmap export, and put the linked chart in the running Dash app. The live app starts with two labeled selections, making it clear that the comparison is active. This also clarified which launch instructions a reader needs. The HTML export is useful for inspecting the heatmap; the Python server handles the two-chart callbacks.


My terminal showed this error:

```text
FileNotFoundError: [Errno 2] No such file or directory: 'comparison.html'
```

I fixed the startup error by removing the dependency on `comparison.html`. The script now exports the standalone heatmap with `chart.write_html(...)`. Running `python Task1.py` starts the dashboard with both linked charts. [View the working implementation](https://github.com/jzach-rgb/CS-424-Assignment-3/commit/7f0693b1d8260aad7975fe3d8bba1a947dc9c15a).

I was the sole contribtor in this project. The data was collected and prepared by me using sales data from Cor Coffee, I developed the visualizations using python and various frameworks, I ran the participant evaluations with the help of volunteers. 

Development history: [Assignment 3 heatmap](https://github.com/jzach-rgb/CS-424-Assignment-3/commit/8dd52a93824806cddb173212fcbb6e7b8bc20c9e) · [Participant evaluation analysis](https://github.com/jzach-rgb/CS-424-Assignment-3/commit/634578717028edd76a0126377276a6445652b53e) · [Assignment 4 dashboard upload](https://github.com/jzach-rgb/CS-424-Assignment-3/commit/7f0693b1d8260aad7975fe3d8bba1a947dc9c15a)
