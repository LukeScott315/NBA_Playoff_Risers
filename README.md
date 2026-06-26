# NBA_Playoff_Risers

Probably my quickest little "project." Takes an advanced stat (BPM or Box Score +/-) from Basketball Reference,
which essentially estimates a players total contribution to their team compared to average per 100 possesions
to equalize pace discrepencies. It then compares every player's (well, filtered by games/minutes played for
accuracy) playoff vs regular season BPM. 

**Tools**
- Python
- NumPy
- pandas
- matplotlib
- Basketball Reference's advanced stat metrics

Unlike some of my other projects, this is descriptive and not a prediction model. Also note that BPM is very
obviously box score based, so it isn't perfect in context but it helps paint a picture. Full analysis is in
NBA_Playoff_Risers.ipynb (with two Knicks players in the top five, may I mention)
