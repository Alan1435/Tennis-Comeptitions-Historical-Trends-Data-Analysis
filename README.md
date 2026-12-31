# Height and Performance in Men's Tennis

Do taller tennis players win more? I looked at men's professional (ATP) matches from 1968 to 2021 to see how height relates to serving, break points and court surface.

**[Read the paper (PDF)](Summer%20Rresearch%20Tennis%20%20.pdf)** · **[Open the notebook](Tennis_Data_Analysis.ipynb)**

## What I found

**Top players keep getting taller.** Average height has risen since the late 1970s, to nearly 185 cm.

![Average height of match winners and losers by year](images/height_over_time.png)

**Surface matters.** Grass has the most aces and clay has the fewest. Taller players had the biggest advantage on grass and little or none on clay.

![Average aces by match winners each year on grass, hard and clay courts](images/aces_by_surface.png)

**Height helps up to a point.** Taller winners hit more aces and faced fewer break points, but the gain in aces slowed above about 183 cm. Almost no top players were under 170 cm or over 200 cm.

## Limitations

- These are averages, so they show patterns and don't prove that height causes wins.
- Early matches have missing data and were left out where incomplete.
- The data covers men's tennis only.

## Tools and data

Python, pandas, NumPy and Matplotlib. Match data comes from [Jeff Sackmann's tennis_atp](https://github.com/JeffSackmann/tennis_atp).

The notebook is a working notebook, so it also includes some statistics practice.
