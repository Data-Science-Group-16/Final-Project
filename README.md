# Final-Project
Age and Fantasy Football Performance (NFL, 2010-2026)

Group Members: Connor Elliott, Harrison Barnes, Stephen Heagarty, Levi Pigues, Monica Mawi

## Research Question
At what age does a player's average fantasy football points per game (PPG) peak and decline for running backs (RB), wide receivers (WR), tight ends (TE), and quarterbacks (QB) from 2010 to 2026?

### Overview
Most research on aging in sports focuses on injuries or career length. Fewer studies look at when on-field production actually peaks, and almost none use fantasy points as the outcome. This project estimates position-specific age curves for NFL skill players using fantasy PPG, and checks whether those curves have shifted over time.

We chose this topic because our group enjoys watching and playing sports, and because there is plenty of publicly available football data to work with.

### Disclaimers
As players age, most who continue to play do so because of exceptional performance in spite of their age. Due to a smaller population of older players and the natural outliers within, the model's results on older players are less reliable.

This model is attempting to capture the relation between age and average fantasy football points per game. PPG are not an effective proxy variable for skill, and should not be interpreted as such. Furthermore, this model is imperfect and thus should not be used to make any decisions involving money.

### Code
The code is organized in .ipynb files. Refer to the comments left within for clarification. Lots of acronyms and contractions are used within the code based on NFL terminology (QB -> Quarterback, TE -> Tight End, etc.) If a contraction is unclear, google it alongside football or NFL and a clarification should be found.

Many libraries were used (Pandas, Seaborn, Numpy...) and must be installed to run the code.

The code shown is currently focused on QBs and RBs, but can easily be rewritten to find data on other positions. Locate the creations of the specified dataframes (for instance, rb in RBs Final Code.ipynb) and change the position to the desired outcome. It would also be wise to then rename the dataframe to the specified position and refactor, but the code would still produce correct results (barring any titles) simply by altering the creation of the dataframe.

### Findings
To read our report, look towards paper.pdf.
