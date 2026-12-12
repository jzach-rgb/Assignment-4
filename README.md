# Assignment-4

## Task 1 · Final interface and design decisions
I extended the Assignment 3 heatmap with a linked bar chart. The heatmap shows all three drinks at once. Its dropdown switches between individual hours and grouped periods. The bar chart keeps two selections visible and reports the second value minus the first. A third selection replaces the oldest. The heatmap labels include sample sizes, and the app suppresses percentages based on fewer than eight records.

Time cell selects a drink in a particular hour or period. Whole drink pools that drink’s records across all displayed hours. After choosing two groups, switch between Oat milk share and Recorded drink count to see how two similar percentages can represent very different sales volumes.

Two results from the Assignment 3 evaluation shaped the final interface. Ten participants answered questions with both the static and interactive heatmaps. On aggregation questions, both versions produced eight correct answers out of ten. Average completion time was 15.2 seconds with the static views and 24.7 seconds with the interactive view, including one 90-second timeout. Keeping the first selection visible while switching views addresses the need to remember a value. On change questions, participants answered ten out of ten correctly with the interactive heatmap and nine out of ten with the static version. I retained the time-grouping control and added the signed difference to show the direction and size of a change. The revised interface has been functionally tested. Its effect on participant completion time has not been measured. Assignment 3 evaluation and results

Before and after. The earlier static figure displayed both time scales at once. In the final dashboard, the bars preserve a chosen value from each scale, including its denominator. The example below keeps 9 AM Latte visible after switching to the 9–10 AM group. 

## Task 2 · Three findings
1. Chai’s oat milk share fell mainly between morning and midday
Question and process. Did Chai Latte’s oat milk share rise or fall over the day? In Grouped time and Time cell mode, select each of the three chai cells in sequence. Then select the afternoon followed by the early morning cell to display the full gap.


